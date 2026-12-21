# Módulo VI — Objetivo 3: Actividad React — Explicá el flujo de un ataque CSRF

## Consigna

Una SPA React (Vite) se sirve desde `https://app.bitsion.example` y consume una API ASP.NET Core en `https://api.bitsion.example`. La sesión se guarda en una cookie, y un componente envía la orden de pago con `fetch`. La tarea es explicar, como si se lo contaras a un equipo de desarrollo que nunca vio CSRF, cómo un atacante abusa de esta aplicación.

1. Dibujá el flujo del ataque paso a paso con un diagrama de secuencia (Mermaid) con estos actores: Víctima (navegador), sitio atacante, SPA React y API. Numerá cada mensaje e indicá qué cookies viajan y cuáles NO.
2. Redactá el HTML del sitio atacante y respondé: ¿por qué la víctima no ve nada raro? ¿Por qué la API cree que la petición es legítima? ¿Qué parte del ataque se ejecuta en el navegador de la víctima y cuál en el servidor?
3. El equipo dice: "Usamos React, que escapa todo, así que estamos protegidos". Refutalo: ¿React previene CSRF? ¿Por qué la protección contra XSS que da JSX no tiene relación con este ataque?
4. Analizá el código del componente: ¿qué hace `credentials: 'include'` y por qué es una pieza clave del problema? ¿Qué cambia si la API usa un JWT que React guarda en memoria y manda en el header `Authorization`? ¿Y si lo guarda en `localStorage`? Compará el riesgo de CSRF y el de XSS en cada caso.
5. La API configura CORS con un origen específico y `AllowCredentials`. ¿CORS protege contra CSRF? Explicá qué bloquea y qué NO bloquea (pista: peticiones simples y el preflight).
6. Proponé la solución para ESTE stack: indicá cómo React obtiene el token anti-CSRF, dónde lo guarda y cómo lo agrega en cada petición que modifica estado. Aclará qué flags de cookie configurarías.
7. Bonus: ¿cómo cambia el ataque si el sitio atacante y la API comparten el mismo sitio (por ejemplo, un subdominio comprometido en `blog.bitsion.example`)? ¿`SameSite` alcanza en ese caso?

**Formato de entrega:** Enlace al archivo `.md` con el diagrama y las respuestas.

### Código vulnerable de partida

```jsx
// PaymentForm.jsx
import { useState } from 'react';

export default function PaymentForm() {
  const [to, setTo] = useState('');
  const [amount, setAmount] = useState(0);

  async function pay(e) {
    e.preventDefault();
    await fetch('https://api.bitsion.example/api/payments', {
      method: 'POST',
      credentials: 'include',            // envía la cookie de sesión
      headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
      body: new URLSearchParams({ to, amount }),
    });
  }

  return (
    <form onSubmit={pay}>
      <input value={to} onChange={(e) => setTo(e.target.value)} placeholder="CBU destino" />
      <input type="number" value={amount} onChange={(e) => setAmount(e.target.value)} />
      <button type="submit">Pagar</button>
    </form>
  );
}
```

```http
Set-Cookie: .Bitsion.Session=CfDJ8...; Path=/; Secure; HttpOnly
```

---

## 1) Diagrama de secuencia del ataque

