# Módulo VI — Objetivo 2: Ejercicio de Defensa .NET + Angular — Token anti-CSRF (Antiforgery)

## Consigna

La siguiente Web API de ASP.NET Core autentica con una cookie de sesión y es consumida por una SPA Angular. Un atacante controla un sitio externo y la víctima es un usuario autenticado legítimo de la aplicación.

1. Identificá las tres acciones vulnerables a CSRF del `AccountController` y escribí, para cada una, la página HTML mínima del atacante (formulario o imagen) que la dispararía. Indicá cuál de las tres se explota incluso con `SameSite=Lax` y por qué.
2. Corregí el servidor (`Program.cs`): configurá la cookie de autenticación con `SameSite`, `HttpOnly` y `Secure`; registrá `AddAntiforgery` con el header `X-XSRF-TOKEN`; exigí la validación en TODOS los métodos que modifican estado usando `AutoValidateAntiforgeryTokenAttribute` como filtro global (y no atributo por atributo).
3. Escribí el endpoint que entrega el token a la SPA: debe emitir una cookie `XSRF-TOKEN` legible por JavaScript (`HttpOnly = false`) con el request token generado por `IAntiforgery`. Explicá por qué ESA cookie no es la de sesión y por qué es aceptable que JavaScript la lea.
4. Corregí la acción que cambia el email para que use POST/PUT y no GET.
5. Explicá cómo Angular completa el circuito: qué hace `HttpClient` con la cookie `XSRF-TOKEN`, a qué peticiones agrega el header `X-XSRF-TOKEN` (métodos y URLs) y cuándo NO lo hace. ¿Qué pasa si la API vive en otro dominio?
6. Explicá por qué el atacante no puede leer ni adivinar el token desde su sitio, y qué pasaría si el servidor validara solo que "exista" el header pero no que coincida con el token emitido.
7. Bonus: agregá la validación del header `Origin` como segunda capa y explicá qué ataques cubre que el token no cubre.

**Formato de entrega:** Enlace al archivo `.md` con el código corregido (o enlace a un repositorio/gist).

### Código vulnerable de partida

```csharp
[Authorize]
[ApiController]
[Route("api/[controller]")]
public class AccountController : ControllerBase
{
    private readonly AppDbContext _db;
    public AccountController(AppDbContext db) => _db = db;

    // (A) POST /api/account/transfer
    [HttpPost("transfer")]
    public async Task<IActionResult> Transfer([FromForm] string to, [FromForm] decimal amount)
    {
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
        await _db.CreateTransferAsync(userId!, to, amount);
        return Ok();
    }

    // (B) POST /api/account/password
    [HttpPost("password")]
    public async Task<IActionResult> ChangePassword([FromBody] ChangePasswordDto dto)
    {
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
        await _db.SetPasswordAsync(userId!, dto.NewPassword);
        return NoContent();
    }

    // (C) GET /api/account/email?value=nuevo@correo.com
    [HttpGet("email")]
    public async Task<IActionResult> ChangeEmail([FromQuery] string value)
    {
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
        await _db.SetEmailAsync(userId!, value);
        return NoContent();
    }
}
```

Ninguna de las tres valida el **origen/intención** de la petición: solo confían en que llegue la cookie de sesión (`[Authorize]`). Cumplen las tres condiciones de CSRF (ver Módulo 6 / Objetivo 1): acción relevante + sesión por cookie automática + parámetros 100% predecibles.

---

## 1) Las tres acciones vulnerables y el HTML mínimo del atacante

### (A) `POST /api/account/transfer` — transferencia de dinero

Usa `[FromForm]`, es decir, espera `application/x-www-form-urlencoded` (o `multipart/form-data`): es el **CSRF de manual**, un `<form>` HTML corriente lo dispara sin ningún truco.

```html
<!doctype html>
<html>
  <body onload="document.forms[0].submit()">
    <form action="https://app.bitsion.com/api/account/transfer" method="POST">
      <input type="hidden" name="to" value="ES9121000418450200051332">
      <input type="hidden" name="amount" value="500">
    </form>
  </body>
</html>
```

