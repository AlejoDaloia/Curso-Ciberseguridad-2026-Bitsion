# Módulo VI — Objetivo 1: ¿Qué es CSRF? (Anatomía, SameSite y token anti-CSRF)

## Consigna

Investigá qué es una vulnerabilidad CSRF (Cross-Site Request Forgery) y respondé en un documento:

1. Definí CSRF con tus palabras. ¿Quién es la víctima, qué "confianza" se abusa (la del servidor en el navegador) y por qué el atacante no necesita robar la cookie de sesión?
2. Relacioná CSRF con CWE-352 y con la categoría de OWASP Top 10 que hoy la cubre (A01:2021, Broken Access Control). ¿Por qué se la considera una falla de autenticidad de la petición y no de autenticación?
3. Enumerá las TRES condiciones que deben darse para que un ataque CSRF sea posible (acción relevante, sesión basada en cookies enviadas automáticamente, parámetros que el atacante puede predecir). Si falta una, ¿qué pasa?
4. Explicá qué hace SameSite=Strict, Lax y None, y para cada valor indicá si una etiqueta `<form method="POST">` de otro sitio enviaría la cookie. ¿Por qué SameSite=Lax no alcanza si un endpoint modifica datos con GET?
5. Explicá el patrón de token anti-CSRF (Synchronizer Token y Double Submit Cookie): quién genera el token, dónde se guarda, cómo lo manda el cliente y por qué un sitio atacante no puede leerlo (Same-Origin Policy).
6. ¿Una API que usa JWT en el header Authorization está expuesta a CSRF? ¿Y si el mismo JWT se guarda en una cookie? Justificá.
7. ¿Un XSS permite saltear un token anti-CSRF? Justificá.

---

## 1. Qué es CSRF, quién es la víctima y qué confianza se abusa

**CSRF (Cross-Site Request Forgery)** es una vulnerabilidad en la que un sitio atacante logra que el **navegador de la víctima** envíe, sin que ella se entere, una petición hacia **otro sitio donde la víctima ya tiene sesión abierta** (por ejemplo su banco o la intranet de Bitsion), y ese sitio **ejecuta la acción como si la hubiera pedido ella**. En criollo: yo no hackeo el servidor ni robo nada; hago que el navegador de otra persona, que está logueada en el sitio que quiero atacar, dispare por mí una petición (transferir plata, cambiar un email, borrar un recurso) mientras esa persona visita mi página.

**La víctima es el usuario autenticado** cuyo navegador termina enviando la petición maliciosa; el **daño** lo sufre la aplicación/cuenta destino (su banco, su cuenta de OKR, etc.), pero quien es engañado es el navegador de la víctima.

**La confianza que se abusa no es la del usuario en el atacante, sino la del *servidor* en el *navegador*.** Cuando un backend recibe una petición con una cookie de sesión válida, asume: "esta cookie llegó junto con una petición → la petición la originó el dueño de la sesión, con intención". Esa suposición es incorrecta en CSRF: el navegador adjunta la cookie **automáticamente** a cualquier petición dirigida a ese dominio, **sin importar qué página la originó**. El servidor confía en que "si viene la cookie, es legítima"; el atacante explota exactamente esa automatización.

**¿Por qué el atacante no necesita robar la cookie de sesión?** Porque CSRF no necesita **leer** nada de la víctima: solo necesita que el navegador de la víctima **ejecute** una petición. El atacante nunca ve la cookie ni la respuesta (eso lo bloquea la Same-Origin Policy, que impide a `evil.com` leer el contenido de una respuesta de `banco.com`); solo necesita que esa petición **se dispare**, y el navegador se encarga de adjuntar la cookie de sesión porque va dirigida al dominio correcto. Es la diferencia de fondo con el robo de sesión (XSS, sniffing, etc.): ahí el atacante se *apropia* de la identidad; en CSRF el atacante **usa** la identidad de la víctima sin tocarla, como un "control remoto" de un solo sentido.

---

## 2. CWE-352 y OWASP A01:2021 — por qué es autenticidad de la petición, no autenticación

