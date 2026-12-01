# Módulo I · Objetivo 1: Mapeo de la arquitectura lógica (ASP.NET Core)

**Aplicación de referencia:** un sistema interno real de gestión de indicadores, del stack de Bitsion. Lo anonimicé: no
aparecen nombres de servidores, IPs internas, puertos reales, cadenas de conexión ni datos.

| Capa | Tecnología |
|---|---|
| Frontend | SPA en React 19 + TypeScript (Vite), servida como archivos estáticos bajo `/app/` |
| Backend | Web API en ASP.NET Core 10 (controllers + FluentValidation), autenticación JWT Bearer |
| Datos | EF Core 10 sobre SQL Server |
| Hosting | IIS en Windows Server con el ASP.NET Core Module en modo **in-process** |

**Diagrama:** [`diagrama-flujo.drawio`](./diagrama-flujo.drawio). Para abrirlo, entrá a draw.io y elegí
*Archivo → Abrir desde → Dispositivo*, o arrastrá el archivo. Abajo hay una versión simplificada en Mermaid.

---

## El caso que sigo: «el Responsable de área carga el valor de marzo de un indicador»

```mermaid
flowchart LR
  subgraph F["1. Navegador (React)"]
    U[Usuario escribe el valor] --> Z[Validación RHF + Zod]
    Z --> C["cliente.ts: PUT /api/indicadores/{id}/medidas/{m}/valores/2026/3<br/>Authorization: Bearer JWT"]
  end
  C ==HTTPS / TLS==> IIS
  subgraph S["3. Servidor IIS"]
    IIS["HTTP.sys / IIS<br/><b>termina el TLS</b>"] --> ANCM["ANCM in-process<br/>w3wp.exe (IISHttpServer)"]
  end
  subgraph P["4. Pipeline de middleware"]
    direction TB
    R[Routing implícito] --> H[UseHsts] --> RC[UseResponseCompression] --> EH[UseExceptionHandler]
    EH --> SC[UseStatusCodePages] --> HR[UseHttpsRedirection] --> CO[UseCors]
    CO --> RL[UseRateLimiter] --> AN[UseAuthentication] --> AZ[UseAuthorization] --> MC["MapControllers()<br/>.RequireAuthorization()"]
  end
  ANCM --> R
  subgraph B["5. Backend"]
    direction TB
    CT["Controller: policy + área + FluentValidation"] --> SV[Servicio de aplicación] --> DO[Reglas puras de dominio]
    DO --> EF["EF Core SaveChanges<br/>(SQL parametrizado)"] --> AU[Interceptor de auditoría]
  end
  MC --> CT
  AU ==TDS==> DB[(SQL Server)]
```

### Paso a paso

1. **Interfaz.** El usuario escribe el valor en la grilla. React Hook Form + Zod lo validan en el navegador. Esto
   **es usabilidad, no seguridad**: con DevTools, Burp o `curl` se puede mandar cualquier cosa, así que la API vuelve a
   validar todo.
2. **Cliente HTTP.** Un único módulo (`api/cliente.ts`) arma el `fetch`:
   `PUT /api/indicadores/{id}/medidas/{medidaId}/valores/2026/3` con `Authorization: Bearer <JWT>` y un cuerpo JSON.
   *Observación de seguridad:* el JWT se guarda en `localStorage`. Un XSS exitoso podría robarlo, lo que obliga a cuidar
   mucho la salida de texto (React escapa por defecto) y la CSP.
3. **Red.** El navegador abre un túnel **TLS** contra el servidor, valida su certificado y cifra el pedido. El token, el
   cuerpo y la URL completa viajan cifrados. Desde ahí, **HSTS** obliga al navegador a usar siempre https.
4. **IIS.** **HTTP.sys/IIS termina el TLS** con el certificado del binding https. El ASP.NET Core Module, en modo
   *in-process*, carga la app **dentro del proceso `w3wp.exe`** y le pasa el pedido **en memoria** a través de
   `IISHttpServer`. **No hay Kestrel ni un segundo salto por la red.**
