# Módulo III — Objetivo 2: Ejercicio de Defensa — Fuerza bruta y abuso de credenciales

## Consigna

Pensá qué mecanismos implementarías para defenderte de ataques de fuerza bruta, teniendo en cuenta:

1. ¿Limitarías la cantidad de intentos fallidos? ¿Cómo y durante cuánto tiempo?
2. ¿Bloquearías la cuenta, la IP o implementarías otra estrategia?
3. ¿Cómo detectarías intentos distribuidos desde distintas IP?
4. ¿Implementarías CAPTCHA? ¿En qué momento?
5. ¿Cómo evitarías que un atacante pueda bloquear intencionalmente la cuenta de otra persona?
6. ¿Qué información registrarías para detectar y analizar estos ataques?
7. ¿Qué mecanismos adicionales aplicarías para proteger el proceso de recuperación de contraseña?

- **Formato de entrega:** Enlace al archivo `.md` o `.docx`.

---

## Desarrollo

> Como referencia se usa la aplicación de OKR de Bitsion (React + Web API ASP.NET Core con Identity y JWT). En cada punto se indica **qué ya existe** en esa aplicación (verificado leyendo el código) y **qué agregaría**. Los números de intentos y tiempos son una propuesta razonable que habría que ajustar con datos reales de uso.

### Idea general: defensa en capas

La fuerza bruta (probar muchas contraseñas contra una cuenta) y el *credential stuffing* (probar pares correo/contraseña filtrados en otros sitios) se frenan combinando límites por **IP**, por **cuenta** y **globales**, más detección, más contraseñas robustas. Ninguna capa alcanza sola: el límite por cuenta no frena a quien prueba una contraseña común contra miles de cuentas, y el límite por IP no frena a una botnet.

### 1. ¿Limitaría los intentos fallidos? ¿Cómo y por cuánto tiempo?

Sí, con un límite que crece a medida que fallan los intentos, en dos ventanas:

- **Por cuenta:** 5 intentos fallidos en 5 minutos. Al superarlo, un bloqueo temporal que se duplica en cada reincidencia (1 minuto, 2, 4… con un tope de 30 minutos), en lugar de un bloqueo fijo. Un contador que vuelve a cero con un login exitoso.
- **Por IP:** un límite de pedidos por minuto sobre el endpoint de login, por ejemplo 10 por minuto, y un límite de intentos fallidos mayor (por ejemplo 30 por hora) para no castigar a una oficina que comparte una IP.
- **Retardo progresivo** antes de responder tras cada fallo, para encarecer el ataque sin bloquear.

**En la aplicación de OKR ya existe:** un límite de 10 pedidos por minuto por IP en `/api/auth/*` (responde 429), un límite de 5 intentos en 5 minutos por correo y el bloqueo de cuenta de Identity (5 fallos, 5 minutos). Lo que agregaría es que el bloqueo crezca con la reincidencia, y que el límite global sea configurable.

### 2. ¿Bloquearía la cuenta, la IP u otra estrategia?

Ninguna de las dos de forma permanente y sola. Combinaría:

- **Bloqueo temporal de la cuenta, y no definitivo**, con desbloqueo automático por tiempo, para no dejar a la persona afuera.
- **Limitación de la IP** (no un bloqueo duro), porque muchas personas comparten IP (oficinas, redes móviles con NAT).
- **Desafío adicional** (CAPTCHA o segundo factor) cuando el comportamiento es sospechoso, antes de llegar al bloqueo.
- **Autenticación multifactor (MFA)** para roles con más poder, como el Administrador: si la contraseña se adivina, no alcanza.
- **Contraseñas fuertes y comprobación contra listas de claves filtradas** (por ejemplo, las del servicio *Have I Been Pwned* con k-anonimato), y no permitir las más comunes. En la aplicación hoy se exige mínimo 10 caracteres con mayúscula, minúscula y dígito.

### 3. ¿Cómo detectaría intentos distribuidos desde distintas IP?

Los límites por IP no ven un ataque que reparte pocos intentos por cada una de miles de IP. Se detecta mirando **patrones agregados**, no por IP:

- **Tasa global de fallos de login:** si los fallos por minuto en toda la aplicación superan varias veces la media histórica, se activa una alerta y un modo defensivo (CAPTCHA para todos, límites más estrictos).
- **Una misma contraseña probada contra muchas cuentas** (*password spraying*): muchas cuentas distintas con un solo fallo cada una y la misma huella (hash) de contraseña intentada, calculada con una clave del servidor, sin guardar la contraseña.
- **Una misma cuenta atacada desde muchas IP:** cantidad de IP distintas que fallaron contra el mismo correo en una ventana corta.
- **Huellas del cliente:** mismo `User-Agent` o patrón de cabeceras en cientos de IP, o IP de proveedores de hosting y redes conocidas de anonimato.
- **Relación fallos/éxitos:** una tasa anormalmente alta de fallos por cada éxito es la firma típica del *credential stuffing*.

### 4. ¿Implementaría CAPTCHA? ¿En qué momento?

Sí, pero **de forma adaptativa** y no en cada login, para no molestar a quien entra normalmente:

- Después de 3 fallos de la misma cuenta o IP.
- Cuando la tasa global de fallos supera el umbral (modo defensivo, ver el punto 3).
- En los formularios de registro y recuperación de contraseña, que son más fáciles de abusar.

