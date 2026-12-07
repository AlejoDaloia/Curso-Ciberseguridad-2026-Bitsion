# Módulo II — Objetivo 1: ¿Qué es un IDOR? (Conceptos y clasificación)

## Consigna

Investigá qué es una vulnerabilidad IDOR (Insecure Direct Object Reference) y respondé en un documento:

1. Definí IDOR con tus palabras. ¿Por qué se dice que es una falla de **AUTORIZACIÓN** y no de autenticación?
2. Relacioná IDOR con: OWASP Top 10 A01:2021 (Broken Access Control), OWASP API Security API1:2023 (BOLA - Broken Object Level Authorization) y CWE-639.
3. Explicá la diferencia entre escalamiento **HORIZONTAL** (acceder a datos de otro usuario del mismo rol) y **VERTICAL** (acceder a funciones de un rol superior). Da un ejemplo de cada uno en una API de una aplicación de Bitsion.
4. Enumerá al menos 4 lugares donde puede viajar el identificador vulnerable además de la URL (ej.: query string, body JSON, headers, cookies, nombre de archivo).
5. ¿Usar GUIDs en lugar de IDs numéricos soluciona un IDOR? Justificá.

- **Formato de entrega:** Enlace al archivo `.md` o `.docx`.

### Recursos

- OWASP Cheat Sheet: Insecure Direct Object Reference Prevention
- OWASP Top 10 A01:2021 - Broken Access Control
- OWASP API1:2023 - Broken Object Level Authorization
- CWE-639: Authorization Bypass Through User-Controlled Key

---

## Desarrollo

### 1. Definición de IDOR

Un **IDOR (Insecure Direct Object Reference)** es una vulnerabilidad de control de acceso que aparece cuando una aplicación recibe un identificador directo de un objeto o recurso (un ID, un UUID, el nombre de un archivo, etc.) desde el cliente y lo usa para buscar o modificar datos **sin comprobar si el usuario actual está autorizado** a interactuar con ese registro.

Es una falla de **autorización** (y no de autenticación) porque el usuario puede estar perfectamente autenticado —tiene un token válido y la aplicación sabe quién es—, pero el sistema no verifica si *ese* usuario tiene permiso sobre *ese* objeto puntual. El problema no es "quién sos", sino "qué tenés derecho a ver o modificar".

### 2. Relación con estándares y clasificaciones

Un IDOR es un caso concreto de falla de control de acceso, donde se accede o manipula un recurso usando una referencia directa sin validar permisos sobre ese objeto.

- **CWE-639 (Authorization Bypass Through User-Controlled Key):** describe el defecto técnico específico de permitir que una clave o identificador controlado por el usuario eluda la comprobación de autorización.
- **OWASP Top 10 A01:2021 (Broken Access Control):** es la categoría general de control de acceso roto en aplicaciones web en la que encaja IDOR.
- **OWASP API Security API1:2023 (BOLA - Broken Object Level Authorization):** es el equivalente directo de IDOR en el contexto de APIs, enfocado en la falta de validación de permisos a nivel de objeto en cada endpoint.

### 3. Escalamiento horizontal vs. vertical de privilegios

- **Horizontal:** un usuario accede a datos o acciones de otro usuario con el mismo nivel de rol. Nadie sube de rango; el atacante se mueve «al costado». Es la familia de fallas conocida como IDOR / BOLA (referencia directa a objetos sin autorización por recurso).
- **Vertical:** un usuario accede a funciones reservadas a un rol superior (por ejemplo, de usuario común a administrador). Se «sube» en la jerarquía. Suele deberse a controles de rol faltantes en el servidor, o a confiar en lo que decide el cliente.

> Ejemplo con la aplicación de OKR de Bitsion. Los endpoints son inventados para el ejercicio, y las fallas son hipotéticas.

#### Escalamiento horizontal