5. **Pipeline de middleware.** El `HttpContext` recorre los middleware en el orden en que se registraron en `Program.cs`
   (punto 1 de la consigna).
6. **Controller.** `ValoresDeMedidaController` tiene `[Authorize(Policy = "PuedeEditarIndicadores")]`. Además aplica
   una autorización **por recurso**: un Responsable de área solo escribe en indicadores de **su** área, porque el rol
   solo no alcanza para frenar un IDOR. Después corre FluentValidation sobre el cuerpo.
7. **Aplicación y dominio.** El caso de uso valida **antes de tocar la base** con reglas puras. Por ejemplo, si el mes
   ya está cerrado devuelve `409 OKR_PERIODO_CERRADO`, también para el Administrador. Los valores usan `decimal`, nunca
   `double`.
8. **EF Core.** `SaveChangesAsync` genera SQL **parametrizado**: el valor viaja como parámetro y no se concatena en el
   texto, así que no hay SQL injection. Un interceptor agrega en la misma transacción el `HistorialCambio` (usuario,
   fecha UTC, campo, valor anterior y nuevo). Está prohibido usar `ExecuteUpdate`/`ExecuteDelete`, porque se saltearían
   esa auditoría.
9. **SQL Server.** El pedido viaja por el protocolo TDS y termina en `INSERT/UPDATE` + `INSERT HistorialCambio` +
   `COMMIT`. Este tramo también debería ir cifrado (`Encrypt=True`, `TrustServerCertificate=False`) y con un usuario
   de base de mínimo privilegio.
10. **Vuelta.** `200 OK` con el valor y el resultado recalculado. La respuesta sube por el pipeline en orden inverso:
    se comprime y lleva la cabecera HSTS. IIS la cifra con TLS, y en el navegador TanStack Query invalida la caché y
    refresca la ficha.

---

## 1. El pipeline de middleware y por qué importa el orden

ASP.NET Core arma una **cadena**: cada middleware recibe el contexto, puede hacer algo, llamar al siguiente
(`next`) o **cortar la cadena** y responder. Hacia adentro se recorre en el orden de registro y la respuesta vuelve en
orden inverso. Por eso **el orden es parte de la lógica de seguridad**: un middleware solo protege lo que está
**después** de él.

Pipeline real de la aplicación:

| # | Middleware | Qué hace | Por qué va ahí |
|---|---|---|---|
| 0 | Routing (implícito) | Resuelve qué endpoint atiende el pedido y su metadata (`[Authorize]`, CORS, rate limit) | Lo inserta el framework al principio. Los middleware de CORS, rate limit y autorización necesitan saber el endpoint |
| 1 | `UseHsts` (solo fuera de Development) | Agrega `Strict-Transport-Security` | Temprano, para que salga en todas las respuestas https. No se usa en desarrollo: un navegador que cacheó HSTS deja de funcionar en `http://localhost` |
| 2 | `UseResponseCompression` | Brotli/gzip | Tiene que envolver a todo lo que escribe el cuerpo, incluido el manejador de errores |
| 3 | `UseExceptionHandler` | Convierte excepciones en ProblemDetails **sin stack trace** | Solo atrapa lo que pasa **debajo** de él. Si estuviera al final, un error en la autenticación filtraría el detalle técnico |
| 4 | `UseStatusCodePages` | Cuerpo uniforme para 4xx/5xx vacíos | Igual que el anterior |
| 5 | `UseHttpsRedirection` | Un pedido `http` recibe 307 a `https` | Antes de procesar nada que lleve datos sensibles |
| 6 | `UseCors` | Responde el *preflight* `OPTIONS` | **Antes de la autenticación**, porque el preflight nunca trae `Authorization`: si la autorización corriera primero devolvería 401 y el navegador no mandaría el pedido real. **Antes del rate limiter**, para que cada preflight no gaste cupo del límite de login |
| 7 | `UseRateLimiter` | 10 pedidos/min por IP en `/api/auth/*` (anti fuerza bruta) | Antes de la autenticación, para frenar el ataque antes de gastar CPU validando credenciales |
| 8 | `UseAuthentication` | Valida el JWT (firma, emisor, audiencia y vencimiento) y llena `HttpContext.User` | **Siempre antes** de la autorización |
| 9 | `UseAuthorization` | Evalúa la policy del endpoint: 401 sin identidad, 403 sin permiso | Después de saber quién es el usuario y antes de ejecutar el endpoint |
| 10 | `MapControllers().RequireAuthorization()` | Ejecuta el controller | Todo endpoint exige usuario autenticado salvo que diga `[AllowAnonymous]` (*secure by default*) |

