# Módulo II — Objetivo 9: Evaluación de riesgo de hallazgos IDOR y Ley 25.326 (protección de datos personales)

## Consigna

Encontrar un IDOR es la mitad del trabajo. La otra mitad es explicar cuánto importa y qué se arregla primero. En una auditoría a una aplicación de gestión multiempresa (frontend Angular + Web API ASP.NET Core) se reportaron los cuatro hallazgos que figuran abajo. El equipo solo puede corregir uno por sprint.

1. Investigar la Ley 25.326 de Protección de Datos Personales de Argentina. Identificar qué obligaciones establece respecto de la protección, confidencialidad y seguridad de los datos personales.
2. Averiguar si en algún momento el proyecto presentó vulnerabilidades IDOR. Si no existen antecedentes, realizar una revisión del código para identificar posibles vulnerabilidades de este tipo.
3. A partir de una vulnerabilidad IDOR, ¿puede quedar información expuesta protegida por la Ley de Datos Personales? Explique con un caso.

- **Formato de entrega:** Enlace al archivo `.md` o `.docx`.

---

## Desarrollo

> El proyecto elegido es la aplicación de OKR de Bitsion (frontend React + Web API ASP.NET Core + SQL Server con EF Core). Se revisó solo el código y el historial de git; no se hicieron pruebas contra ningún sistema real. El texto de la consigna no trae la lista de los cuatro hallazgos, así que para la priorización del punto 4 se arma un caso hipotético propio.

### 1. Ley 25.326: obligaciones de protección, confidencialidad y seguridad

La Ley 25.326 (sancionada el 04/10/2000 y publicada en el Boletín Oficial el 02/11/2000) protege los datos personales asentados en archivos, registros, bases o bancos de datos, para garantizar el honor, la intimidad y el acceso a la información propia (art. 1). Su reglamento es el Decreto 1558/2001 y el órgano de control es la AAIP (Agencia de Acceso a la Información Pública).

Dos definiciones del art. 2 que se usan más abajo: un **dato personal** es información de cualquier tipo referida a personas físicas o de existencia ideal determinadas o determinables, y un **dato sensible** es el que revela origen racial o étnico, opiniones políticas, convicciones religiosas, filosóficas o morales, afiliación sindical, o información referente a la salud o la vida sexual.

| Artículo | Obligación | Qué implica para una aplicación web |
|---|---|---|
| Art. 4 (calidad) | Los datos deben ser ciertos, adecuados, pertinentes y **no excesivos**, usarse solo para la finalidad con que se recolectaron, mantenerse actualizados y destruirse cuando dejen de ser necesarios. | Cada endpoint devuelve solo los campos necesarios (un DTO mínimo, no la entidad completa) y se define cuánto tiempo se conserva cada dato. |
| Art. 5 (consentimiento) | El tratamiento es ilícito si no hay consentimiento libre, expreso e informado (salvo excepciones, como una obligación legal o una relación contractual). | Tiene que haber una base legal para guardar datos de empleados y usuarios. |
| Art. 7 (categorías de datos) | Nadie puede ser obligado a dar datos sensibles, y solo se recolectan por razones de interés general autorizadas por ley. | Evitar que los adjuntos y las notas de texto libre acumulen datos de salud, sindicales, etc. |
| **Art. 9 (seguridad)** | El responsable debe adoptar las medidas técnicas y organizativas necesarias para garantizar la seguridad y confidencialidad de los datos, evitando su adulteración, pérdida, **consulta o tratamiento no autorizado**. Prohíbe registrar datos en bancos que no reúnan condiciones técnicas de integridad y seguridad. | Es el artículo que viola un IDOR: es, literalmente, una consulta no autorizada. Exige control de acceso por recurso y no solo por rol. |
| **Art. 10 (confidencialidad)** | Quien intervenga en cualquier fase del tratamiento está obligado al secreto profesional, incluso después de terminada la relación con el titular. | Alcanza a administradores, desarrolladores y soporte con acceso a la base. |
| Art. 14 y 16 | El titular puede acceder a sus datos (respuesta en 10 días corridos) y pedir su rectificación, actualización o supresión (5 días hábiles). | Hay que poder extraer y corregir lo que se guarda de una persona, por ejemplo el historial de cambios con su nombre. |
| Art. 21 | Las bases de datos deben inscribirse indicando finalidad, tipo de datos y medidas de seguridad. | La base de usuarios y la de historial son bancos de datos. |
| Art. 31 | Sanciones administrativas: apercibimiento, suspensión, multa (en el texto de la ley, de $1.000 a $100.000), clausura o cancelación del archivo, sin perjuicio de las responsabilidades civiles y penales. | La Resolución AAIP 240/2022 (B.O. 05/12/2022) reemplazó la clasificación de infracciones (leves, graves y muy graves) y los parámetros de graduación, y la Resolución 244/2022 fijó topes cuando una misma conducta recibe varias multas: $3.000.000 (leves), $10.000.000 (graves) y $15.000.000 (muy graves). |
| **Art. 32 (penal)** | Incorpora al Código Penal el art. 117 bis (insertar o proporcionar datos falsos en un archivo de datos personales) y el **art. 157 bis**: prisión de un mes a dos años a quien, a sabiendas e ilegítimamente, o **violando sistemas de confidencialidad y seguridad**, acceda a un banco de datos personales, o revele información que está obligado a mantener en secreto. | Quien explota un IDOR para leer datos ajenos accede violando esos sistemas. El responsable que no los protegió responde por el art. 9. |

