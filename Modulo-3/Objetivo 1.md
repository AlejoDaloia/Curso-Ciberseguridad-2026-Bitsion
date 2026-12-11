# Módulo III — Objetivo 1: Cookies de autenticación y almacenamiento de tokens en Bitsion

## Consigna

Elegir un proyecto de Bitsion y documentar si se está usando cookie o JWT para mantener la sesión. En el caso de la cookie, especificar todos los flags que tiene activados, y en el caso de JWT, especificar los datos que tiene.

- **Formato de entrega:** Enlace al archivo `.md` o `.docx`.

---

## Desarrollo

> El proyecto elegido es la aplicación de OKR de Bitsion: frontend React + TypeScript y Web API ASP.NET Core 10 con ASP.NET Core Identity y SQL Server. Todo lo que sigue se verificó leyendo el código fuente. No se capturó tráfico de una instancia en ejecución, así que la prueba en vivo se deja indicada en el punto 5.

### 1. ¿Cookie o JWT?

**La sesión se mantiene con un JWT enviado en el header `Authorization: Bearer`. La aplicación no usa cookies para autenticar ni para ninguna otra cosa.**

Qué se revisó y qué se encontró:

- La API registra un único esquema de autenticación: `AddAuthentication(JwtBearerDefaults.AuthenticationScheme).AddJwtBearer(...)`. No hay `AddCookie`.
- Identity se agrega con `AddIdentityCore`, y no con `AddIdentity` ni `AddDefaultIdentity`. Por eso no se registra el esquema de cookies de Identity: es una API «JWT-only», sin interfaz ni cookies, tal como lo dice el comentario en el código.
- No hay ninguna llamada a `Response.Cookies`, `SetCookie`, `CookieOptions`, `UseCookiePolicy`, `AddAntiforgery`, `AddSession` ni `TempData` en la API.
- El frontend no toca cookies: no aparece `document.cookie` ni `credentials: 'include'` ni `withCredentials` en ningún archivo, y el `fetch` se hace sin la opción `credentials`.
- CORS permite solo los orígenes configurados explícitamente, solo los headers `Authorization` y `Content-Type`, y **no** habilita `AllowCredentials()`, de modo que el navegador ni siquiera podría enviar cookies entre orígenes.

**Flags de cookie:** como no hay cookies, no hay flags que documentar (`HttpOnly`, `Secure`, `SameSite`, `Path`, `Domain` y `Expires` no aplican). Al no haber cookie de sesión, tampoco hace falta protección CSRF, y por eso no se registra antiforgery.

### 2. El JWT: datos que tiene

**Cómo se obtiene.** `POST /api/auth/login` con correo y contraseña devuelve:

```json
{ "token": "<JWT>", "expira": "2026-12-11T20:09:28+00:00", "tipoDeToken": "Bearer" }
```

**Firma y validación:**

| Dato | Valor |
|---|---|
| Algoritmo | HMAC-SHA256 (`HS256`), clave simétrica |
| `iss` (emisor) | `OkrBitsion` |
| `aud` (audiencia) | `OkrBitsion.Clientes` |
| Duración | 480 minutos (8 horas) |
| Tolerancia de reloj (`ClockSkew`) | 1 minuto |
| Validaciones al recibir | Emisor, audiencia, vigencia y firma, las cuatro activadas |
| Clave de firma | Sale de configuración (`Jwt:ClaveDeFirma`): `user-secrets` en desarrollo y variable de entorno en producción. **No está en el repositorio.** La API no arranca si falta o mide menos de 32 bytes |
| Refresh token | No existe: al vencer el token hay que volver a iniciar sesión |

**Contenido (claims).** El token no lleva datos sensibles como la contraseña. Un ejemplo con valores de relleno:

```json
{
  "sub":    "3f2a…  (id del usuario)",
  "jti":    "9c1d…  (identificador único del token, un GUID nuevo en cada login)",
  "email":  "persona@ejemplo.com",
  "nombre": "Nombre Apellido",
  "sstamp": "…  (security stamp del usuario)",
  "rol":    "ResponsableArea",
  "areaId": "7b4e…  (solo si el usuario pertenece a un área)",
  "nbf": 1796990968, "exp": 1797019768,
  "iss": "OkrBitsion", "aud": "OkrBitsion.Clientes"
}
```