**Qué pasa si se desordena (ejemplos):**
- `UseAuthorization` antes de `UseAuthentication`: `User` todavía es anónimo cuando se evalúa la policy, así que todo
  responde 401 aunque el token sea válido. Si la policy no exige autenticación, puede pasar lo contrario: un endpoint
  queda abierto.
- `UseExceptionHandler` al final: una excepción en un middleware anterior llega al cliente sin procesar, y en un
  entorno mal configurado eso incluye el stack trace (*information disclosure*).
- `UseHttpsRedirection` o `UseHsts` después de los endpoints: el endpoint ya respondió por http y la redirección
  nunca ocurre.
- `UseForwardedHeaders` en cualquier lugar que no sea el principio (ver punto 3): los middleware anteriores ven la IP y
  el esquema del proxy, no los del cliente.

*Observación extra:* la compresión está activa también sobre HTTPS. En teoría eso abre la puerta a ataques del tipo
**BREACH** cuando una misma respuesta mezcla un secreto con texto que controla el atacante. Acá el riesgo es bajo
(API JSON con token en un header, sin secretos reflejados junto a entradas del usuario), pero conviene tenerlo en
cuenta.

---

## 2. Dónde está la protección HTTPS y dónde termina el TLS

**HTTPS protege el tramo navegador → servidor que termina el TLS.** En esta aplicación ese punto es
**IIS (HTTP.sys)**. Como el hosting es **in-process**, no existe un segundo tramo: la app corre dentro del worker de
IIS y recibe el pedido en memoria, ya descifrado, sin otro salto por la red. El otro tramo que sale del proceso es el de
la API hacia **SQL Server**, que tiene su propio cifrado TDS/TLS y se configura aparte.

Comparación con los otros escenarios que pide la consigna:

| Escenario | Dónde termina el TLS | ¿Hay tramo interno? | ¿La app ve la IP y el esquema reales? |
|---|---|---|---|
| **Kestrel expuesto directo** | En **Kestrel** (certificado configurado en `Kestrel:Endpoints`) | No | Sí |
| **IIS in-process** (este proyecto) | En **IIS / HTTP.sys** | No: el pedido pasa en memoria dentro de `w3wp.exe` | Sí, IIS se los entrega a la app |
| **IIS out-of-process** | En **IIS** | Sí: IIS → Kestrel en `http://127.0.0.1:<puerto>` (loopback) | Solo con ForwardedHeaders (`UseIISIntegration` lo configura solo, limitado al loopback) |
| **Nginx / Apache delante de Kestrel** | En **Nginx** | Sí: Nginx → Kestrel, normalmente en HTTP | Solo con `UseForwardedHeaders` configurado a mano |
| **Azure App Service** | En los **front-ends de App Service** | Sí: la plataforma reenvía en HTTP dentro de su red | En Linux se activa con `ASPNETCORE_FORWARDEDHEADERS_ENABLED=true`. En Windows lo resuelve el módulo de IIS |

---

## 3. Riesgo del tramo proxy → Kestrel en HTTP plano y para qué sirve ForwardedHeaders