```mermaid
sequenceDiagram
    participant V as Víctima (navegador)
    participant A as Sitio atacante
    participant S as SPA React (app.bitsion.example)
    participant P as API (api.bitsion.example)

    V->>S: 1. Abre la SPA e ingresa usuario/clave
    S->>P: 2. POST /login (fetch, sin cookie todavía)
    P-->>V: 3. 200 OK + Set-Cookie: .Bitsion.Session=...; Secure; HttpOnly
    Note over V,P: Cookie guardada en el navegador, con Domain = api.bitsion.example.<br/>Sesión activa; la víctima sigue navegando (misma pestaña u otra).
    V->>A: 4. Visita sitio-atacante.com (link, anuncio, redes)
    A-->>V: 5. Entrega HTML con un &lt;form&gt; oculto hacia la API + autosubmit a un iframe invisible
    V->>P: 6. POST /api/payments {to, amount}
    Note over V,P: Esta petición la DISPARA el HTML de A, pero la ENVÍA el navegador de V.<br/>SÍ viaja la cookie .Bitsion.Session (automática, dominio api.bitsion.example).<br/>NO viaja ninguna cookie de sitio-atacante.com (dominios distintos, no se comparten).<br/>La SPA React (S) no interviene en ningún momento de este paso.
    P-->>V: 7. 200 OK — el pago ya se ejecutó, con los datos elegidos por el atacante
    Note over A,P: El sitio atacante nunca ve esta respuesta: no la necesita.<br/>Solo le importaba que la petición se ejecutara.
```

**Nota importante sobre el paso 6:** para que esta cookie viaje tal cual, no tiene que estar bloqueada por `SameSite`. El `Set-Cookie` del enunciado **no declara `SameSite` explícitamente**; los navegadores modernos (Chrome/Edge/Firefox actuales) tratan la ausencia del atributo como `SameSite=Lax` por defecto — y `Lax` **sí bloquea** un POST cross-site como este. Esto no invalida el ejercicio: lo trato igual como vulnerable porque (a) depender de un *default implícito* del navegador nunca es una defensa aceptable — un navegador viejo, un WebView embebido o un cliente no estándar puede no aplicarlo, y (b) aunque `Lax` bloquee este vector puntual, no alcanza contra otros (como el `GET` que modifica estado del Objetivo 2, o el escenario del bonus de este mismo objetivo). La solución real (punto 6) nunca debe apoyarse solo en `SameSite` implícito: necesita declararlo explícitamente **y** sumar el token anti-CSRF.

---

## 2) HTML del sitio atacante

```html
<!doctype html>
<html lang="es">
<head><title>Las 10 mejores recetas de asado</title></head>
<body>
  <h1>Las 10 mejores recetas de asado que no sabías</h1>
  <p>Cargando el artículo completo...</p>

  <iframe name="hidden-frame" style="display:none"></iframe>
  <form id="csrf-form"
        action="https://api.bitsion.example/api/payments"
        method="POST"
        target="hidden-frame">
    <input type="hidden" name="to" value="ES0000111122223333444455">
    <input type="hidden" name="amount" value="999999">
  </form>

  <script>
    document.getElementById('csrf-form').submit();
  </script>
</body>
</html>
```

El `target="hidden-frame"` hace que la respuesta del POST se cargue dentro de un `<iframe>` de `display:none`: la pestaña visible de la víctima nunca navega a ningún otro lado, nunca parpadea, nunca muestra un error — sigue mostrando el "artículo de recetas" todo el tiempo.

### ¿Por qué la víctima no ve nada raro?

Porque **nada visible cambia**. El formulario nunca se renderiza (o se renderiza invisible), el envío ocurre en un iframe oculto, y la página que la víctima ve en todo momento es contenido inocuo (el "artículo"). No hay popup, no hay redirect, no hay mensaje de error visible aunque el pago fallara — el ataque es puramente de fondo, silencioso, y toma milisegundos.

### ¿Por qué la API cree que la petición es legítima?

Porque, desde el punto de vista del servidor, **la petición es indistinguible** de una hecha por la propia SPA: mismo método (`POST`), mismo endpoint, mismo `Content-Type`, y sobre todo **trae la cookie de sesión válida** — el navegador la adjunta automáticamente a cualquier petición dirigida a `api.bitsion.example`, sin que a la API le conste (ni tenga forma de comprobar) **qué página HTML** disparó esa petición. El servidor solo ve bytes HTTP + una cookie válida; no sabe ni le importa si esos bytes salieron de un `fetch()` en React o de un `<form>` en un sitio ajeno.