El navegador de la víctima hace el POST, adjunta la cookie de sesión de `app.bitsion.com` automáticamente, y el servidor la procesa como legítima.

### (B) `POST /api/account/password` — cambio de contraseña (JSON)

Esta es la más sutil, porque usa `[FromBody] ChangePasswordDto` esperando **JSON**, y un `<form>` HTML **no puede** poner `Content-Type: application/json` (solo permite `application/x-www-form-urlencoded`, `multipart/form-data` o `text/plain`). Por eso un form "ingenuo" con campos normales no sirve para este endpoint.

Pero existe el truco clásico de **"JSON CSRF" con `enctype="text/plain"`**: se arma un único campo cuyo *nombre* es el comienzo del JSON y cuyo *valor* es el cierre, de modo que el cuerpo final — aunque viaja con `Content-Type: text/plain` — es JSON válido si se lo ignora todo después del último campo útil:

```html
<!doctype html>
<html>
  <body onload="document.forms[0].submit()">
    <form action="https://app.bitsion.com/api/account/password"
          method="POST" enctype="text/plain">
      <input type="hidden"
             name='{"newPassword":"Pwned123!","x":"'
             value='"}'>
    </form>
  </body>
</html>
```

Esto produce un body literal:

```
{"newPassword":"Pwned123!","x":"="}
```

que **sí** es JSON válido (el `x` de relleno se ignora). **Esto solo funciona si el servidor no exige estrictamente `Content-Type: application/json`** para activar el *input formatter* — el `[FromBody]` por defecto de ASP.NET Core SÍ lo exige (con `text/plain` normalmente devuelve 415), así que en una configuración por defecto este endpoint concreto está parcialmente protegido por accidente. Lo marco igual como **vulnerable de fondo** porque: (1) no tiene ninguna defensa real anti-CSRF (solo cookie), (2) cualquier variante de la API algo más permisiva con el content-type, o expuesta además vía CORS con credenciales mal configurado, vuelve a abrir el vector, y (3) el ejercicio pide tratar sus tres acciones como vulnerables porque **ninguna** valida intención — la mitigación real del punto 2 (filtro global de antiforgery) cierra las tres por igual, sin depender de esta casualidad del content-type.

### (C) `GET /api/account/email?value=...` — cambio de email

Es GET, así que ni siquiera hace falta un formulario: alcanza con cualquier recurso que el navegador cargue solo, como una imagen.

```html
<img src="https://app.bitsion.com/api/account/email?value=atacante@evil.com" style="display:none">
```

### ¿Cuál se explota incluso con `SameSite=Lax`?

**La (C), `ChangeEmail` por GET** — pero **no** con el `<img>` de arriba, sino con una **navegación de nivel superior** (top-level): un link, una redirección, o un `<form method="GET">` que se auto-envía.

```html
<!doctype html>
<html>
  <body onload="document.forms[0].submit()">
    <form action="https://app.bitsion.com/api/account/email" method="GET">
      <input type="hidden" name="value" value="atacante@evil.com">
    </form>
  </body>
</html>
```

**Por qué:** `SameSite=Lax` (el default moderno) bloquea la cookie en **subrecursos cross-site** (`<img>`, `<iframe>`, `fetch`) sin importar el método, y en **POST** cross-site siempre — pero **sí** deja viajar la cookie en una **navegación GET de nivel superior** (clicar un link, escribir la URL, o un `<form method="GET">` que recarga la página completa), porque ese es justamente el caso de uso que Lax quiere preservar ("vengo de un link externo y sigo logueado"). Como `ChangeEmail` es un **GET que modifica estado**, viola la semántica HTTP que Lax asume (GET = *safe*/idempotente) y queda expuesto igual. Las acciones (A) y (B) son POST: con `SameSite=Lax` ya quedan bloqueadas sin necesitar el token (aunque el token sigue siendo necesario como defensa principal — `Lax` por sí solo no cubre todos los navegadores/escenarios y es una capa, no el control primario).

---

## 2) `Program.cs` corregido