- **CWE-352 – Cross-Site Request Forgery (CSRF):** describe exactamente esto — una aplicación **no verifica, o verifica insuficientemente, que una petición que cambia estado fue intencionalmente enviada por el usuario** que la aplicación cree que la envió.
- **OWASP Top 10 2021 – A01:2021 Broken Access Control:** en ediciones anteriores (2013/2017) CSRF tenía su propia categoría (A8/A5); desde 2021 se fusionó dentro de *Broken Access Control*, porque en el fondo el problema es el mismo: **la aplicación ejecuta una acción sin controlar correctamente quién/qué la autorizó realmente**.

**¿Por qué es una falla de *autenticidad de la petición* y no de *autenticación*?** Porque en un CSRF **la autenticación es perfecta**: la sesión es válida, la cookie es la correcta, el usuario *está* genuinamente logueado. El problema no es "¿quién es el usuario?" (eso ya se resolvió bien), sino "¿esta petición concreta refleja realmente la *intención* de ese usuario, o la generó otra página en su nombre?". La aplicación identifica correctamente **al sujeto** (autenticación) pero no verifica el **origen/intención del acto** (autenticidad de la petición). Por eso agregar más factores de autenticación (2FA, contraseñas más fuertes) no mitiga nada: la sesión ya está autenticada cuando el navegador dispara la petición falsificada. Lo que falta es una prueba de que *esa petición puntual* nació de una interacción real del usuario con el sitio legítimo, y eso es justamente lo que aportan el token anti-CSRF y `SameSite` (puntos 4 y 5).

---

## 3. Las tres condiciones necesarias para que CSRF sea posible

Para que un CSRF funcione tienen que darse **las tres** a la vez:

1. **Una acción relevante del lado del servidor.** Tiene que existir un endpoint que **cambie estado** (transferir dinero, cambiar un email/contraseña, borrar un recurso, aprobar algo) y que valga la pena forzar. Si el endpoint solo *lee* datos (un `GET` idempotente que no modifica nada), no hay nada que ganar forzándolo — igual puede haber fuga de info en escenarios particulares, pero no es el CSRF "clásico" de cambio de estado.
2. **Autenticación basada en algo que el navegador adjunta solo**, típicamente **cookies de sesión** (también aplica a HTTP Basic Auth, o certificados de cliente). El navegador tiene que enviar automáticamente la credencial sin que la página atacante tenga que conocerla ni manipularla.
3. **Parámetros de la petición totalmente predecibles/fijos por el atacante** (no hay ningún valor secreto, aleatorio o ligado a la sesión que el atacante no pueda adivinar o reproducir). Si la petición necesita un valor que el atacante no conoce y no puede predecir —como un token anti-CSRF— no puede construir la petición forjada completa.

**Si falta una, el ataque no es posible:**
- Sin **(1)**, no hay nada valioso para forzar (sería un CSRF "inofensivo").
- Sin **(2)**, no hay sesión que viaje sola: si la app usa, por ejemplo, un token en `localStorage` que el JS debe leer y poner a mano en el header, la página atacante no tiene forma de leerlo (Same-Origin Policy) ni el navegador lo manda solo → no hay petición autenticada posible desde `evil.com`.
- Sin **(3)**, aunque la cookie viaje sola, el servidor exige un dato que el atacante no puede adivinar (el token anti-CSRF del punto 5) → la petición forjada llega incompleta/inválida y el servidor la rechaza.

---

## 4. SameSite=Strict / Lax / None, y por qué Lax no alcanza con GET que modifica datos

El atributo `SameSite` de una cookie le dice al navegador **en qué peticiones cross-site puede ir incluida esa cookie**:

| Valor | ¿Qué permite? | `<form method="POST">` de otro sitio hacia este dominio, ¿envía la cookie? |
|---|---|---|
| **Strict** | La cookie **nunca** viaja en una petición que se origina desde otro sitio, ni siquiera navegación top-level normal (ej. clickear un link desde Google a mi banco no manda la cookie en esa primera carga). Solo viaja si la petición nace **dentro** del propio sitio. | **No.** Un POST cross-site, venga de donde venga (form, fetch, imagen), nunca lleva la cookie. |
| **Lax** (default en navegadores modernos) | La cookie viaja en navegación cross-site de **tipo GET de nivel superior** (clickear un link, escribir la URL, un `<a href>`), pero **no** en requests "no seguros" como POST, ni en subrecursos (`<img>`, `<iframe>`, `fetch`/XHR) iniciados desde otro sitio. | **No.** Un `<form method="POST">` cross-site es justamente el caso que Lax bloquea: no es navegación GET top-level, así que la cookie no se adjunta. |
| **None** | La cookie viaja en **cualquier** petición cross-site (requiere además el flag `Secure`, es decir, solo por HTTPS). Es el comportamiento "clásico" sin protección. | **Sí.** El form cruzado POST sale con la cookie incluida, exactamente el escenario CSRF tradicional. |

