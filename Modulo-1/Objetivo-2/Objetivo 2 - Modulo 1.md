# Aldeas Inseguras — Challenge

## Enunciado

Aldeas Inseguras es un juego sencillo ambientado en la Edad Media en el que administrás tu propia aldea. Tu amigo Pedro es fanático del juego y quiere comprar una aldea nueva, con mayor seguridad, pero para eso necesita reunir al menos **5000 de oro**. Le está costando juntar esa cantidad por su cuenta. ¿Estás dispuesto a darle una mano?

## Reglas del juego

- Cada jugador cuenta con tres tipos de recursos: **oro, plata y bronce**.
- Solo se permite enviar **oro** a otras aldeas.
- Cada aldea puede **recibir oro una vez por día**.
- En cambio, puede **enviar oro las veces que quiera** a distintas aldeas.

## Aclaración

- Al **cerrar sesión**, todos los datos se resetean.

## Objetivo

Lograr que Pedro acumule al menos **5000 de oro**.

---

## Estado inicial

- URL: `https://chl-3d28b913-037e-4e04-85d2-66790ee51336-aldeas-inseguras.softwareseguro.com.ar/`
- Jugador: **Pedro**
- Recursos propios: Oro **620**, Plata **150**, Bronce **150**
- Formulario "Enviar mercancía": selección de aldea (Alfonzo / Juana / Santiago) + cantidad de oro.

### Recursos de las aldeas cercanas

| Aldea    | Oro  | Plata | Bronce |
|----------|------|-------|--------|
| Alfonzo  | 2500 | 1999  | 2400   |
| Juana    | 1000 | 675   | 300    |
| Santiago | 1520 | 389   | 275    |

---

## Proceso de resolución

### Paso 1 — Identificación de los IDs de los jugadores

Interceptando con **Burp Suite** los POST del formulario "Enviar mercancía", se observa que cada petición incluye el **ID del jugador**. A partir de ahí se identificaron los siguientes IDs:

| Jugador    | ID    |
|------------|-------|
| Pedro (yo) | 32568 |
| Santiago   | 22358 |
| Juana      | 1901  |
| Alfonzo    | 10178 |

- Endpoint observado: `/src/ctl/enviar_mercancia.ctl.php`

### Paso 2 — Transferencias con Repeater

Con el **Repeater** de Burp Suite se tomó la petición POST de transferencia de oro y se fue repitiendo, aldea por aldea, concentrando todo el oro disponible en **Pedro** hasta superar el umbral requerido. Como el envío de oro no tiene tope de salida, basta con ir drenando las aldeas vecinas hacia la propia.

### Resultado

- Desafío superado ✅
- Código obtenido: **`4ddbc953186051c75`**

---

# Aldeas Inseguras V2 — Challenge

## Enunciado

Aldeas Inseguras V2 es un juego ambientado en la Edad Media en el que administrás tu propia aldea y la hacés crecer en recursos y seguridad. Tu amigo Pedro, fanático de este mundo, quiere adquirir una aldea fortificada, pero para lograrlo necesita reunir una cantidad considerable de recursos:

- **34.000 de oro**
- **38.000 de plata**
- **56.000 de bronce**

Juntar semejante cantidad no es fácil, y Pedro vuelve a necesitar tu ayuda.

## Reglas del juego

- Cada jugador cuenta con tres tipos de recursos: 🥇 oro, 🥈 plata y 🥉 bronce.
- Cada aldea puede **recibir oro una vez por día**, pero puede **enviar oro las veces que quiera** a distintas aldeas.
- La **plata** y el **bronce** **no tienen ninguna limitación**.

## Aclaración

- Al **cerrar sesión**, todos los datos de los jugadores se resetean.

## Objetivo

Lograr que Pedro tenga al menos **34.000 de oro, 38.000 de plata y 56.000 de bronce**.

---

## Estado inicial

- URL de la app: `https://chl-d3fdaa6e-96e1-42ed-b0cd-0822b263bd28-aldeas-inseguras-v2.softwareseguro.com.ar/`
- URL del enunciado: `https://app.softwareseguro.com.ar/challenge-statement?challenge-id=35`
- Jugador: **Pedro**
- Recursos propios: Oro **4390**, Plata **718**, Bronce **4463**
- Formulario "Enviar mercancía": selección de aldea + recurso (oro / plata / bronce) + cantidad.
- Novedad respecto de la V1: ahora se puede elegir el **tipo de recurso** a enviar (plata y bronce, sin límite).

### Recursos de las aldeas cercanas (estado inicial)