El Decreto 1558/2001 no fija medidas técnicas concretas para el art. 9: dispone que los contratos de servicios de tratamiento incluyan los niveles de seguridad previstos en la ley y en las normas complementarias (art. 25) y crea la autoridad de control (art. 29). Las medidas concretas las aprobó la **Disposición 11/2006** de la Dirección Nacional de Protección de Datos Personales (sancionada el 19/09/2006 y publicada en el Boletín Oficial el 22/09/2006), que define **tres niveles de seguridad** «conforme la naturaleza de la información tratada»:

- **Básico:** para todos los archivos con datos personales. Pide, entre otras cosas, un Documento de Seguridad de Datos Personales y el «control de acceso de usuarios a datos y recursos necesarios para la realización de sus tareas».
- **Medio:** se suma al básico para empresas privadas que prestan servicios públicos y para quienes deben guardar secreto de la información por ley (por ejemplo, el secreto bancario).
- **Crítico:** se suma a los anteriores para los archivos con datos sensibles. Exige «un registro de accesos con información que identifique al usuario que accedió», con fecha y hora, tipo de acceso y si fue autorizado o denegado, que debe analizarse periódicamente y conservarse como mínimo tres años.

Esto se relaciona con el IDOR: en una base con datos sensibles, una consulta no autorizada tiene que dejar rastro y poder detectarse. Una prórroga posterior de los plazos de implementación (Disposición 9/2008) figura en InfoLEG; no pude confirmar si hay normas más recientes que modifiquen la Disposición 11/2006. Además, la ley no prevé expresamente un deber de notificar los incidentes de seguridad, pero eso no reduce la responsabilidad: el art. 9 igualmente exige evitar la consulta no autorizada.

**Síntesis:** la ley obliga a asegurar los datos (art. 9) y a mantenerlos en secreto (art. 10), impidiendo el acceso no autorizado. Un control de acceso a nivel de objeto es un requisito directo de esas obligaciones.

