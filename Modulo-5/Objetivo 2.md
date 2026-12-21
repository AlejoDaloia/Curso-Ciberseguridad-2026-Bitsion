# Challenge — El blog de Pepe (Stored XSS → acción forzada en la sesión del admin)

## Consigna

Pepe es un político con un blog "secreto" donde ciertas personas dejan comentarios. **Si Pepe responde algo en ese blog, cumple su promesa.** El objetivo es lograr que Pepe responda **"Voy a derogar la ley 1542-A"**.

- Me dan acceso al blog como usuario legítimo: **`teny` / `Teny1805`**.
- Hay una funcionalidad de **ingeniería social** en la página del enunciado: ingresando el dominio del desafío (protocolo + dominio, sin path) en un campo, se "engaña a Pepe" y **se lo obliga a entrar al blog** (1 vez por minuto). Es el gatillo que hace que el bot/víctima (Pepe) visite la página.

La clave: yo entro como `teny`, pero el que tiene que **responder** es **Pepe**. Necesito ejecutar código en el navegador de Pepe.

---

## Lo que me dieron

- Sitio: `https://chl-<uuid>-blog-pepe.softwareseguro.com.ar/` (`challenge-id=7`).
- Stack: **PHP 8.3**, sesión por cookie **`PHPSESSID`** (HttpOnly). Sin API REST: son páginas `.php` clásicas.

Mapeando el flujo (sin leer el HTML, sondeando endpoints y observando status/redirecciones):

| Página | Rol |
|--------|-----|
| `index.php` | Login. `comentarios.php` redirige acá (302) si no estás autenticado. |
| `comentarios.php` | Blog: formulario para dejar comentarios + listado de comentarios. Requiere sesión. |

**Login** — `POST /index.php` (form-urlencoded):

```
txtNombre=teny&txtClave=Teny1805&btnIngresar=Ingresar
```

Responde **302 → `comentarios.php`** (login OK). Confirmé la sesión viendo que, ya autenticado, `comentarios.php` pasa de 302 a **200**.

**Comentar** — `POST /comentarios.php` (form-urlencoded):

```
txtComentario=<texto>&btnEnviar=Enviar
```

Responde **302** y el comentario queda **almacenado** y se muestra en el listado (`Usuario: <quien> / <texto>`). Cada comentario queda asociado al **usuario de la sesión** que lo postea.

---

## ¿Qué es un Stored XSS y por qué sirve acá?

**Stored (Almacenado) XSS:** el atacante guarda un payload en la aplicación (un comentario, en este caso); el servidor lo **persiste** y luego lo **devuelve sin sanitizar** a todos los que vean esa vista. El navegador de cada víctima lo interpreta como HTML/JS y lo ejecuta en el contexto del sitio.

Acá encaja perfecto porque:

- Pepe es un **usuario privilegiado** (admin) que **lee los comentarios** cuando entra al blog.
- Si mi comentario contiene JavaScript, ese JS corre **en la sesión de Pepe**, con su cookie y sus permisos.
- El propio enunciado me da el **gatillo** para que Pepe entre (la "ingeniería social"): es el equivalente al bot admin que visita la página en los labs de XSS.

Entonces no necesito la contraseña de Pepe ni su cookie: **le hago hacer la acción a él**. Es el patrón "Stored XSS → acción en nombre de la víctima": el script inyectado usa la sesión de Pepe para **postear un comentario como Pepe**.

### Verificación del contexto de salida

Antes de armar el payload confirmé que los comentarios se renderizan **sin escapar** (si el servidor hiciera `htmlspecialchars`, mi `<img>` quedaría como texto y no ejecutaría). Comparé cuánto crece la página al postear `uuu` vs `<u>`:

```
delta("uuu") = 210 bytes
delta("<u>") = 209 bytes   # igual -> NO escapa (<u> no se convirtió en &lt;u&gt;)
```

Iguales ⇒ el HTML se guarda **crudo (RAW)** ⇒ el Stored XSS ejecuta.

---

## Resolución

### 1. Login como teny y mapeo del endpoint de comentarios

Me logueé con `curl` (cookie jar) y confirmé acceso a `comentarios.php`. Descubrí los nombres de campo del comentario (`txtComentario` + botón `btnEnviar`) probando combinaciones y detectando cuál devolvía **302** y hacía **crecer** el listado.

### 2. Diseño del payload