```csharp
using Microsoft.AspNetCore.Antiforgery;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Mvc;

var builder = WebApplication.CreateBuilder(args);

// --- Cookie de autenticación (sesión) ---
builder.Services
    .AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options =>
    {
        options.Cookie.Name         = "__Host-auth";       // prefijo __Host-: exige Secure, Path=/, sin Domain
        options.Cookie.HttpOnly     = true;                 // JS NO puede leer la cookie de sesión
        options.Cookie.SecurePolicy = CookieSecurePolicy.Always; // solo HTTPS
        options.Cookie.SameSite     = SameSiteMode.Strict;  // la SPA y la API comparten origen -> Strict no rompe nada
        options.ExpireTimeSpan      = TimeSpan.FromMinutes(30);
        options.SlidingExpiration   = true;
    });

// --- Filtro global: exige antiforgery en TODO método que modifique estado ---
// AutoValidateAntiforgeryTokenAttribute ya sabe ignorar GET/HEAD/OPTIONS/TRACE
// (los "safe methods") y validar el token en POST/PUT/PATCH/DELETE.
builder.Services.AddControllers(options =>
{
    options.Filters.Add(new AutoValidateAntiforgeryTokenAttribute());
});

// --- Antiforgery: cookie legible por JS + header personalizado ---
builder.Services.AddAntiforgery(options =>
{
    options.HeaderName = "X-XSRF-TOKEN";            // header que Angular agrega automáticamente
    options.Cookie.Name = "XSRF-TOKEN";
    options.Cookie.HttpOnly = false;                // Angular necesita leerla desde JS
    options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
    options.Cookie.SameSite = SameSiteMode.Strict;
});

var app = builder.Build();

app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

**Por qué el filtro global y no `[ValidateAntiForgeryToken]` por acción:** poner el atributo a mano en cada endpoint es frágil — alcanza con que alguien agregue un controller nuevo y se olvide del atributo para reabrir el agujero. `options.Filters.Add(new AutoValidateAntiforgeryTokenAttribute())` lo aplica **a todos los controllers por defecto**, "seguro por diseño": un endpoint nuevo que modifique estado queda protegido automáticamente sin que nadie tenga que acordarse, y los GET quedan exceptuados también automáticamente (no hace falta `[IgnoreAntiforgeryToken]` en cada lectura).

---

## 3) Endpoint que entrega el token a la SPA

```csharp
[ApiController]
[Route("api/[controller]")]
public class AntiforgeryController : ControllerBase
{
    private readonly IAntiforgery _antiforgery;
    public AntiforgeryController(IAntiforgery antiforgery) => _antiforgery = antiforgery;

    // GET /api/antiforgery/token — la SPA lo llama al arrancar (o en el bootstrap de la app)
    [HttpGet("token")]
    [IgnoreAntiforgeryToken] // es GET, no modifica estado: no corresponde exigir el token acá
    public IActionResult GetToken()
    {
        var tokens = _antiforgery.GetAndStoreTokens(HttpContext);

        Response.Cookies.Append("XSRF-TOKEN", tokens.RequestToken!, new CookieOptions
        {
            HttpOnly = false,   // Angular necesita leerla con document.cookie
            Secure = true,
            SameSite = SameSiteMode.Strict
        });

        return NoContent();
    }
}
```

### ¿Por qué `XSRF-TOKEN` NO es la cookie de sesión, y por qué está bien que JS la lea?

Son **dos cookies con roles completamente distintos**:

- **`__Host-auth` (sesión):** es la que prueba **identidad** ante el servidor — "esta petición es de este usuario autenticado". Si un atacante la consigue (vía XSS, por ejemplo), puede impersonar a la víctima directamente. Por eso **tiene que ser `HttpOnly`**: ni siquiera el propio JS legítimo necesita leerla, el navegador la adjunta solo.
- **`XSRF-TOKEN` (anti-CSRF):** **no prueba identidad ni autoriza nada por sí sola.** Es solo un valor aleatorio que el servidor emitió y que el cliente debe **devolver en un header** (`X-XSRF-TOKEN`) para demostrar que la petición salió de **JavaScript que corre en el propio origen** (único que puede leer esa cookie por Same-Origin Policy, ver punto 6) y no de un `<form>` cross-site ciego. Es la mitad "legible" del patrón **Double Submit Cookie**: la protección no está en que el valor sea secreto para el navegador de la víctima, sino en que **un sitio atacante no puede leerla ni, por lo tanto, reproducirla en el header**. Que JS la pueda leer es, de hecho, **el requisito** para que el patrón funcione — si fuera `HttpOnly`, Angular no podría copiarla al header y el mecanismo no existiría.

Por eso está bien tener una cookie `HttpOnly=false`: **no es un error de configuración**, es el diseño correcto del patrón, siempre que la cookie de **sesión** (la que sí importa proteger de XSS) se mantenga `HttpOnly=true`.

---

## 4) `ChangeEmail` corregido: de GET a PUT

```csharp
// (C) PUT /api/account/email
// Body (JSON): { "value": "nuevo@correo.com" }
[HttpPut("email")]
public async Task<IActionResult> ChangeEmail([FromBody] ChangeEmailDto dto)
{
    var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
    await _db.SetEmailAsync(userId!, dto.Value);
    return NoContent();
}