### ¿Qué parte ocurre en el navegador de la víctima y cuál en el servidor?

**Todo el "ataque" propiamente dicho ocurre en el navegador de la víctima**, usando el HTML/JS que sirvió el atacante: armar el formulario, dispararlo, mantener la apariencia inocente. El **servidor del atacante** solo tuvo que hacer una cosa, una única vez: alojar esa página HTML estática — no ejecuta nada más, no habla con la API en ningún momento (quien habla con la API es siempre el navegador de la víctima). Del lado de **la API**, lo único que ocurre es su lógica de negocio normal (crear el pago), porque recibió una petición que pasó su chequeo de autenticación (cookie válida) sin ningún control adicional de "intención" de la petición.

---

## 3) "Usamos React, que escapa todo" — por qué eso NO protege contra CSRF

**React/JSX no previene CSRF, y la confusión del equipo es entender mal QUÉ protege el auto-escapado de JSX.**

El escapado de JSX ataca un problema completamente distinto: cuando React renderiza `{variable}` dentro de JSX, **codifica el texto como contenido textual seguro** (convierte `<`, `>`, `&`, comillas, etc.) para que un string controlado por un usuario no se convierta en **markup/código** al insertarse en el DOM — eso es la defensa contra **XSS**, un problema de **salida** (cómo se renderiza un dato dentro de la propia app).

**CSRF es un problema de entrada en un dominio distinto, no de salida en el propio.** El bug de CSRF no es "un dato se interpreta como código": es "**el servidor confía en que una petición, por venir con una cookie válida, refleja la intención real del usuario**" — y esa confianza se rompe desde una página **completamente ajena** a la aplicación (`sitio-atacante.com`), que React **ni siquiera sabe que existe**. El escapado de JSX actúa únicamente sobre lo que la propia SPA renderiza en su propio DOM; no tiene ninguna injerencia sobre qué HTML sirve o qué `<form>` dispara un sitio externo. Son dos superficies de ataque que no se tocan: una vive **dentro** de la página de confianza (XSS), la otra vive **fuera** de ella, en un origen distinto que el usuario simplemente visita en otra pestaña (CSRF).

**Prueba contundente:** una SPA React 100% libre de XSS (sin un solo `dangerouslySetInnerHTML`, todo renderizado vía JSX normal) es **igualmente vulnerable** al ataque descripto arriba — porque el ataque **no necesita inyectar nada dentro de React en absoluto**. El HTML malicioso del atacante vive enteramente fuera del alcance de la aplicación; React nunca llega a renderizarlo ni a procesarlo.

---

## 4) `credentials: 'include'`, y qué cambia con JWT (memoria vs `localStorage`)

### ¿Qué hace `credentials: 'include'`?

Le dice a `fetch` que **adjunte las cookies aunque la petición sea cross-origin**. Por default, `fetch` **omite** las cookies en requests a un origen distinto del de la página (`app.bitsion.example` ≠ `api.bitsion.example`, son orígenes distintos aunque compartan dominio raíz); `credentials: 'include'` fuerza a incluirlas igual. Es **necesario para que la SPA legítima funcione**: como la cookie de sesión la emite `api.bitsion.example` y el código JS corre en `app.bitsion.example`, sin esta opción el navegador jamás mandaría la cookie en los `fetch` reales de la app.

**¿Por qué es una pieza clave del problema (y no la causa raíz)?** Ojo con una confusión común: `credentials: 'include'` es una opción de **la llamada `fetch` de la app legítima**, no algo que el atacante pueda controlar ni necesite. El `<form>` cross-site del punto 2 **no usa `fetch` en absoluto** y de todos modos manda la cookie — un `<form>` HTML **siempre** adjunta las cookies del dominio destino automáticamente, sin que ningún código JS lo decida. Entonces, ¿por qué importa? Porque `credentials: 'include'` es la evidencia de que **la arquitectura misma** (API y SPA en subdominios distintos) obliga a que las cookies viajen cross-origin para que la app funcione — es decir, el equipo ya tuvo que "abrir la puerta" al envío de cookies entre orígenes distintos para su propio uso legítimo, y esa misma puerta —el navegador adjuntando la cookie a cualquier petición hacia `api.bitsion.example`— es la que el atacante reutiliza sin pedir permiso.