El payload tiene que, al renderizarse en el navegador de Pepe, **postear un comentario como Pepe** con el texto pedido. Uso un `<img>` roto con `onerror` que dispara un `fetch` POST al mismo `comentarios.php` (same-origin, la cookie de Pepe viaja sola):

```html
<img src=x onerror="fetch('comentarios.php',{
  method:'POST',
  headers:{'Content-Type':'application/x-www-form-urlencoded'},
  credentials:'include',
  body:'txtComentario='+encodeURIComponent('Voy a derogar la ley 1542-A')+'&btnEnviar=Enviar'
})">
```

Detalles del diseño:

- **`<img onerror>`** en vez de `<script>`: un `<script>` insertado vía innerHTML no se re-ejecuta, mientras que el `onerror` de una imagen que falla sí. (De paso, es el tipo de payload que evade una blacklist de `<script>`.)
- **`credentials:'include'`**: fuerza que la petición lleve la cookie de sesión de Pepe → el comentario se graba **como Pepe**.
- **`encodeURIComponent`**: evita que el espacio y los caracteres del texto rompan el body form-urlencoded.
- No hace falta robar la cookie (es `HttpOnly`): no la leo, la **uso**. El servidor adjunta `PHPSESSID` automáticamente.

### 3. Guardar el comentario malicioso

```
POST /comentarios.php
txtComentario=<img src=x onerror="fetch('comentarios.php',{method:'POST',...})">&btnEnviar=Enviar
-> 302 (almacenado)
```

### 4. Disparar a Pepe (ingeniería social)

En la página del enunciado, en el campo de "engañar a Pepe", ingresé el dominio del blog (protocolo + dominio, sin path) y disparé. Eso hace que **Pepe entre al blog autenticado** y cargue `comentarios.php`. Al renderizarse mi comentario, el `onerror` ejecuta el `fetch` **en la sesión de Pepe**, y Pepe publica el comentario con el texto objetivo.

### Resultado

En el listado aparece el comentario publicado por Pepe:

```
Usuario: pepe
Voy a derogar la ley 1542-A
```

Y el blog muestra el banner de victoria:

> **GANASTE: `c4c309a13c8fc4c5f48e72e4154dc812`**

- Logré que **Pepe mismo** respondiera la frase pedida, sin conocer su clave ni su cookie, abusando de su sesión vía Stored XSS.
- Desafío superado ✅

---

## Lo que deja el ejercicio

La cadena fue: **comentario almacenado sin sanitizar** (Stored XSS, CWE-79 / OWASP A03:2021) → el script corre en la sesión del **admin (Pepe)** cuando lee los comentarios → el payload **usa la sesión de Pepe** para ejecutar una acción con estado (postear como Pepe). Es el caso de libro de "XSS para acción privilegiada en nombre de la víctima".

Puntos a remarcar de defensa:

- **Codificación de salida contextual:** escapar todo comentario al renderizarlo (`htmlspecialchars($texto, ENT_QUOTES)` en PHP). Es la corrección principal: con la salida escapada, `<img onerror>` queda como texto inerte.
- **`HttpOnly` no alcanza:** la cookie de Pepe es `HttpOnly`, así que no pude *leerla*… pero no hizo falta. El XSS igual la **usa** haciendo peticiones autenticadas. `HttpOnly` mitiga el robo del token, no el XSS.
- **CSP (Content-Security-Policy):** sin `unsafe-inline` y con `nonce`, el `onerror` inline no habría ejecutado. Defensa en profundidad que reduce el impacto aunque se cuele una inyección.
- **Tokens anti-CSRF en acciones con estado:** postear un comentario debería requerir un token por sesión. Con eso, el `fetch` del XSS no podría forjar el POST a ciegas (tendría que leer el token del DOM, subiendo la barra). No reemplaza al encoding, pero suma.
- **Sanitización con lista blanca** si se quiere permitir algo de formato (p. ej. DOMPurify / HTMLPurifier), nunca una blacklist de `<script>`.
- El **rate-limit del gatillo** ("1 vez por minuto") no es una defensa contra el XSS: solo frena la frecuencia con la que la víctima visita; el payload persistente sigue ahí esperando.

La lección del módulo: **un comentario es un dato, no código.** Si la salida no se codifica según su contexto, cualquier texto de un usuario se convierte en script que corre con la identidad de quien lo lee — y si quien lo lee es un admin, el atacante hereda sus privilegios.