public record ChangeEmailDto(string Value);
```

Con esto, `ChangeEmail` deja de ser un GET "que en realidad escribe" (violación de la semántica HTTP que habilitaba el bypass de `SameSite=Lax` del punto 1) y pasa a quedar cubierto, igual que `Transfer` y `ChangePassword`, por el filtro global `AutoValidateAntiforgeryTokenAttribute` del punto 2 — que solo exige el token en métodos no-seguros (`PUT` incluido).

---

## 5) Cómo Angular completa el circuito

```ts
// app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient, withXsrfConfiguration } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(
      withXsrfConfiguration({ cookieName: 'XSRF-TOKEN', headerName: 'X-XSRF-TOKEN' })
    ),
  ],
};
```

1. **Lectura de la cookie:** el `HttpXsrfInterceptor` interno de Angular, en cada request, lee el valor de la cookie `XSRF-TOKEN` con `document.cookie` (puede hacerlo porque es `HttpOnly=false`, punto 3).
2. **A qué peticiones agrega el header:** Angular agrega automáticamente `X-XSRF-TOKEN: <valor>` en las peticiones con **métodos "mutantes"** (`POST`, `PUT`, `PATCH`, `DELETE`) — **no** en `GET`/`HEAD`, porque no tiene sentido validar antiforgery en lecturas (coincide con lo que el servidor exceptúa en el punto 2).
3. **A qué URLs:** solo a peticiones dirigidas al **mismo origen** en el que corre la SPA (o a orígenes que se declaren explícitamente como confiables). Angular hace esto **a propósito**: si agregara el header a cualquier URL (incluidas APIs de terceros), estaría filtrando el valor del token a dominios ajenos.
4. **Cuándo NO lo hace:** en `GET`/`HEAD` (no corresponde), si la cookie `XSRF-TOKEN` todavía no existe (hay que haber llamado antes al endpoint del punto 3), y en peticiones **cross-origin** no declaradas explícitamente como confiables.

### ¿Qué pasa si la API vive en otro dominio?

Se rompen **dos cosas a la vez**, no solo una:

- **Cookies con scope de dominio:** si la API está en `api.otrodominio.com` y la SPA en `app.bitsion.com`, la cookie `XSRF-TOKEN` que puso la API queda scopeada a `api.otrodominio.com`. El JavaScript de la SPA, corriendo en el origen `app.bitsion.com`, **no puede leer** una cookie de otro dominio — no es una restricción de Angular, es el modelo de cookies del navegador. (Se puede mitigar parcialmente compartiendo un dominio padre con `Domain=.bitsion.com` si API y SPA son subdominios del mismo sitio — ahí sí son "same-site" aunque no "same-origin".)
- **Angular no agrega el header a orígenes no confiables por defecto:** aunque de algún modo la cookie fuera legible, `HttpClient` no va a mandar `X-XSRF-TOKEN` a una URL cross-origin salvo que se la declare explícitamente como permitida en la configuración.
- Y además, **CORS** tiene que estar correctamente configurado en la API (`Access-Control-Allow-Origin` exacto al dominio de la SPA, `Access-Control-Allow-Credentials: true`, y `Access-Control-Allow-Headers` incluyendo `X-XSRF-TOKEN`) para que el navegador siquiera permita que la petición cross-origin con cookies y header custom salga del lado del cliente.

**Conclusión:** API y SPA en dominios distintos rompen el circuito en varios puntos a la vez; la solución recomendada es servir API y SPA bajo el **mismo sitio** (mismo dominio o subdominios del mismo *site*), no "arreglar" CORS a mano para sostener cookies cross-site.

---

## 6) Por qué el atacante no puede leer ni adivinar el token, y qué pasa si solo se valida "que exista"

**No puede leerlo:** la cookie `XSRF-TOKEN` vive bajo el dominio `app.bitsion.com`. Un script corriendo en `evil.com` no tiene ningún API del navegador que le permita leer `document.cookie` de otro origen — los cookies están aislados por dominio **independientemente de CORS**; esto no es una política configurable, es el modelo base del navegador. Y aunque el atacante lograra que el navegador de la víctima **envíe** la cookie en una petición (eso sí pasa siempre, automático), nunca **ve su valor**.

**No puede adivinarlo:** `IAntiforgery` genera el token con un **generador criptográficamente seguro**, y además lo protege con **Data Protection** (firmado/cifrado con una clave del servidor) — no es simplemente "un string random largo", es un valor atado criptográficamente a la sesión/usuario que el servidor puede validar sin que sea factible forjarlo por fuerza bruta.

**¿Y si el servidor solo validara "¿existe el header `X-XSRF-TOKEN`?" sin comparar el valor contra el token emitido?** Sería una defensa débil, pero no inútil del todo, por una razón específica: **un `<form>` HTML (o una `<img>`) no puede agregar headers HTTP personalizados**, solo el `Content-Type` dentro de un set muy limitado. Esto significa que el CSRF "clásico" vía HTML puro —el de este mismo ejercicio— **ya quedaría bloqueado** con solo exigir la presencia del header, porque el atacante no tiene forma de ponerlo.

Pero esa falsa sensación de seguridad se cae en escenarios más avanzados:
- Si la API tiene **CORS mal configurado** (ej. `Access-Control-Allow-Origin` reflejando cualquier origen + `Access-Control-Allow-Credentials: true`), un atacante **sí** puede hacer un `fetch` desde su sitio con un header `X-XSRF-TOKEN: cualquier-cosa` — y si el servidor solo chequea "existe", pasa.
- Un **subdominio hermano comprometido** (same-site, distinto origen) podría, bajo ciertas configuraciones de cookies, intentar envenenar el valor y de todos modos poner el header con cualquier valor vía `fetch`.
- Es simplemente **mala práctica criptográfica**: un control que no compara contra un valor esperado no es una prueba de nada, es solo "ruido" que funciona hoy por casualidad (porque HTML puro no puede setear headers) y se rompe en cuanto aparece *cualquier* otro vector que sí pueda. Por eso `IAntiforgery`/`AutoValidateAntiforgeryTokenAttribute` **siempre comparan el valor del header contra el token real asociado a la sesión**, nunca solo su presencia.

---

## 7) Bonus — validación de `Origin` como segunda capa

```csharp
public class OriginValidationMiddleware
{
    private readonly RequestDelegate _next;