### ¿Qué cambia con un JWT en memoria + header `Authorization`?

**El CSRF descripto deja de ser posible contra este endpoint.** El header `Authorization` **nunca lo agrega el navegador solo**: tiene que ponerlo a mano el JS de la app en cada llamada. Un `<form>` cross-site no tiene forma de agregar headers personalizados, y un `fetch` del atacante tampoco puede leer una variable en memoria de otro origen (Same-Origin Policy) para copiar su valor. Sin la credencial viajando "sola", no hay condición 2 de CSRF (ver Objetivo 1, punto 3) — el ataque de este ejercicio directamente no aplica.

**Pero el riesgo no desaparece, se traslada a XSS:** si en algún momento existe un XSS activo en la app (mientras el usuario la está usando y el JWT está cargado en memoria), un script inyectado corre en el **mismo origen** y puede leer esa variable igual que cualquier otro código de la app — exfiltrar el JWT directamente. La ventaja de "memoria" es que el token **no persiste** entre recargas de página ni entre pestañas: si no hay XSS corriendo *en ese momento exacto*, no hay nada que robar. Es una ventana de exposición más chica, no una eliminación del riesgo.

### ¿Y si el JWT se guarda en `localStorage`?

Misma inmunidad a CSRF que en memoria (el navegador tampoco adjunta `localStorage` automáticamente a ninguna petición), **pero el riesgo de XSS es sensiblemente mayor**: `localStorage` **persiste** entre recargas, cierres de pestaña y sesiones del navegador. Cualquier XSS —incluso uno que se ejecute **mucho después**, en una visita posterior, sin que el usuario esté "haciendo" nada en ese momento— puede hacer `localStorage.getItem('token')` y robar un token que sigue siendo válido. La ventana de explotación pasa de "mientras el usuario usa la app activamente" a "en cualquier momento mientras el token no haya expirado", que suele ser mucho más amplia.

### Comparación

| Mecanismo de credencial | Riesgo CSRF | Riesgo XSS |
|---|---|---|
| Cookie de sesión + `credentials: 'include'` | **Alto** sin defensas (es exactamente este ejercicio) | Bajo si la cookie es `HttpOnly` (JS no puede leerla directamente) |
| JWT en memoria, header `Authorization` | **Nulo** (el navegador no agrega el header solo) | Igual de grave **si hay un XSS corriendo en ese instante** (puede leer la variable), pero no persiste entre recargas |
| JWT en `localStorage`, header `Authorization` | **Nulo** (igual que memoria) | **Alto**: cualquier XSS, en cualquier momento posterior mientras el token no expiró, puede leerlo y exfiltrarlo |

---

## 5) ¿CORS protege contra CSRF?

**No, no de forma general — y en este endpoint puntual, prácticamente nada.** Hay que separar dos cosas que CORS controla (o no):

**Lo que CORS NUNCA controla:** las **navegaciones/envíos de formularios HTML normales** (`<form>`). CORS es un mecanismo que existe para que **JavaScript** (vía `fetch`/`XHR`) pueda **leer la respuesta** de una petición cross-origin si el servidor lo autoriza explícitamente — nunca fue diseñado para restringir que un `<form>` apunte a cualquier dominio, porque eso es parte del funcionamiento básico de la web desde siempre (y es, de hecho, la raíz histórica de CSRF). Por eso el HTML del punto 2 funciona **sin que CORS tenga ni voz ni voto**.