Preferiría un CAPTCHA que no exija resolver acertijos (como los de «desafío invisible», basados en la reputación del navegador), por accesibilidad. El CAPTCHA se **valida siempre en el servidor**, y debe tener alternativa para personas que no pueden resolverlo. No reemplaza a los límites: un atacante puede pagar por servicios que lo resuelven, así que solo suma costo.

### 5. ¿Cómo evitaría que alguien bloquee a propósito la cuenta de otra persona?

Es el riesgo contrario: un límite por cuenta permite que un atacante falle a propósito para dejar afuera a la víctima (una denegación de servicio dirigida). Para reducirlo:

- **Bloqueo corto y que se libera solo**, nunca permanente ni con desbloqueo manual obligatorio.
- **Contabilizar por cuenta *y* por origen:** los fallos que vienen de una IP o dispositivo que la persona nunca usó no deberían bloquearla para sus dispositivos habituales. Se puede aplicar el límite más duro al origen desconocido y dejar entrar al dispositivo de confianza.
- **Recordar dispositivos conocidos** (cookie firmada o clave de dispositivo) a los que no se les aplica el bloqueo.
- **Desafío en lugar de bloqueo total**: pedir CAPTCHA al origen sospechoso en lugar de impedir el acceso a la cuenta.
- **Avisar a la persona** por correo cuando hay intentos fallidos repetidos, con un enlace para revisar la actividad.
- **Mensajes idénticos** para cuenta existente y no existente, de modo que el atacante no pueda ni siquiera saber qué cuentas atacar. La aplicación de OKR ya lo hace y usa un hash señuelo para igualar los tiempos de respuesta.

### 6. ¿Qué información registraría?

Un registro de seguridad de **cada intento de autenticación**, con:

- Fecha y hora (UTC), resultado (éxito, contraseña incorrecta, cuenta bloqueada, límite superado, CAPTCHA fallido).
- Identificador de la cuenta intentada (el correo, o mejor un hash del correo si es un intento sobre una cuenta que no existe).
- IP de origen (y la IP real detrás del proxy, con la configuración correcta de `ForwardedHeaders`), `User-Agent`, país o ASN si se dispone.
- Identificador de correlación de la petición, para seguir el caso entre sistemas.
- Cambios de estado: bloqueos y desbloqueos, cambios de contraseña, activación de MFA, restablecimientos.

**Qué no registraría:** la contraseña que se intentó (ni siquiera la incorrecta, porque puede ser la contraseña real con un error de tipeo), tokens ni datos personales innecesarios (principio de minimización de la Ley 25.326, art. 4). Los registros se protegen con control de acceso, se conservan un tiempo definido y alimentan las alertas del punto 3 y un tablero de seguimiento.

### 7. ¿Qué agregaría para proteger la recuperación de contraseña?

La recuperación es un camino alternativo de ingreso, y si es más débil que el login, el atacante lo usa. Medidas:

- **Respuesta idéntica** exista o no la cuenta («si el correo está registrado, te enviamos un enlace»), con el mismo tiempo de respuesta.
- **Token de un solo uso, aleatorio y largo** (al menos 128 bits de un generador criptográfico), con vencimiento corto (15 a 30 minutos), guardado en la base solo como hash e invalidado al usarse o al pedir otro.
- **Límite de pedidos** por cuenta, por IP y global, y CAPTCHA, para que no se use para inundar de correos a una persona (acoso) ni para enumerar cuentas.
- **Sin preguntas secretas** (son fáciles de adivinar); el único factor es el control del correo, o mejor, un segundo factor.
- **Al cambiar la contraseña:** invalidar todas las sesiones activas (con el *security stamp*, como ya hace la aplicación con otros eventos), cerrar los otros tokens de recuperación y **avisar por correo** a la persona.
- **No enviar la contraseña** por ningún medio, ni mostrarla.
- **Enlace solo por HTTPS**, sin datos sensibles en la URL, con cabecera `Referrer-Policy: no-referrer` en la página para que el token no se filtre a terceros.
- **Revalidar** la contraseña nueva con las mismas reglas de fortaleza y contra listas de claves filtradas.
- **Registrar y alertar** los restablecimientos, igual que los intentos de login.

**Nota sobre la aplicación de OKR:** hoy no existe cambio ni restablecimiento de contraseña en el código, por lo que estas medidas serían requisitos a cumplir *antes* de agregar esa funcionalidad.

### Resumen

| Capa | Mecanismo | Estado en la app de OKR |
|---|---|---|
| Límite de pedidos por IP | 10 por minuto en `/api/auth/*` | Existe |
| Límite por cuenta | 5 intentos en 5 minutos, con bloqueo temporal | Existe (bloqueo fijo; propongo que crezca) |
| Mensajes uniformes y hash señuelo | Misma respuesta para cuenta inexistente, archivada o clave errónea | Existe |
| Revocación de sesiones | `security stamp` verificado en cada pedido | Existe |
| CAPTCHA adaptativo | Tras 3 fallos o ante alerta global | Propuesto |
| Detección distribuida | Tasa global, *password spraying*, IP por cuenta | Propuesto |
| MFA para roles con poder | Segundo factor para el Administrador | Propuesto |
| Claves filtradas | Verificación contra listas de contraseñas comprometidas | Propuesto |
| Registro de seguridad y alertas | Un evento por intento, sin guardar contraseñas | Propuesto |
| Recuperación de contraseña segura | Token de un solo uso, respuesta idéntica, aviso por correo | A cumplir antes de implementarla |