    private static readonly HashSet<string> AllowedOrigins = new(StringComparer.OrdinalIgnoreCase)
    {
        "https://app.bitsion.com"
    };

    public OriginValidationMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext context)
    {
        var method = context.Request.Method;
        var isStateChanging = HttpMethods.IsPost(method) || HttpMethods.IsPut(method)
            || HttpMethods.IsPatch(method) || HttpMethods.IsDelete(method);

        if (isStateChanging)
        {
            var origin = context.Request.Headers.Origin.ToString();

            // fallback a Referer si el navegador no manda Origin (algunos casos legítimos lo omiten)
            string? source = !string.IsNullOrEmpty(origin)
                ? origin
                : Uri.TryCreate(context.Request.Headers.Referer.ToString(), UriKind.Absolute, out var refUri)
                    ? refUri.GetLeftPart(UriPartial.Authority)
                    : null;

            if (source is null || !AllowedOrigins.Contains(source))
            {
                context.Response.StatusCode = StatusCodes.Status403Forbidden;
                await context.Response.WriteAsync("Origen no permitido.");
                return;
            }
        }

        await _next(context);
    }
}
```

Registro en `Program.cs`, antes de `UseAuthentication`:

```csharp
app.UseHttpsRedirection();
app.UseMiddleware<OriginValidationMiddleware>(); // 2da capa, antes de autenticación
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
```

### ¿Qué cubre esta capa que el token anti-CSRF no cubre?

- **Defensa en profundidad ante errores de configuración del propio anti-CSRF:** si mañana alguien agrega un controller nuevo, un `Minimal API` endpoint, o cualquier ruta que por accidente quede **fuera** del filtro global `AutoValidateAntiforgeryTokenAttribute` (por ejemplo, un endpoint registrado con `MapPost` directo fuera de MVC, que el filtro de `AddControllers` no alcanza a cubrir), la validación de `Origin` sigue actuando como red de contención — es un control **independiente** del mecanismo de tokens, así que un bug o un olvido en uno no tumba al otro.
- **No depende de estado ni de que exista una cookie previa:** el token anti-CSRF requiere que la SPA haya llamado antes al endpoint del punto 3 para tener la cookie `XSRF-TOKEN`. Validar `Origin` es **stateless** — funciona incluso si por algún motivo ese paso previo falló, se perdió la cookie, o el cliente es simple (no-SPA).
- **Cubre vectores que directamente no pasan por el flujo de tokens**, como un error de **CORS demasiado permisivo**: aunque el navegador deje pasar un `fetch` cross-origin con credenciales por una mala configuración de CORS, si el `Origin` real del request no está en la whitelist, esta capa lo corta **antes** de llegar siquiera a evaluar el token.
- Protege contra **ataques de "confused deputy" vía proxies o integraciones** que reenvían peticiones de terceros conservando cookies de sesión pero sin pasar por la generación normal del token.

### Qué NO cubre (sigue haciendo falta el token)

- **No cubre XSS.** Un script inyectado en `app.bitsion.com` hace sus peticiones **desde ese mismo origen**, así que el header `Origin` es perfectamente legítimo — exactamente la misma limitación de fondo del token anti-CSRF (Módulo 6 / Objetivo 1, punto 7).
- Depende de que el navegador **mande** `Origin`/`Referer`; algunas configuraciones de privacidad o proxies pueden omitirlos en ciertos casos legítimos no-CSRF, por lo que un diseño muy estricto (rechazar *todo* lo que no traiga `Origin`) puede generar falsos positivos en integraciones server-to-server reales — por eso se usa como **segunda capa**, nunca en reemplazo del token.

---

## Lo que deja el ejercicio

- Las tres acciones del `AccountController` eran vulnerables por la misma razón: **ninguna validaba intención**, solo cookie de sesión. El GET que modifica estado es, además, el único explotable con solo `SameSite=Lax` (vía navegación top-level), porque rompe la semántica HTTP que esa política asume.
- La corrección correcta es un **filtro global** (`AutoValidateAntiforgeryTokenAttribute`), no atributos sueltos por acción — así un endpoint nuevo queda protegido por defecto.
- El patrón de la cookie `XSRF-TOKEN` (Double Submit Cookie) funciona porque, aunque sea legible por JS, **solo JS del propio origen puede leerla** (SOP) — la cookie de sesión sigue siendo `HttpOnly`, son roles distintos y no deben confundirse.
- Angular automatiza el circuito con `withXsrfConfiguration`, pero **el mecanismo se rompe si API y SPA no comparten dominio**: cookies con scope distinto, header no enviado a orígenes no confiables, y CORS que hay que configurar con cuidado si no se puede evitar.
- Validar solo "que exista" el header, sin comparar valores, funciona hoy por una casualidad (HTML puro no puede setear headers custom) y se cae apenas aparece CORS mal configurado — comparar siempre contra el valor real emitido.
- `Origin`/`Referer` es una **capa adicional barata y sin estado**, útil contra errores de configuración y endpoints que escapen al filtro global, pero no reemplaza al token ni ayuda contra XSS.