- `sub` es el identificador del usuario, y es el que usa el sistema como nombre de la identidad.
- `rol` aparece una vez por cada rol del usuario (`Administrador`, `Direccion`, `ResponsableArea` o `Consulta`). Se usa para las políticas de autorización.
- `areaId` es la base de la autorización por recurso: la API lo compara con el área del recurso pedido (ver el Objetivo 9 del Módulo II).
- `sstamp` (security stamp) permite revocar sesiones, como se explica en el punto 4.
- El payload de un JWT solo está codificado en Base64, no cifrado: cualquiera que tenga el token puede leer estos datos (correo, nombre, rol y área). Por eso no deben ir allí datos más sensibles.

### 3. Dónde se guarda y cómo se envía

- **Almacenamiento:** el frontend guarda el token en **`localStorage`**, con la clave `okr.sesion` y el valor `{ token, expira }`. Un único módulo de la aplicación lee y escribe ese valor.
- **Envío:** cada petición agrega `Authorization: Bearer <token>`.
- **Expiración en el cliente:** antes de cada pedido se compara `expira` con el reloj local, con un margen de 5 segundos. Si venció, se borra la sesión y no se llama a la red.
- **Ante un 401** de la API se borra la sesión y se marca como vencida, y la persona vuelve al login.
- **Al recargar la página**, si hay un token vigente se confirma con `GET /api/auth/yo` antes de dar la sesión por buena.

### 4. Revocación, logout y protección del login

- **Revocación casi inmediata:** en cada petición, el servidor compara el `sstamp` del token con el actual de la base y exige que el usuario esté activo. Archivar a un usuario, cambiarle el rol o reactivarlo regenera el stamp, y el token deja de servir (401). Como el resultado se guarda en una caché en memoria de 30 segundos por usuario, la demora máxima es de unos 30 segundos.
- **Logout:** solo ocurre en el cliente (se borra `localStorage`). No hay endpoint de logout en el servidor, así que un token copiado antes de salir sigue siendo válido hasta que vence, salvo que se archive la cuenta o cambie su stamp.
- **Contraseñas:** mínimo 10 caracteres, con mayúscula, minúscula, dígito y al menos 5 caracteres distintos. En el código no existe cambio ni reseteo de contraseña.
- **Fuerza bruta:** `/api/auth/*` admite 10 pedidos por minuto por IP; además hay un límite de 5 intentos de login en 5 minutos por correo y el bloqueo de cuenta de Identity. Los mensajes de error son idénticos para un usuario inexistente, archivado o con clave incorrecta, y se usa un hash señuelo para igualar los tiempos de respuesta.

### 5. Riesgos y recomendaciones

| Riesgo | Por qué importa | Recomendación |
|---|---|---|
| **Token en `localStorage`** | Cualquier JavaScript que corra en la página (un XSS) puede leerlo y robarlo. No hay `HttpOnly` que lo impida. | Es la principal debilidad de este diseño. Evaluar guardar el token en una cookie `HttpOnly; Secure; SameSite=Strict`, o mantenerlo solo en memoria con un refresh token en cookie `HttpOnly`. |
| **Sin headers de seguridad** | No se encontró `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options` ni `Referrer-Policy` en el código del repositorio (solo HSTS fuera de desarrollo). Sin una CSP, un XSS tiene vía libre para robar el token. | Agregar una CSP restrictiva y los demás headers, ya sea en la API o en el servidor web. Si ya se configuran en IIS, documentarlo. |
| **Sin refresh token y logout solo local** | Un token robado sirve hasta 8 horas. | Acortar la duración y agregar refresh con rotación, y hacer que el logout cambie el stamp o invalide el `jti`. |
| **Caché de revocación por proceso** | Con más de una instancia de la API, la revocación y los límites de intentos serían inconsistentes. | Hoy hay una sola instancia, pero hay que tenerlo en cuenta al escalar. |
| **Límite por IP detrás de un proxy** | Sin `UseForwardedHeaders`, todos los pedidos podrían verse con la IP del proxy y compartir un solo cupo (a verificar en producción). | Configurar `ForwardedHeaders` (tema del Objetivo del curso sobre el pipeline). |
| **Payload legible** | El correo, el nombre, el rol y el área viajan sin cifrar dentro del token. | Aceptable mientras no se agreguen datos sensibles. |

**Cómo comprobarlo en vivo** (no se hizo para este documento): iniciar sesión y mirar en las herramientas del navegador la pestaña *Application → Cookies* (debería estar vacía para el sitio), la respuesta del login (que no debería traer ningún `Set-Cookie`) y *Local Storage* (donde aparece la clave `okr.sesion`).