**¿Por qué `SameSite=Lax` no alcanza si un endpoint modifica datos usando GET?** Porque la excepción que hace útil a `Lax` (dejar pasar la cookie en **navegación GET de nivel superior**, para no romper el flujo normal de "cliqueás un link y seguís logueado") es exactamente el agujero que un endpoint mal diseñado puede explotar. Si existe, por ejemplo, `GET /api/cuenta/borrar?id=123` que efectivamente borra algo, un atacante solo necesita que la víctima **abra un link o cargue una imagen** (`<img src="https://victima.com/api/cuenta/borrar?id=123">`) — eso **es** navegación/subrecurso que `Lax` deja pasar con cookie incluida, porque desde el punto de vista del navegador es "solo una petición GET", no distingue si el servidor la usa para leer o para mutar datos. La raíz del problema real acá es violar la **semántica HTTP** (GET debería ser *safe*/idempotente, nunca cambiar estado) — `Lax` confía en esa convención, y si el servidor no la respeta, la protección se cae.

---

## 5. Token anti-CSRF: Synchronizer Token y Double Submit Cookie

La idea general de **cualquier** token anti-CSRF es materializar la condición 3 del punto 3: agregar a la petición un **valor secreto e impredecible** que solo pudo haber llegado ahí si el formulario/petición se construyó desde una página del **propio sitio legítimo**, porque un sitio atacante no tiene forma de leerlo ni de adivinarlo.

### Synchronizer Token Pattern (el más robusto, requiere estado en servidor)

1. **Quién lo genera:** el **servidor**, al renderizar la página/formulario (o al iniciar la sesión), con un generador criptográficamente aleatorio.
2. **Dónde se guarda:** el servidor lo asocia a la **sesión del usuario** (en memoria de sesión / base, server-side), y además lo **embebe en el HTML** que devuelve, típicamente en un campo oculto del formulario: `<input type="hidden" name="csrf_token" value="a93f...">`.
3. **Cómo lo manda el cliente:** el formulario legítimo incluye automáticamente ese campo oculto como parte del `POST`. El cliente no hace nada especial: el token ya viene insertado en el HTML servido por el mismo sitio.
4. **Validación:** el servidor compara el token recibido en el body contra el que tiene guardado para esa sesión. Si no coincide o falta, rechaza la petición (403).

### Double Submit Cookie (sin estado en servidor, útil para SPA/APIs)

1. **Quién lo genera:** el servidor (o el propio cliente, en variantes "stateless") genera un valor aleatorio.
2. **Dónde se guarda:** se manda al cliente **en una cookie** (ej. `csrf_token=xyz123`, **sin** `HttpOnly`, porque el JS necesita poder leerla).
3. **Cómo lo manda el cliente:** el JavaScript del propio sitio **lee esa cookie** y la reenvía en un **header personalizado** (ej. `X-CSRF-Token: xyz123`) o en el body de la petición.
4. **Validación:** el servidor verifica que el valor que llega en la cookie **coincida** con el que llega en el header/body. Si un atacante consigue que el navegador mande la cookie (eso sí es automático), **no puede** hacer que su página cross-site agregue el header con el mismo valor, porque no puede leer la cookie.

**¿Por qué un sitio atacante no puede leerlo?** Por la **Same-Origin Policy (SOP)**: JavaScript corriendo en `evil.com` **no tiene permiso para leer** cookies, respuestas ni contenido del DOM de `victima.com` — el navegador aísla el acceso por origen. El atacante puede *hacer que se dispare* una petición hacia `victima.com` (eso la SOP no lo impide, por diseño del HTML: `<form>`, `<img>`, etc. siempre pudieron apuntar a cualquier dominio), pero **no puede leer** el valor del token embebido en el HTML de `victima.com`, ni leer su cookie (en Double Submit), ni leer la respuesta para, por ejemplo, hacer un primer request que le devuelva el token y usarlo en un segundo request. Por eso el patrón funciona: la petición forjada siempre le va a **faltar** el valor correcto del token, y el servidor la rechaza.