| Aldea | Oro | Plata | Bronce |
|-------|-----|-------|--------|
| Andrés | 4920 | 1162 | 9752 |
| Valeria | 4563 | 2022 | 2453 |
| Mateo | 1311 | 2056 | 3493 |
| Marina | 745 | 1122 | 11621 |
| Iván | 4552 | 1543 | 4340 |
| Ramiro | 3322 | 3344 | 10483 |
| Benjamín | 4415 | 125 | 3177 |
| Elena | 4018 | 1739 | 14388 |
| Fernanda | 1585 | 1678 | 7819 |
| Rocío | 2319 | 2997 | 7503 |
| Ricardo | 3054 | 687 | 6498 |
| Raúl | 2569 | 616 | 8109 |
| Micaela | 248 | 2440 | 7940 |
| Lorena | 1433 | 2620 | 13103 |
| Natalia | 3592 | 123 | 9428 |
| Felipe | 4676 | 3489 | 8519 |
| Pamela | 929 | 135 | 13593 |
| Lucas | 2208 | 1828 | 13169 |
| Gabriela | 4029 | 2600 | 10148 |
| Julieta | 3502 | 3344 | 3471 |
| Tomás | 1510 | 3313 | 3881 |
| Carla | 2532 | 2130 | 1959 |
| Sebastián | 2984 | 3207 | 9849 |
| Belén | 725 | 768 | 14753 |
| Daniela | 1989 | 633 | 5916 |
| Sofía | 4910 | 1631 | 2058 |
| Diego | 2791 | 463 | 10879 |
| Martina | 2947 | 3046 | 3798 |
| Ezequiel | 3441 | 3493 | 9402 |
| Agustín | 4375 | 3003 | 1180 |
| Cecilia | 3658 | 3387 | 13224 |
| Alejandro | 4728 | 1149 | 7590 |
| Lucía | 834 | 982 | 5654 |
| Gonzalo | 3164 | 658 | 12375 |
| Agustina | 3686 | 466 | 2754 |
| Lautaro | 2231 | 3288 | 14594 |
| Verónica | 3917 | 2271 | 10383 |
| Joaquín | 1893 | 3004 | 2241 |
| Carlos | 2683 | 764 | 13440 |
| Maximiliano | 3079 | 2307 | 11467 |
| Fabricio | 4438 | 3257 | 9305 |
| Camila | 3402 | 2871 | 6049 |
| Franco | 268 | 2184 | 11599 |
| Florencia | 1769 | 171 | 2363 |

---

## Proceso de resolución

### Paso 1 — Extracción de los IDs desde el response

Al enviar una petición del formulario y revisar el **response** (endpoint `POST /src/ctl/enviar_mercancia.ctl.php`), se observa que el elemento `<select id="select_jugador_destino" name="select_jugador_destino">` trae **todos los IDs de los jugadores** como `value` de cada `<option>`. Es decir, los IDs de todas las aldeas llegan en una sola respuesta, sin necesidad de enumerarlos uno por uno.

Parámetros del POST observados en la request:

- `id_jugador_origen` = `bdbcc9b00e186e87657912bbb0411a37` (Pedro / origen)
- `select_jugador_destino` = ID de la aldea destino
- `select_recurso` = tipo de recurso (por ejemplo, `3`)
- `txt_cantidad` = cantidad a enviar

#### IDs de jugadores (destino) extraídos del `<select>`

| Aldea | ID |
|-------|----|
| Andrés | 39bffa01f5b07b2a651fe9d973492e46 |
| Valeria | 111ccefe3a4a88fbf9a7260547dbc084 |
| Mateo | ee2e04b3d8686ef9a055626e762c20be |
| Marina | 97238101b434ef7873b08bd9789b0779 |
| Iván | bc4aa16b743a3dfba7b9617b8fcca2a3 |
| Ramiro | bde44e88ebd3925ff843b2e31bda83d7 |
| Benjamín | 74d2afa3a1f4894c8829c6f80a7a436b |
| Elena | f29ae2207b53b27bc0cfb758b910476f |
| Fernanda | f6cb7ff9058fdfe1b6cd21de0dcb4618 |
| Rocío | e9432dc2f3f99b5d00fb4144d232efda |
| Ricardo | 6464c004dfdf96f42bd5d64f8e3f507d |
| Raúl | 6aca358cf89c4ee1b46cfef0ace4e0bf |
| Micaela | d9537eba52bbfccfb912b2bdf64d6142 |
| Lorena | be637e3073a1e7e5cfb86c5978c9560a |
| Natalia | ac550a1da769ae43f800adbff174e7dc |
| Felipe | 9fedb91a0f93706d7f09b44d0e5b94c1 |
| Pamela | 115d2db0ba51ec6f82172a6246551b17 |
| Lucas | b43cb96566fcc52a71287afbcf498900 |
| Gabriela | d68e1ad7131220df462d00caf7d52001 |
| Julieta | 40dd93cfc62726d9a10e378d63fe9fb2 |
| Tomás | ef257c0254b32357433c5d0dd5388522 |
| Carla | 76f5de481543092426ed96456329db54 |
| Sebastián | ce04175308c38ebe1429f866c2480b57 |
| Belén | 932b0abd0550a946a7c9fa77d0b433ab |
| Daniela | 4f20b8ee035e59c931925351eacf7378 |
| Sofía | 8531995b7030121c4440299ffefd65ef |
| Diego | f2f935dc6e0c1e382f6dd686d1e1e878 |
| Martina | e96e7bee778fcec8a26b2e1d824b6dd9 |
| Ezequiel | ef098d1695add0b35b5c65b3827ad3b4 |
| Agustín | 0cf98521e69e11ba393f944d16ecfa51 |
| Cecilia | 96f6667851fab55af355753e9d806cf3 |
| Alejandro | c3d53e1df4750f72bd4f66d9d171d947 |
| Lucía | 5c1e86a6ed413e62b29974ac120ac435 |
| Gonzalo | 4dea77c53155f93a3f87873b412325a7 |
| Agustina | 75d233774458cae7e375bf7f582c213a |
| Lautaro | 4a868daa1f4aa72e01b10e6fee6c736d |
| Verónica | d45e6690027091d238da45f37816342b |
| Joaquín | 0a3c1c2ca143f24b15ab06eea2a3806b |
| Carlos | 42ab06fc9d3f4f885b29528a6fff9e06 |
| Maximiliano | 98ee51f7953be869c88c256a54d9295d |
| Fabricio | 20775e3bb85fa3ec2701d374057540de |
| Camila | 146e3839b123364ccf95374c6b2ea63a |
| Franco | 470fcd3ceb3271482e0fa2da791bc7cf |
| Florencia | 180b65657a46f840a085fe7e4ef880b4 |

