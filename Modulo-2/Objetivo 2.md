# Módulo II — Objetivo 2: Ejercicio de Defensa .NET #1 — Filtrar por propietario (Ownership Check)

## Consigna

El siguiente controlador de una Web API ASP.NET Core (.NET 8 + EF Core) tiene **TRES vulnerabilidades IDOR**. Todos los endpoints exigen `[Authorize]`, así que el atacante es un usuario autenticado legítimo.

1. Identificá las tres vulnerabilidades e indicá para cada una qué haría un atacante (petición HTTP de ejemplo).
2. Reescribí el controlador corregido aplicando estas reglas:
   - El identificador del usuario se obtiene SIEMPRE del token/claims (`User.FindFirstValue(ClaimTypes.NameIdentifier)`), nunca de la petición.
   - La condición de propiedad va DENTRO de la consulta a la base (`Where(o => o.Id == id && o.UserId == userId)`), no en un "if" después de traer el registro.
   - El endpoint de listado ya no recibe `userId` por parámetro.
3. Si la orden existe pero pertenece a otro usuario, ¿conviene devolver 403 Forbidden o 404 Not Found? Justificá pensando en la enumeración de recursos.
4. Bonus: agregá un log de seguridad (ILogger) cuando un usuario intenta acceder a una orden ajena, sin registrar datos sensibles.

- **Formato de entrega:** Enlace al archivo `.md` o `.docx` con el código corregido (o enlace a un repositorio/gist).

### Código original (vulnerable) — `OrdersController.cs`

```csharp
[Authorize]
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly AppDbContext _db;
    public OrdersController(AppDbContext db) => _db = db;

    // (A) Listado de órdenes "del usuario"
    // GET /api/orders?userId=7f3c...
    [HttpGet]
    public async Task<IEnumerable<OrderDto>> List([FromQuery] string userId)
    {
        return await _db.Orders
            .Where(o => o.UserId == userId)
            .Select(o => new OrderDto(o.Id, o.Total, o.ShippingAddress))
            .ToListAsync();
    }

    // (B) Detalle de una orden
    // GET /api/orders/1043
    [HttpGet("{id:int}")]
    public async Task<ActionResult<OrderDto>> Get(int id)
    {
        var order = await _db.Orders.FindAsync(id);
        if (order is null) return NotFound();
        return new OrderDto(order.Id, order.Total, order.ShippingAddress);
    }

    // (C) Cancelar una orden
    // DELETE /api/orders/1043
    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Cancel(int id)
    {
        var order = await _db.Orders.FindAsync(id);
        if (order is null) return NotFound();
        _db.Orders.Remove(order);
        await _db.SaveChangesAsync();
        return NoContent();
    }
}

public record OrderDto(int Id, decimal Total, string ShippingAddress);
```

---

# Resolución: Corrección de Vulnerabilidades IDOR en `OrdersController`

## 1. ¿Cuáles son las tres vulnerabilidades y cómo se explotan?

El controlador sufre de **IDOR (Insecure Direct Object Reference)** en todos sus endpoints. Si bien el atributo `[Authorize]` asegura que quien hace la petición tiene una sesión iniciada, el código nunca comprueba si esa persona es realmente la dueña de los datos que está pidiendo o borrando. En pocas palabras, el sistema confía ciegamente en lo que llega desde el cliente.

### A. Ver órdenes de cualquier usuario (`List`)

- **El problema:** El endpoint espera recibir el `userId` como un parámetro en la URL (`[FromQuery]`). Como cualquier usuario puede editar la URL de su navegador o interceptar la petición, basta con cambiar ese identificador para ver el historial de compras de otra persona.
- **¿Qué haría un atacante?** Cambiaría su propio ID en la consulta por el de otro usuario registrado en la plataforma.
- **Ejemplo de petición:**

  ```http
  GET /api/orders?userId=9a8b7c6d-5e4f-3a2b-1c0d-9e8f7a6b5c4d HTTP/1.1
  Host: api.ejemplo.com
  Authorization: Bearer <token_valido_del_atacante>
  ```

### B. Espiar el detalle de una orden ajena (`Get`)

- **El problema:** Acá se busca la orden directamente por su ID numérico (`FindAsync(id)`), sin verificar a quién le pertenece. Como los IDs son números correlativos (1043, 1044, 1045...), adivinar el siguiente es cuestión de sumar uno.
- **¿Qué haría un atacante?** Probaría distintos números en la ruta uno tras otro para ir leyendo cuánto gastaron otros clientes y a qué dirección pidieron el envío.
- **Ejemplo de petición:**

  ```http
  GET /api/orders/1044 HTTP/1.1
  Host: api.ejemplo.com
  Authorization: Bearer <token_valido_del_atacante>
  ```

### C. Cancelar órdenes de otras personas (`Cancel`)

- **El problema:** Pasa exactamente lo mismo que al consultar el detalle. El método busca la orden solo por su ID y la elimina de la base de datos sin preguntar si el usuario que envió el `DELETE` tiene permiso para hacerlo.
- **¿Qué haría un atacante?** Enviaría peticiones `DELETE` apuntando a IDs de compras ajenas para cancelar pedidos de otros usuarios y sabotear la operación del negocio.
- **Ejemplo de petición:**

  ```http
  DELETE /api/orders/1044 HTTP/1.1
  Host: api.ejemplo.com
  Authorization: Bearer <token_valido_del_atacante>
  ```

