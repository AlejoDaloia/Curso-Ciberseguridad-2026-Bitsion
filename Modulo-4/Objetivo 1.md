# Módulo IV — Objetivo 1: Revisión de código .NET #1 — Precios y cantidades que manda el cliente

## Consigna

Revisar un endpoint de checkout (.NET / ASP.NET Core). El frontend React arma el carrito y le envía a la API cada producto con su **cantidad** y su **precio unitario**.

1. Identificar qué datos toma la API del cliente y no debería confiar. Señalar las líneas.
2. Para cada falla, escribir un body JSON que la explote y qué consigue el atacante.
3. ¿Por qué el `min={1}` del input en React no protege a la API?
4. Reescribir el endpoint corregido (precio desde la base, cantidad 1–99, producto existente, total > 0).

---

## Código original (con las líneas señaladas)

```csharp
public record CartItem(int ProductId, int Quantity, decimal UnitPrice);   // (A) el precio lo define el cliente

[Authorize]
[ApiController]
[Route("api/checkout")]
public class CheckoutController : ControllerBase
{
    // ...
    [HttpPost]
    public async Task<IActionResult> Checkout(List<CartItem> items)
    {
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier)!;

        decimal total = 0;
        foreach (var item in items)
            total += item.Quantity * item.UnitPrice;   // (B) confía en Quantity y UnitPrice del cliente

        _db.Orders.Add(new Order { UserId = userId, Total = total });
        await _db.SaveChangesAsync();
        await _payments.ChargeAsync(userId, total);     // (C) cobra un total controlado por el atacante

        return Ok(new { total });
    }
}
```

---

## 1. Qué datos toma del cliente y no debería confiar

El endpoint construye el **precio final de la compra con datos que vienen enteros del cliente**. Hay tres entradas que son, en realidad, controladas por el atacante:

| # | Dato | Dónde | Problema |
|---|------|-------|----------|
| F1 | **`UnitPrice`** | Línea **(A)** (campo del record) y **(B)** (`item.UnitPrice`) | El precio unitario **nunca** debe venir del cliente: es dato autoritativo del servidor. Acá se usa tal cual para calcular el total. |
| F2 | **`Quantity`** | Línea **(B)** (`item.Quantity`) | No se valida: puede ser **0**, **negativo** o enorme. Un valor negativo resta del total. |
| F3 | **`ProductId`** | Línea (A)/(B) | No se verifica que el producto **exista**; además, al no usarse para buscar el precio, es decorativo. |
| F4 | **El total** | Líneas (B) y **(C)** | Como se deriva de F1+F2, el total enviado a `ChargeAsync` es, de hecho, **elegido por el atacante** (incluye cero o negativos). No hay chequeo de `total > 0`. |

La falla central es **F1 (price tampering)**: la regla de negocio "cada producto vale X" vive en el servidor, pero el endpoint deja que el cliente la redefina.

---

## 2. Bodies de explotación

Suponiendo que el producto 7 cuesta realmente $100.000, el atacante no usa el React: pega directo a `POST /api/checkout`.

**F1 — Falsificar el precio (comprar casi gratis):**
```json
[ { "productId": 7, "quantity": 2, "unitPrice": 0.01 } ]
```
> Consigue: llevarse 2 unidades pagando **$0,02**. Con `"unitPrice": 0` lo consigue **gratis**.

**F2/F4 — Cantidad negativa → total negativo:**
```json
[ { "productId": 7, "quantity": -5, "unitPrice": 100000 } ]
```
> Consigue: `total = -500000`. Según cómo opere la pasarela, un **cobro negativo = reembolso/crédito** a favor del atacante, o al menos una orden corrupta con total negativo que pasa sin control.

**F1+F2 combinados — dejar el total en casi cero:**
```json
[
  { "productId": 7, "quantity": 1,  "unitPrice": 100000 },
  { "productId": 9, "quantity": 1,  "unitPrice": -99999.99 }
]
```
> Consigue: comprar el producto 7 (real) y **compensarlo** con una línea de precio negativo → `total = 0,01`. Útil para esquivar un chequeo ingenuo de "total distinto de cero".