**Lo que CORS SÍ controla, para peticiones hechas con `fetch`/`XHR` desde JS de otro origen:**

- **Peticiones "simples"** (método `GET`/`HEAD`/`POST`, sin headers custom, y `Content-Type` dentro de un set permitido: `application/x-www-form-urlencoded`, `multipart/form-data` o `text/plain`): el navegador **manda la petición directamente, sin preflight**. El servidor la **recibe y la ejecuta igual** — CORS solo decide si el atacante puede **leer la respuesta** (lo bloquea si `Access-Control-Allow-Origin` no incluye su origen), pero el efecto secundario (el pago) **ya ocurrió** antes de que ese chequeo de lectura importe. Para un atacante de CSRF, que nunca necesitó leer la respuesta, esto no es ninguna protección.
- **Peticiones "no simples"** (con headers personalizados, o `Content-Type: application/json`, u otros métodos como `PUT`/`DELETE`): el navegador manda primero un **preflight `OPTIONS`** preguntándole al servidor si el origen del script está permitido. Si la API solo declara `https://app.bitsion.example` como origen válido, el servidor **no autoriza** el origen del atacante en la respuesta del preflight, y el navegador **nunca llega a mandar la petición real**. Acá sí hay una protección real — pero solo para este tipo de peticiones.

**El problema concreto de este `PaymentForm`:** el componente usa `Content-Type: application/x-www-form-urlencoded`, que es justamente uno de los content-types **"simples"** que no disparan preflight. Esto significa que ni siquiera hace falta el `<form>` del punto 2: un atacante podría lograr el mismo efecto con un `fetch` desde su propia página, y CORS **tampoco** lo frenaría (la petición simple se manda igual, con o sin preflight). La configuración de CORS con `AllowCredentials` + origen específico que describe el enunciado **sí** sirve de algo (bloquea ataques vía JSON/headers custom desde script), pero **no cubre ni el vector de `<form>` puro ni el de `fetch` con content-type simple** — exactamente los dos vectores de este ejercicio.

---

## 6) Solución propuesta para este stack (API y SPA en subdominios distintos)

A diferencia del Objetivo 2 (donde API y SPA compartían origen), acá `app.bitsion.example` y `api.bitsion.example` son **orígenes distintos** que comparten **sitio** (mismo dominio raíz, `bitsion.example`). Esto tiene una consecuencia importante: por default, una cookie que emite `api.bitsion.example` queda con `Domain` acotado a ese host exacto — **el JS de `app.bitsion.example` no puede leerla**, aunque sean "same-site". Hace falta declarar el `Domain` explícitamente para compartirla entre subdominios.

### Servidor: endpoint que entrega el token

```csharp
[HttpGet("api/antiforgery/token")]
[IgnoreAntiforgeryToken]
public IActionResult GetToken()
{
    var tokens = _antiforgery.GetAndStoreTokens(HttpContext);

    Response.Cookies.Append("XSRF-TOKEN", tokens.RequestToken!, new CookieOptions
    {
        Domain = ".bitsion.example",  // clave: compartido entre app.* y api.*
        HttpOnly = false,              // React necesita leerla
        Secure = true,
        SameSite = SameSiteMode.Strict
    });

    return NoContent();
}
```

### Servidor: cookie de sesión y CORS (`Program.cs`)

```csharp
builder.Services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options =>
    {
        options.Cookie.HttpOnly = true;
        options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
        options.Cookie.SameSite = SameSiteMode.Strict;   // app.* -> api.* es cross-origin pero same-site: Strict igual la deja pasar
        // Domain por defecto (host-only, api.bitsion.example): no hace falta compartirla, solo la API la necesita
    });

builder.Services.AddCors(options =>
{
    options.AddDefaultPolicy(policy =>
        policy.WithOrigins("https://app.bitsion.example")
              .AllowCredentials()
              .AllowAnyMethod()
              .WithHeaders("Content-Type", "X-XSRF-TOKEN"));
});

builder.Services.AddControllers(options =>
{
    options.Filters.Add(new AutoValidateAntiforgeryTokenAttribute());
});
```