Dos usuarios con el mismo rol, `ResponsableArea`: Laura, de Comercial, y Martín, de Recursos Humanos. Laura consulta los indicadores de su área:

```http
GET /api/indicadores/7f3a…c1   (indicador de Comercial)
Authorization: Bearer <token de Laura, ResponsableArea de Comercial>
```

Si la API solo comprueba que el token sea válido y que el rol sea `ResponsableArea`, pero no verifica que el indicador pertenezca al área de Laura, ella puede cambiar el identificador por el de un indicador de RR.HH.:

```http
GET /api/indicadores/2b9d…e8   → devuelve metas, valores y riesgos de Recursos Humanos
```

No cambió de rol: sigue siendo `ResponsableArea`. Accedió a datos de un área ajena, y con identificadores de otros indicadores podría ir recorriendo todo el sistema. Lo mismo valdría para escribir:

```http
PUT /api/indicadores/2b9d…e8/valores   {"mes": 11, "valor": 100}
```

**Corrección:** autorizar por el dato, no solo por el rol: comparar el área del recurso con el área del usuario (`indicador.AreaId == usuario.AreaId`) y devolver `403` (o `404` para no revelar que existe) si no coincide.

#### Escalamiento vertical

Laura, `ResponsableArea`, intenta una función que es solo del Administrador: cerrar el período de carga, que bloquea la escritura de todos los meses anteriores:

```http
POST /api/periodo-de-carga/avanzar
Authorization: Bearer <token de Laura, ResponsableArea>
```

La pantalla «Períodos de carga» le oculta el botón, pero si el endpoint no exige el rol en el servidor, Laura arma la llamada a mano y cierra el mes para toda la empresa. Otro caso: cambiarse el rol a sí misma.

```http
PUT /api/usuarios/mi-cuenta   {"nombre": "Laura", "rol": "Administrador"}
```

Si la API acepta ese campo, Laura se vuelve administradora: subió de nivel.

**Corrección:** exigir una política de autorización explícita en cada acción que escribe, por ejemplo `[Authorize(Policy = "PuedeAdministrar")]`, y no aceptar del cliente datos como el rol. La interfaz solo oculta; la que autoriza es la API.

### 4. Dónde puede viajar el identificador vulnerable

Además de ir en la ruta de la URL, un ID vulnerable en un IDOR puede viajar en distintos puntos de la petición:

- **Query string:** en parámetros después del `?`, por ejemplo `GET /api/ventas?ventaId=7`.
- **Body (JSON, XML, form-data):** dentro del cuerpo de peticiones `POST`, `PUT` o `PATCH`, por ejemplo `{"accountId": "1234"}`.
- **Cookies:** almacenado en una cookie enviada automáticamente por el navegador en cada solicitud, por ejemplo `current_profile_id=10`.
- **Nombre o ruta de archivo:** en descargas, cargas o referencias a ficheros, por ejemplo `GET /api/descargar?file=reporte_usuario_2.pdf`.

### 5. ¿Usar GUIDs soluciona un IDOR?

No, usar GUIDs no termina de solucionar un IDOR. Como mucho puede dificultar adivinar o enumerar identificadores a ciegas, pero la vulnerabilidad sigue intacta si el servidor no valida permisos.

**¿Por qué no lo soluciona?**

- **La falla es de autorización:** un IDOR existe cuando el backend acepta un identificador y confía en que el usuario tiene derecho sobre ese objeto, sin comprobar la propiedad o los permisos del usuario autenticado.
- **Un GUID conocido o filtrado sigue siendo explotable:** si el GUID aparece en una respuesta de API, en otra pantalla, en logs, en enlaces compartidos o en una lista que el usuario puede ver, cualquiera con ese valor puede pedir o modificar el recurso si falta el chequeo de acceso.
- **Falsa sensación de seguridad:** cambiar IDs secuenciales por GUIDs puede frenar escaneos masivos rápidos, pero no corrige el problema de fondo en el código.