**F3 — Producto inexistente / pedido inválido:**
```json
[ { "productId": 999999, "quantity": 1, "unitPrice": 0 } ]
```
> Consigue: crear una **orden por un producto que no existe** (y a precio arbitrario), porque nunca se valida contra el catálogo.

En todos los casos la orden se guarda y se llama a `ChargeAsync` con el total manipulado: el atacante decide cuánto paga.

---

## 3. ¿Por qué el `min={1}` de React no protege a la API?

Porque es una validación **del lado del cliente**: solo restringe lo que se puede tipear en el `<input>` del navegador, no lo que llega al servidor. El atacante **no usa la aplicación React**: arma la petición HTTP a mano (curl, Burp, la consola del navegador) y manda el JSON que quiera. La validación en el frontend es **experiencia de usuario, no seguridad**; la autoridad sobre los datos tiene que estar **siempre en el servidor**, que debe revalidar todo lo que recibe.

---

## 4. Endpoint corregido

Cambios: el cliente **solo** envía `ProductId` y `Quantity`; el **precio se busca en la base**; se valida que el producto exista y que la cantidad esté entre **1 y 99**; y se **rechaza** cualquier total `<= 0`.

```csharp
// El cliente ya NO envía el precio: solo qué producto y cuántas unidades.
public record CartItemRequest(int ProductId, int Quantity);

[Authorize]
[ApiController]
[Route("api/checkout")]
public class CheckoutController : ControllerBase
{
    private readonly AppDbContext _db;
    private readonly IPaymentGateway _payments;

    public CheckoutController(AppDbContext db, IPaymentGateway payments)
    {
        _db = db;
        _payments = payments;
    }

    [HttpPost]
    public async Task<IActionResult> Checkout(List<CartItemRequest> items)
    {
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier)!;

        if (items is null || items.Count == 0)
            return BadRequest("El carrito está vacío.");

        // Consolido líneas repetidas del mismo producto para validar la cantidad REAL pedida.
        var requested = items
            .GroupBy(i => i.ProductId)
            .Select(g => new { ProductId = g.Key, Quantity = g.Sum(x => x.Quantity) })
            .ToList();

        // Cantidad entre 1 y 99 (validación de servidor, no de UI).
        foreach (var r in requested)
            if (r.Quantity < 1 || r.Quantity > 99)
                return BadRequest($"Cantidad inválida para el producto {r.ProductId} (debe ser 1 a 99).");

        var productIds = requested.Select(r => r.ProductId).ToList();

        // Precios REALES desde la base. El cliente no los toca.
        var products = await _db.Products
            .Where(p => productIds.Contains(p.Id))
            .ToDictionaryAsync(p => p.Id);

        // Todo producto pedido tiene que existir.
        foreach (var r in requested)
            if (!products.ContainsKey(r.ProductId))
                return BadRequest($"El producto {r.ProductId} no existe.");

        // Total calculado SIEMPRE con el precio de la base.
        decimal total = requested.Sum(r => r.Quantity * products[r.ProductId].Price);

        // Un total cero o negativo se rechaza.
        if (total <= 0)
            return BadRequest("El total de la compra es inválido.");

        var order = new Order { UserId = userId, Total = total };
        _db.Orders.Add(order);
        await _db.SaveChangesAsync();

        await _payments.ChargeAsync(userId, total);

        return Ok(new { total });
    }
}
```

### Notas y mejoras adicionales (más allá de lo pedido)

- **Guardar el precio aplicado por línea** (snapshot en `OrderItem`) con el valor de la base al momento de la compra, para trazabilidad y para no re-leer precios cambiantes.
- **Validar stock** del producto antes de cobrar.
- **Transacción / orden en estado "pendiente"**: idealmente cobrar y recién entonces confirmar la orden (o usar una transacción), para que un fallo de pago no deje una orden pagada fantasma. En el original se guarda la orden *antes* de cobrar.
- **Idempotencia** (clave de idempotencia) para evitar cobros duplicados por reintentos.
- `Quantity` ya es `int`, pero conviene además rechazar el body si el modelo no bindea (model validation) y limitar la cantidad de líneas del carrito.

**Resumen:** el servidor es la única fuente de verdad para el **precio**, y debe **revalidar** cantidad, existencia del producto y total. El cliente solo expresa *intención* (qué y cuánto); el *cuánto cuesta* y el *si es válido* los decide el backend.