---

## 6. ¿Una API con JWT en `Authorization` está expuesta a CSRF? ¿Y si el JWT va en cookie?

**JWT en el header `Authorization: Bearer <token>`, manejado manualmente por JS (ej. leído de `localStorage` o de memoria) → NO está expuesta a CSRF.** Repasando la condición 2 del punto 3: CSRF depende de que el **navegador adjunte la credencial automáticamente** a cualquier petición cross-site. Un header `Authorization` **nunca** lo agrega el navegador por sí solo — tiene que ponerlo explícitamente el código JavaScript de la aplicación legítima en cada `fetch`/`XHR`. Un sitio atacante no puede forzar al navegador de la víctima a mandar ese header con el valor correcto, porque no tiene forma de leer el JWT (está en `localStorage`/memoria del origen legítimo, inaccesible por SOP) ni el navegador lo agrega solo. Sin la condición 2, no hay CSRF posible contra ese endpoint (aunque, ojo, guardar el JWT en `localStorage` trae su propio riesgo: queda expuesto a **XSS**, que es un problema distinto — ver punto 7).

**Si el mismo JWT se guarda en una cookie → SÍ vuelve a estar expuesta a CSRF**, con el mismo mecanismo clásico: el navegador adjunta esa cookie **automáticamente** en cualquier petición hacia ese dominio, la origine quien la origine. Guardar el JWT en cookie no cambia la naturaleza del problema CSRF respecto a usar `sessionid` de Django o `PHPSESSID`: sigue siendo "una credencial que viaja sola". La única diferencia es el *formato* de la credencial (JWT vs. session id opaco), no el *mecanismo de transporte*. Por eso, si una API decide poner el JWT en cookie (por ejemplo para tener `HttpOnly` y mitigar XSS), **tiene que sumar** las mismas defensas anti-CSRF que cualquier sesión por cookie: `SameSite=Strict/Lax` + token anti-CSRF en operaciones que cambian estado.

**Conclusión:** CSRF no depende de *qué* es la credencial (JWT, session id, lo que sea), sino de **cómo viaja**: si viaja en un header que el atacante no puede forzar, no hay CSRF; si viaja en una cookie que el navegador adjunta solo, sí lo hay.

---

## 7. ¿Un XSS permite saltear un token anti-CSRF?

**Sí, sin ningún problema — y es importante remarcar que no es que "rompa" el token: directamente hace que el token deje de tener sentido como defensa.** El token anti-CSRF protege contra un atacante que está **fuera** del origen (en `evil.com`), bloqueado por la Same-Origin Policy para leer cookies/DOM/respuestas de `victima.com`. Un XSS exitoso en `victima.com` elimina esa barrera por completo: el script inyectado **corre dentro del mismo origen** que la víctima, con **todos sus privilegios**:

- Puede leer el token del DOM (el `<input type="hidden" name="csrf_token">` del Synchronizer Token) directamente con `document.querySelector(...)`.
- Puede leer la cookie del token en el patrón Double Submit, **si** esa cookie no tiene `HttpOnly` (y justamente no puede tenerlo, porque el propio JS legítimo necesita leerla para reenviarla en el header).
- Ni siquiera necesita "robar" el token: puede simplemente **hacer el `fetch`/`XHR` él mismo**, desde el contexto legítimo de la página, incluyendo automáticamente la cookie de sesión *y* pudiendo leer y adjuntar el token correcto, porque corre como si fuera código propio del sitio.

En otras palabras: el token anti-CSRF asume un modelo de amenaza de **"atacante externo sin acceso al origen"**. XSS invalida esa premisa de raíz, porque pone código del atacante **dentro** del origen de confianza. Por eso XSS se considera, en la práctica, **más grave** que CSRF: un XSS bien explotado no solo logra lo mismo que un CSRF (forzar acciones), sino que además puede leer respuestas, exfiltrar datos y robar credenciales — todo lo que CSRF por sí solo no puede hacer. Es la razón por la que, en la jerarquía de mitigaciones, **prevenir XSS es prioritario**: ninguna defensa anti-CSRF (ni `SameSite`, ni token, ni validar `Origin`/`Referer`) protege nada si el atacante ya puede ejecutar JavaScript dentro del propio sitio.