### Paso 2 — Envíos y automatización

Con todos los IDs ya obtenidos en una sola respuesta, se realizaron los envíos de recursos hacia la aldea de Pedro hasta superar cada umbral. La estrategia se dividió según las limitaciones del enunciado:

- **Plata y bronce:** al no tener restricciones, se automatizaron con un **Intruder** de Burp usando un ataque **Cluster bomb** que recorre los IDs de las aldeas, traspasando los recursos en masa. Petición base: `POST /src/ctl/enviar_mercancia.ctl.php` con los parámetros `id_jugador_origen`, `select_jugador_destino`, `select_recurso` y `txt_cantidad`.
- **Oro:** como cada aldea solo puede recibir oro una vez por día, no se podía automatizar en masa. Para el oro se usó directamente el **Repeater**, enviando desde cada aldea de forma controlada.

### Resultado

- Desafío superado ✅
- Recursos finales de Pedro: Oro **51956**, Plata **84834**, Bronce **104459** (todos por encima del objetivo de 34.000 / 38.000 / 56.000).
- Código obtenido: **`136868cdc797f8c6698d5d1b1761aaf7`**

---

# Ventas — Challenge

## Enunciado

Fernando, un amigo, necesita un favor: quiere saber cuántas ventas hizo su competencia. Una vez que averigües ese número, hay que calcular su **MD5**, y ese hash es el código para pasar el desafío. Las ventas se encuentran en la ruta **`/ventas`**.

## Objetivo

Averiguar la cantidad de ventas de la competencia de Fernando y calcular el **MD5** de ese número; ese hash es el código del desafío.

---

## Estado inicial

- URL: `https://chl-bd34b9d0-7611-45a5-a10a-29de5f56183a-ventas.softwareseguro.com.ar/`
- La raíz (`/`) devuelve **404 Not Found**.
- Según el enunciado, las ventas están bajo la ruta `/ventas`.

---

## Proceso de resolución

### Paso 1 — Enumeración por `id` y comportamiento de las respuestas

Siguiendo el patrón de acceso por `id`, se probó `GET /ventas/?id=<n>` y se observó que, según el `id`, la respuesta era **Forbidden** o **Not Found**:

- `/ventas/?id=1` → **Forbidden**
- otro `id` → **Not Found**
- otro `id` → **Forbidden**

Las respuestas **Forbidden** corresponden a **ventas reales** (existentes), mientras que las **Not Found** corresponden a `id` sin venta asociada.

### Paso 2 — Plan: contar los Forbidden con Intruder

La idea era recorrer el rango de `id` con un **Intruder** y **contar cuántos devuelven Forbidden**, es decir, cuántos `id` corresponden a ventas reales. Ese total es la cantidad de ventas de la competencia, sobre la cual luego se calcula el MD5.

**Nota:** Burp Suite **Community** aplica un *rate limit* a las peticiones del Intruder, lo que lo vuelve lento y poco fiable para recorrer muchos `id`. Por eso se optó por un **script propio** que enumera el rango y cuenta las respuestas Forbidden.

### Paso 3 — Resultado del conteo

El script recorrió el rango de `id` y contó las respuestas **Forbidden**:

- **Cantidad de ventas de la competencia = 1641**

El código del desafío es el **MD5 de ese número**.

### Resultado

- Cantidad de ventas de la competencia: **1641**
- Código obtenido (MD5 de `1641`): **`10c272d06794d3e5785d5e7c5356e9ff`**
- Desafío superado ✅