Fuentes: [texto de la ley en argentina.gob.ar](https://www.argentina.gob.ar/normativa/nacional/64790/texto), [texto en InfoLEG](https://servicios.infoleg.gob.ar/infolegInternet/anexos/60000-64999/64790/texact.htm) [Decreto 1558/2001](https://servicios.infoleg.gob.ar/infolegInternet/anexos/70000-74999/70368/norma.htm), [Disposición 11/2006 DNPDP](https://www.argentina.gob.ar/normativa/nacional/disposici%C3%B3n-11-2006-120120/texto) y [Resolución AAIP 244/2022](https://www.argentina.gob.ar/normativa/nacional/norma-376196/texto).

### 2. ¿El proyecto presentó vulnerabilidades IDOR?

En esta aplicación la «propiedad» de un recurso no es de un usuario creador sino de un **área**: el token trae un `areaId` y cada recurso tiene un `AreaId`. Un IDOR acá es un usuario autenticado de un área que accede a recursos de otra (escalamiento horizontal).

**Antecedentes.** Ningún commit se llama «IDOR», pero el historial de git muestra huecos reales de lectura entre áreas durante la primera versión, todos cerrados:

| Fecha | Commit | Qué pasaba |
|---|---|---|
| 03/09/2026 | `4ed7faf` «Filtrar por área la lectura de objetivos» | `GET /objetivos` y `/{id}` no verificaban el área: un responsable de área leía objetivos de otras. De ahí salió la utilidad común de autorización por área y el 403 genérico, para no revelar si el recurso existe. |
| 03/09/2026 | `0edb6d4` «Filtrar por área la lectura de iniciativas, riesgos y comentarios» | El mismo hueco en los listados de tres controladores. Origen de la regla del proyecto: un `GET` de un recurso que cuelga de un objetivo se autoriza por el área del objetivo. |
| 13/10/2026 | `2c1f501` y `61c4696` | Matriz exhaustiva de permisos (que falla si aparece una acción sin decidir su permiso) y un test creado para el «agujero que la matriz por rol no ve»: apuntar a *mi* indicador en la ruta pero a un hijo (medida, acción, riesgo, valor) de *otra* área. |
| 02 y 03/12/2026 | `435f412` y `47cb582` | Fórmulas con términos de otro KPI: los valores de otra área no viajan al responsable de área. |

No hay registro de que alguno de esos huecos se haya explotado.

**Revisión del código actual.** Se revisaron los 49 controladores de la API, buscando cada acción que recibe un identificador y comprobando que autorice sobre el **recurso** y no solo sobre el rol. Lo verificado:

- Toda la API exige autenticación (`MapControllers().RequireAuthorization()`).
- Se resuelve el área del recurso y se compara con el `areaId` del token. Si el recurso no existe, se compara contra un valor que nunca coincide, así que el **403 es idéntico para un recurso ajeno y para uno inexistente** y no hay forma de enumerar qué existe.
- Los hijos (medidas, valores, eventos, hitos, notas, enlaces, riesgos, archivos) se autorizan por el área del padre y el servicio verifica que el hijo pertenezca a ese padre: la búsqueda es por el par `padreId + hijoId`.
- Los identificadores son GUID aleatorios, no enumerables.
- El listado y la ficha de usuarios, y el historial global, son solo del Administrador.
- El login responde lo mismo si la cuenta no existe.

Resultado: **no se encontró ningún IDOR explotable.** Sí aparecieron tres puntos menores:

1. **Baja.** Un responsable de área puede asignar como responsable o suplente de *su* indicador a cualquier usuario activo si conoce su GUID. El servicio solo valida que el usuario exista y esté activo, y la respuesta devuelve su nombre, o sea que confirma que existe y quién es. Para explotarlo hace falta conocer un GUID aleatorio, y el selector de la interfaz solo lista usuarios del área. No hay un test que lo cubra.
2. **Informativa.** El consolidado de objetivos y las reuniones gerenciales son legibles por los cuatro roles. Es una decisión de producto, pero conviene revisar qué campos son realmente necesarios (art. 4).
3. **Informativa.** Los catálogos globales (períodos, ciclos, áreas) son legibles por cualquier usuario autenticado y solo exponen el nombre del responsable de cada área.

Para el Objetivo 4 se escribió además una prueba de integración contra IDOR sobre indicadores: ocho casos que verifican que un usuario de otra área no puede leer, modificar ni archivar un indicador ajeno (403 con código estable y el recurso intacto en la base), más los controles positivos. Pasa en verde, y al introducir un defecto temporal en la comparación de área fallan cinco casos.

### 3. IDOR y datos protegidos por la Ley 25.326: un caso

Sí. Un IDOR de lectura es, en términos de la ley, una **consulta no autorizada** (art. 9), y si los datos son de personas identificables, también rompe la confidencialidad (art. 10). La gravedad depende de qué hay detrás del identificador. Esta aplicación guarda datos personales: nombre, correo y rol de los usuarios; responsables y suplentes de indicadores y acciones; el historial de cambios (quién modificó qué y cuándo, con valor anterior y nuevo); y adjuntos de hasta 10 MB y notas de texto libre, que pueden contener datos de terceros.

> Caso hipotético. Hoy no es posible, porque la descarga autoriza por el área del indicador. Sirve para dimensionar el riesgo.

Supongamos que el endpoint de descarga de adjuntos `GET /api/indicadores/{indicadorId}/archivos/{archivoId}/archivo` **no** comprobara el área del indicador y solo exigiera estar autenticado: el error típico de un controlador nuevo escrito sin el chequeo por recurso.

1. Una persona con rol `ResponsableArea` de Comercial, con su cuenta legítima, ve en su pantalla la URL de un archivo propio, con un GUID.
2. Consigue GUID de archivos de Recursos Humanos por un enlace reenviado, un correo o un log compartido con soporte, y los pide con su propio token.
3. Entre los adjuntos del KPI «Distribución de categorías de desempeño» hay una planilla con legajo, nombre y categoría de desempeño de empleados, y un acta con el motivo de bajas por salud (los adjuntos son inventados para el ejemplo).
4. El servidor responde 200 con el archivo: la persona de Comercial obtuvo datos personales de empleados que no podía ver.

**Qué queda expuesto y bajo qué artículo:**

- Nombre, legajo y desempeño son **datos personales** (art. 2). Usarlos fuera de su finalidad incumple el art. 4, y su consulta no autorizada, el art. 9.
- El motivo de una baja por salud es un **dato sensible** (arts. 2 y 7), de máxima protección.
- Los empleados son los titulares y la empresa es la responsable: no hace falta que el titular de la cuenta tenga mala fe para que la empresa incumpla el art. 9 y el deber de confidencialidad del art. 10.

**Consecuencias:**

- **Administrativas (art. 31):** apercibimiento, multa y, en un caso grave, suspensión o cancelación de la base, a cargo de la AAIP.
- **Penales (art. 32, art. 157 bis del Código Penal):** quien explotó el IDOR accedió a un banco de datos violando sistemas de confidencialidad y seguridad, y quien revela lo obtenido también incurre.
- **Civiles:** daños y perjuicios reclamados por los titulares.

**Cómo lo evita hoy el proyecto:** la descarga autoriza el área del indicador, busca el archivo por el par indicador + archivo, responde el mismo 403 exista o no el recurso y fuerza la descarga como adjunto. Además hay un test que recorre por reflexión todas las acciones de la API: si aparece una sin decisión de permiso, el build falla.

### 4. ¿Qué se arregla primero? Caso hipotético de cuatro hallazgos

> Todo lo de este punto es inventado para el ejercicio. Ninguno de estos hallazgos existe en el proyecto.

La consigna dice que el equipo solo puede corregir un hallazgo por sprint, así que hace falta un criterio para elegir. Se usa esta prioridad:

> **Prioridad = Explotabilidad + Alcance + Sensibilidad del dato + Dificultad de detección**, cada uno de 1 (bajo) a 3 (alto).

- **Explotabilidad:** ¿hace falta conocer un GUID aleatorio o el ID es secuencial? ¿Alcanza con estar autenticado?
- **Alcance:** ¿un registro o toda la base? ¿solo lectura o también modificación y borrado?
- **Sensibilidad (Ley 25.326):** 1 = contacto o identificación mínima, 2 = datos personales con valor económico o fuerte poder identificatorio, 3 = dato sensible del art. 7.
- **Detección:** 3 = no deja traza, 1 = queda registrado.

**Escenario.** «FacturaNube» es una aplicación SaaS multiempresa de facturación y recursos humanos (Angular + Web API ASP.NET Core). Cada usuario pertenece a una empresa cliente y su token trae el claim `empresaId`. En los cuatro hallazgos el servidor valida el **rol**, pero no compara el `empresaId` del recurso con el del token.

| # | Hallazgo | Tipo | Identificador | Qué se obtiene |
|---|---|---|---|---|
| H1 | `GET /api/empleados/{id}` | Lectura | Entero secuencial | Legajo de cualquier empleado de cualquier empresa: nombre, CUIL, domicilio y salario |
| H2 | `PUT /api/facturas/{id}/anular` | Escritura | Entero secuencial | Anular facturas ya emitidas de otra empresa |
| H3 | `GET /api/adjuntos/{id}` | Lectura | GUID aleatorio (pero aparece en enlaces compartidos y logs) | Adjuntos, entre ellos certificados médicos de licencias |
| H4 | `GET /api/usuarios/{id}` | Lectura | Entero secuencial | Nombre, correo y rol de usuarios de otras empresas |

**Un caso por hallazgo:**

- **H1.** Un administrador de la empresa «Alfa» prueba con su propio legajo (id 4021) y cambia el número a 4022, 4023… El servidor responde 200 con empleados de «Beta» y «Gamma». Con un script de unos minutos descarga toda la nómina con los sueldos. Es información personal con valor económico (art. 2); su consulta viola los arts. 9 y 10 y excede la finalidad con que se recolectó (art. 4). Nada deja traza, porque las lecturas no se auditan.
- **H2.** Una persona de «Alfa» anula la factura 88310, que es de un cliente de «Beta». La empresa afectada se entera cuando su contador no puede conciliar el mes. No expone datos personales, pero rompe la **integridad** del banco de datos (art. 9: evitar la adulteración) y tiene consecuencias fiscales. Queda en el historial con el usuario que la hizo, por eso se detecta y se revierte con más facilidad.
- **H3.** Un empleado de «Alfa» recibe por error un correo con el enlace a un adjunto de «Beta» y prueba si su sesión abre otros adjuntos pegando GUID que ve en un log compartido con soporte. Descarga un certificado médico: es un dato de **salud, sensible** (arts. 2 y 7). Que el GUID sea difícil de adivinar no es un control de acceso. Es el de mayor impacto por cada dato filtrado.
- **H4.** Cualquier usuario de «Alfa» recorre los ids y obtiene nombres, correos y roles de miles de usuarios de otras empresas. Son datos de identificación, no sensibles, pero sirven para phishing dirigido y para atacar H1 (por ejemplo, saber quiénes son los administradores de otras empresas).

**Puntaje:**

| # | Explotabilidad | Alcance | Sensibilidad | Detección | Total |
|---|---|---|---|---|---|
| H1 | 3 (id secuencial, basta estar autenticado) | 3 (toda la nómina de todas las empresas) | 2 | 3 | **11** |
| H4 | 3 | 3 | 1 | 3 | **10** |
| H3 | 1 (GUID) | 2 (un archivo por vez) | 3 | 3 | **9** |
| H2 | 3 | 2 (un registro por vez, pero es escritura) | 1 (pero daña la integridad, con impacto fiscal) | 1 | **7** |

**Decisión: se corrige H1 en este sprint.** Tiene el mayor puntaje (se explota con una iteración trivial, alcanza a todas las empresas, expone datos personales con valor económico y no deja rastro) y comparte la causa con los otros tres, así que se corrige de forma que sirva para todos:

1. Tomar el `empresaId` **del token**, nunca del body ni de la ruta, y filtrar la consulta por ese valor: `WHERE Id = @id AND EmpresaId = @empresaDelToken`. Si no hay fila, devolver el mismo 403 o 404 que para un recurso inexistente, para no revelar si existe.
2. Hacerlo en un único punto reutilizable (un filtro o servicio de autorización por recurso), no endpoint por endpoint.
3. Agregar un test de integración: un usuario de la empresa A intenta leer un empleado de la empresa B y debe recibir 403/404, más un control positivo que lee uno propio.
4. Registrar las lecturas de datos de personal (art. 9: poder detectar desviaciones).

**Qué queda para después:**

- **H3 es el siguiente**, aunque su puntaje sea menor que el de H1 y H4: es el único con datos sensibles (art. 7), y en un desempate pesa más el dato sensible que la facilidad de explotación. Mientras tanto, hay que sacar los GUID de adjuntos de los logs y de los enlaces compartidos.
- **H4** se cierra casi sin costo con el mismo filtro del punto anterior.
- **H2** va último: tiene el puntaje más bajo y, como queda en el historial, es el más fácil de detectar y revertir. Su corrección debe incluir la validación de propiedad antes de cualquier escritura.

**Lo que enseña el caso:** el puntaje ordena, pero la causa común (falta de control por recurso) pesa más que cualquier hallazgo individual. Conviene elegir el hallazgo cuya corrección deje una solución reutilizable para los demás, y cubrirla con un test que recorra todas las acciones, como ya hace este proyecto.