No aplica a este proyecto (in-process), pero es el caso típico con Nginx, contenedores, App Service o IIS
out-of-process. Lo muestra la parte inferior del diagrama.

### Riesgos

1. **Confidencialidad e integridad.** Desde el proxy hasta Kestrel viajan **en claro** el JWT, las credenciales del
   login y los datos del negocio. Un atacante que ya esté en esa red (movimiento lateral, otro contenedor del mismo
   host, un switch comprometido) puede leerlos (*sniffing*) o modificarlos (*MITM*). «Es la red interna» no es un
   control de seguridad (*Zero Trust*).
2. **Kestrel alcanzable sin pasar por el proxy.** Si el puerto de Kestrel queda abierto, alguien puede saltearse el
   proxy, con su WAF, sus límites y su TLS, y además mandar encabezados `X-Forwarded-*` falsos.
3. **La app pierde el contexto real del pedido** (sin ForwardedHeaders):
   - `Request.Scheme` es `http`, así que `UseHttpsRedirection` redirige a https en un **bucle infinito**, `UseHsts`
     **nunca envía la cabecera** (solo la agrega en pedidos https) y las URLs y cookies se generan como http o sin
     `Secure`.
   - `Connection.RemoteIpAddress` es **la IP del proxy**, así que el *rate limiter* por IP ve a **todos los usuarios
     como una sola IP**. Diez intentos de login de cualquiera bloquean a todos (DoS) y el límite pierde sentido como
     defensa contra fuerza bruta. Además, los logs y la auditoría registran siempre la misma IP.

### ForwardedHeaders

`UseForwardedHeaders` lee los encabezados que agrega el proxy (`X-Forwarded-For`, `X-Forwarded-Proto` y
`X-Forwarded-Host`) y **reescribe** `RemoteIpAddress`, `Scheme` y `Host` con los valores del cliente original. Así
HSTS, la redirección, el rate limiter y la auditoría vuelven a funcionar con datos reales.

```csharp
builder.Services.Configure<ForwardedHeadersOptions>(o =>
{
    o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
    o.KnownProxies.Add(IPAddress.Parse("10.0.0.10"));   // SOLO el proxy real
    // o.KnownIPNetworks.Add(...)                       // o la subred del proxy (.NET 10; antes KnownNetworks)
    o.ForwardLimit = 1;                                 // un solo salto de proxy
});

var app = builder.Build();
app.UseForwardedHeaders();   // PRIMERO, antes de HSTS, HttpsRedirection, rate limiter y autenticación
```

**El riesgo de configurarlo mal:** estos encabezados los puede escribir cualquiera. Si la app les cree sin verificar
que el pedido viene del proxy, un atacante manda `X-Forwarded-For: 1.2.3.<n>` distinto en cada intento y **evade el
rate limiter** o falsifica la IP en la auditoría. Por eso `KnownProxies`/`KnownIPNetworks` son obligatorios y el
middleware va primero.

**Mitigaciones del tramo interno:** volver a cifrar con TLS entre el proxy y Kestrel; si no se puede, que Kestrel
escuche solo en `localhost` o en una red aislada con firewall, de modo que solo el proxy lo alcance. Y en los dos casos,
ForwardedHeaders con los proxies conocidos.

---

## Fuentes

- [Middleware de ASP.NET Core](https://learn.microsoft.com/es-es/aspnet/core/fundamentals/middleware/) (Microsoft Learn)
- [Configurar ASP.NET Core para trabajar con servidores proxy y equilibradores de carga](https://learn.microsoft.com/es-es/aspnet/core/host-and-deploy/proxy-load-balancer)
- [Exigir HTTPS en ASP.NET Core (HSTS)](https://learn.microsoft.com/es-es/aspnet/core/security/enforcing-ssl)
- `Program.cs` de la aplicación de referencia (orden real del pipeline)