---

## 2. Código del controlador corregido (con el Bonus incluido)

Para cerrar estas brechas, aplicamos cuatro cambios clave en el controlador:

1. **Sacar la identidad del token:** Dejamos de pedir el `userId` en la URL y lo leemos directamente desde los *claims* del token de autenticación (`ClaimTypes.NameIdentifier`), que viene firmado y no puede ser alterado por el usuario.
2. **Filtrar directo en la base de datos:** En lugar de traer la orden a memoria y después preguntar con un `if` si es del usuario, metemos la condición (`o.UserId == userId`) dentro del `.Where()` de Entity Framework.
3. **Limpiar el listado:** El endpoint `GET /api/orders` ya no recibe parámetros; devuelve únicamente las órdenes de quien hace la consulta.
4. **Registrar intentos sospechosos (Bonus):** Si alguien intenta ver o borrar una orden que no aparece entre las suyas, hacemos un chequeo rápido para ver si el ID existía bajo otro dueño y dejamos una advertencia en los logs.

```csharp
using System.Security.Claims;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

[Authorize]
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly AppDbContext _db;
    private readonly ILogger<OrdersController> _logger;

    public OrdersController(AppDbContext db, ILogger<OrdersController> logger)
    {
        _db = db;
        _logger = logger;
    }

    // (A) Listado de órdenes del usuario autenticado
    // GET /api/orders
    [HttpGet]
    public async Task<ActionResult<IEnumerable<OrderDto>>> List()
    {
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
        if (string.IsNullOrEmpty(userId))
        {
            return Unauthorized();
        }

        var orders = await _db.Orders
            .Where(o => o.UserId == userId)
            .Select(o => new OrderDto(o.Id, o.Total, o.ShippingAddress))
            .ToListAsync();

        return Ok(orders);
    }

    // (B) Detalle de una orden propia
    // GET /api/orders/1043
    [HttpGet("{id:int}")]
    public async Task<ActionResult<OrderDto>> Get(int id)
    {
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
        if (string.IsNullOrEmpty(userId))
        {
            return Unauthorized();
        }

        var order = await _db.Orders
            .Where(o => o.Id == id && o.UserId == userId)
            .Select(o => new OrderDto(o.Id, o.Total, o.ShippingAddress))
            .FirstOrDefaultAsync();

        if (order is null)
        {
            await LogIfUnauthorizedAccessAsync(id, userId, "GET");
            return NotFound();
        }

        return Ok(order);
    }

    // (C) Cancelar una orden propia
    // DELETE /api/orders/1043
    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Cancel(int id)
    {
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
        if (string.IsNullOrEmpty(userId))
        {
            return Unauthorized();
        }

        var order = await _db.Orders
            .Where(o => o.Id == id && o.UserId == userId)
            .FirstOrDefaultAsync();

        if (order is null)
        {
            await LogIfUnauthorizedAccessAsync(id, userId, "DELETE");
            return NotFound();
        }

        _db.Orders.Remove(order);
        await _db.SaveChangesAsync();

        return NoContent();
    }

    // Verifica si el ID existe en la base de datos bajo otro dueño para dejar registro del intento,
    // evitando traer la entidad completa a memoria y sin loguear datos personales.
    private async Task LogIfUnauthorizedAccessAsync(int orderId, string requesterUserId, string action)
    {
        var orderExists = await _db.Orders.AnyAsync(o => o.Id == orderId);
        if (orderExists)
        {
            _logger.LogWarning(
                "Posible intento de IDOR: el usuario {UserId} intentó hacer {Action} sobre la orden {OrderId}, que pertenece a otra cuenta.",
                requesterUserId,
                action,
                orderId);
        }
    }
}

public record OrderDto(int Id, decimal Total, string ShippingAddress);
```

---

## 3. ¿Conviene devolver `403 Forbidden` o `404 Not Found`?

Siempre conviene responder con **`404 Not Found`**.

### ¿Por qué?

Si devolvemos un `403 Forbidden` cuando la orden es de otra persona y un `404 Not Found` cuando el número de orden no existe, le estamos dando pistas gratis al atacante. Con esa diferencia, alguien que esté probando IDs al azar puede saber perfectamente qué órdenes existen en el sistema y cuáles no (enumeración de recursos), e incluso deducir cuántas ventas tiene la plataforma.

Al devolver `404 Not Found` en ambos casos, no revelamos nada: para ese usuario, si no tiene permiso para ver la orden, directamente no existe.

---

## 4. Sobre el log de seguridad (`ILogger`)

- **Cómo funciona:** Cuando la consulta filtrada devuelve `null`, lanzamos un `AnyAsync` para chequear únicamente si ese `id` existe en la tabla. De esta forma, si alguien se equivocó tipeando un número inexistente no llenamos el log de ruido, pero si está probando IDs reales de otros clientes, disparamos una alerta (`LogWarning`).
- **Cuidado de la privacidad:** En el mensaje del log guardamos solo los identificadores técnicos (`UserId`, `OrderId` y el verbo HTTP). Nunca volcamos la dirección de envío, el monto de la compra ni el token de sesión, cumpliendo con las buenas prácticas de no exponer datos sensibles en los archivos de registro.