> **Nota sobre `SameSite` entre subdominios:** `SameSite` restringe peticiones **cross-site**, no cross-origin. Como `app.bitsion.example` y `api.bitsion.example` comparten dominio raíz, un `fetch` del uno al otro es **same-site** (aunque sea cross-origin) — por eso `SameSite=Strict` en la cookie de sesión **no rompe** el flujo legítimo de la SPA. `credentials: 'include'` sigue haciendo falta porque esa es una restricción aparte, propia de `fetch` para peticiones cross-**origin**, independiente de `SameSite`.

### Cliente: wrapper de `fetch` en React

```js
// src/lib/secureFetch.js
function getCookie(name) {
  const match = document.cookie.match(new RegExp('(?:^|; )' + name + '=([^;]*)'));
  return match ? decodeURIComponent(match[1]) : null;
}

const MUTATING_METHODS = new Set(['POST', 'PUT', 'PATCH', 'DELETE']);

export async function secureFetch(url, options = {}) {
  const method = (options.method || 'GET').toUpperCase();
  const headers = new Headers(options.headers || {});

  if (MUTATING_METHODS.has(method)) {
    const token = getCookie('XSRF-TOKEN');
    if (token) headers.set('X-XSRF-TOKEN', token);
  }

  return fetch(url, { ...options, credentials: 'include', headers });
}
```

```jsx
// PaymentForm.jsx (corregido)
import { secureFetch } from '../lib/secureFetch';

async function pay(e) {
  e.preventDefault();
  await secureFetch('https://api.bitsion.example/api/payments', {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({ to, amount }),
  });
}
```

Y al arrancar la app (una vez, por ejemplo en el componente raíz), hay que pedir el token antes de que exista cualquier acción mutante:

```js
// main.jsx / App.jsx, al montar
useEffect(() => {
  fetch('https://api.bitsion.example/api/antiforgery/token', { credentials: 'include' });
}, []);
```

### Flags de cookie, resumidas

| Cookie | `HttpOnly` | `Secure` | `SameSite` | `Domain` |
|---|---|---|---|---|
| `.Bitsion.Session` (sesión) | `true` | `true` | `Strict` | host-only (`api.bitsion.example`), **no** ensanchar sin necesidad |
| `XSRF-TOKEN` (anti-CSRF) | `false` (JS debe leerla) | `true` | `Strict` | `.bitsion.example` (compartida, porque React corre en otro subdominio) |

---

## 7) Bonus — ¿y si el sitio atacante es un subdominio comprometido (`blog.bitsion.example`)?

**Acá `SameSite` deja de servir, sin importar si es `Strict` o `Lax`.** `SameSite` clasifica las peticiones por **sitio** (el dominio registrable, `bitsion.example`), no por origen exacto. `blog.bitsion.example` comparte el mismo "sitio" que `api.bitsion.example` — desde el punto de vista de `SameSite`, una petición de `blog.*` hacia `api.*` es **same-site**, exactamente el tipo de petición que `SameSite` está diseñado para **permitir**, no para bloquear. Un atacante que logra ejecutar HTML/JS en `blog.bitsion.example` (por ejemplo, explotando un plugin vulnerable del blog) puede alojar **el mismo `<form>` oculto** del punto 2, apuntando a `api.bitsion.example`, y la cookie de sesión viaja **igual**, con `SameSite=Strict` puesto y todo.

**Peor todavía: el fix del punto 6 también queda comprometido.** Si la cookie `XSRF-TOKEN` se configuró con `Domain=.bitsion.example` (necesario para que React en `app.*` pudiera leerla), **esa misma amplitud de dominio hace que un script corriendo en `blog.bitsion.example` también pueda leer esa cookie** con `document.cookie` — porque el navegador no distingue "subdominio de confianza" de "subdominio comprometido", solo mira el `Domain` de la cookie. El atacante, desde el subdominio comprometido, podría leer el token y reenviarlo en el header correcto, rompiendo también la defensa Double Submit Cookie.

**Qué sí ayuda en este escenario:**

- **Minimizar el alcance de `Domain` en las cookies.** No ensanchar `Domain` a `.bitsion.example` salvo que sea estrictamente necesario; si se puede evitar que React necesite leer una cookie cross-subdominio (por ejemplo, sirviendo la SPA bajo el mismo origen que la API vía un reverse proxy/BFF), mejor — elimina el problema de raíz en vez de mitigarlo.
- **Tratar cada subdominio bajo el mismo dominio raíz como parte del mismo perímetro de confianza de cookies.** Un subdominio con seguridad más débil (un blog con un CMS desactualizado) termina siendo, a efectos de cookies compartidas, "parte de la aplicación" — conviene aislar servicios de menor confianza en un **dominio completamente distinto**, no en un subdominio, si no se quiere que un compromiso ahí se propague al resto.
- **El `Synchronizer Token Pattern`** (Objetivo 1, punto 5) sufre menos este problema específico que el `Double Submit Cookie`, porque el valor "secreto" no depende de que el cliente pueda leer una cookie compartida: el servidor valida el token contra lo que tiene asociado a la sesión en su propio almacenamiento — aunque igual, si el atacante tiene JS corriendo en un subdominio same-site con sesión válida, puede simplemente **hacer la petición completa él mismo** (incluido pedir y usar el token legítimo, porque también puede llamar al endpoint que lo entrega) — un subdominio comprometido está, en la práctica, "adentro" del perímetro de confianza de cookies, con pocas defensas de CSRF que lo contengan del todo.
- Por eso la defensa de fondo contra este escenario **no es anti-CSRF**, es **seguridad del subdominio en sí** (parchear el blog, CSP, aislamiento de hosting) — ningún mecanismo anti-CSRF está diseñado para proteger contra un atacante que ya corre código dentro del mismo sitio de confianza (es la misma conclusión del Objetivo 1, punto 7, sobre XSS: ninguna defensa anti-CSRF sobrevive a un atacante que ya tiene ejecución dentro del origen/sitio de confianza).

---

## Lo que deja el ejercicio

- El ataque funciona porque el navegador adjunta cookies automáticamente al dominio destino, sin que importe **qué página** originó la petición — React ni siquiera participa del lado atacante.
- El escapado de JSX es una defensa de **salida** contra XSS; CSRF es un problema de **entrada** desde un origen ajeno que React no controla ni renderiza: son superficies distintas.
- `credentials: 'include'` es necesario para el uso legítimo cross-origin (API y SPA en subdominios distintos), y esa misma necesidad es la puerta que el atacante reutiliza — pero el `<form>` del atacante ni siquiera depende de esa opción.
- Mover la credencial a un header (`Authorization`, JWT en memoria o `localStorage`) elimina el CSRF de este ataque puntual, pero traslada el riesgo a XSS — `localStorage` lo agrava porque persiste entre sesiones.
- CORS con origen específico + `AllowCredentials` bloquea ataques vía `fetch` con contenido "no simple" (JSON, headers custom), pero **no** bloquea `<form>` puro ni `fetch` con `Content-Type` "simple" — justo lo que usaba este `PaymentForm`.
- La solución para API/SPA en subdominios distintos necesita un token anti-CSRF **más** una cookie `XSRF-TOKEN` con `Domain` compartido entre subdominios — pero ese mismo `Domain` ensanchado es la grieta que expone el bonus: un subdominio comprometido comparte "sitio" (y a veces el dominio de la cookie), así que `SameSite` no lo frena y el token puede quedar expuesto también.
