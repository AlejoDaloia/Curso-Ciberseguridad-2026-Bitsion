# Módulo IV — Objetivo 2: Revisión de código .NET #2 — Condición de carrera al canjear un cupón

## Consigna

Un cupón de **un solo uso** suma saldo a la billetera. Hay una condición de carrera **TOCTOU** (*Time Of Check to Time Of Use*): el código primero **verifica** que el cupón no fue usado y después **actúa**, en dos pasos separados. Si llegan varias peticiones a la vez, todas pasan la verificación antes de que alguna cambie el estado.

1. Señalar la línea del **CHECK** y la del **USE**.
2. Armar una línea de tiempo con dos peticiones simultáneas (A y B) con el mismo cupón y mostrar por qué el usuario recibe el saldo dos veces.
3. ¿Por qué `lock` de C# no alcanza cuando la API está desplegada en múltiples instancias? ¿Qué tipo de solución garantiza la exclusión mutua entre todas las instancias?

---

## 1. CHECK y USE

```csharp
var coupon = await _db.Coupons.SingleOrDefaultAsync(c => c.Code == code);

if (coupon is null || coupon.Used)          // (1) CHECK  -> verifica que el cupón NO fue usado
    return BadRequest("Cupón inválido o ya usado");

var wallet = await _db.Wallets.SingleAsync(w => w.UserId == userId);
wallet.Balance += coupon.Amount;            // (3) efecto: acredita el saldo
coupon.Used = true;                         // (2) USE   -> recién acá se marca como usado
await _db.SaveChangesAsync();               //     y recién acá se persiste en la base
```

- **CHECK:** `if (coupon is null || coupon.Used)` — lee `coupon.Used`.
- **USE:** `coupon.Used = true;` (persistido por `SaveChangesAsync()`).

El problema es la **ventana entre el CHECK y el USE**: entre que se lee `Used == false` y que se escribe `Used = true` en la base, pasa tiempo (leer la billetera, sumar, y recién el `SaveChanges`). Durante esa ventana, el estado en la base sigue siendo `Used = false`, así que cualquier otra petición concurrente **también pasa el CHECK**. La verificación y la acción **no son atómicas**.

Nota: cada petición HTTP corre con su propio `DbContext` (scoped) y su propia copia en memoria del cupón y la billetera; no comparten estado. Las dos leen `Used = false` directo de la base.

---

## 2. Línea de tiempo: dos peticiones simultáneas (A y B), cupón `BIENVENIDA500` (Amount = 500)

Estado inicial: cupón `Used = false`, billetera `Balance = 0`.

| Tiempo | Petición A | Petición B | Estado en la base |
|--------|-----------|-----------|-------------------|
| t1 | Lee cupón → `Used = false` → **pasa el CHECK** | | cupón `Used=false`, balance 0 |
| t2 | | Lee cupón → `Used = false` → **pasa el CHECK** | cupón `Used=false`, balance 0 |
| t3 | Lee billetera → `Balance = 0` | | |
| t4 | | Lee billetera → `Balance = 0` | |
| t5 | `Balance = 0 + 500`; `Used = true`; **SaveChanges (commit)** | | cupón `Used=true`, **balance 500** |
| t6 | | `Balance = 0 + 500`; `Used = true`; **SaveChanges (commit)** | cupón `Used=true`, **balance 1000** |

Las dos peticiones leyeron `Used = false` **antes** de que cualquiera escribiera `Used = true` (t1 y t2 ocurren antes del primer commit en t5). Por eso **ambas pasan el CHECK** y **ambas ejecutan el efecto**: el cupón de un solo uso se canjea dos veces y la billetera termina con **1000 en vez de 500**.

El ataque es trivial: el atacante dispara **N peticiones en paralelo** con el mismo código (por ejemplo con `curl` en paralelo o Burp Intruder). Cuantas más entren dentro de la ventana, más veces se acredita el saldo. Es el mismo patrón que vimos en el módulo anterior sobre condiciones de carrera: **"verificar y después actuar" en pasos separados es explotable bajo concurrencia.**

> Aclaración sobre el saldo: para que la billetera termine en 1000 (y no en 500 por una *lost update*), la suma debe aplicarse como incremento sobre el valor ya comiteado. Independientemente de ese detalle, **la garantía rota es la del cupón de un solo uso**: el CHECK deja pasar más de un canje, y cada canje intenta acreditar. La corrección ataca justamente esa no-atomicidad.

---

## 3. ¿Por qué `lock` de C# no alcanza con múltiples instancias?

`lock` (que por debajo es `Monitor.Enter/Exit`) es un mecanismo de sincronización **en memoria y dentro de un solo proceso**. Garantiza exclusión mutua solo entre los hilos de **esa misma instancia del CLR**.

Cuando la API está desplegada en **múltiples instancias** (varios contenedores/pods/servidores detrás de un balanceador de carga, que es lo normal al escalar horizontalmente):

- Cada instancia tiene su **propio proceso, su propio CLR y su propio objeto de lock**. El `lock` de la instancia 1 no sabe nada del de la instancia 2.
- Si la petición A cae en la **instancia 1** y la B en la **instancia 2**, cada una toma **su** lock local sin bloquear a la otra → **la carrera persiste** exactamente igual.
- Además, un lock en memoria no sobrevive a reinicios ni coordina nada entre máquinas.

**Qué sí garantiza la exclusión mutua entre todas las instancias:** hay que llevar la atomicidad al **recurso compartido**, que es la **base de datos** (la única cosa que todas las instancias ven). Opciones (de más recomendada a menos):

1. **Operación atómica de *compare-and-set* en la base** (lo mejor acá): una sola sentencia que verifica y actúa a la vez, p. ej. `UPDATE Coupons SET Used = 1 WHERE Code = @code AND Used = 0`, y mirar las **filas afectadas**: si es 1, ganaste el canje; si es 0, ya estaba usado. El motor serializa el update de esa fila para todas las instancias.
2. **Restricción de unicidad**: una tabla `CouponRedemptions` con `UNIQUE(CouponId)` (o `UNIQUE(CouponId, UserId)`). El segundo `INSERT` concurrente falla por la constraint → la base garantiza el "una sola vez".
3. **Concurrencia optimista** (token `rowversion`/`xmin`): EF Core lanza `DbUpdateConcurrencyException` si la fila cambió entre la lectura y el guardado.
4. **Lock pesimista / transacción con bloqueo de fila**: `SELECT ... FOR UPDATE` (o `sp_getapplock` en SQL Server) dentro de una transacción.
5. **Lock distribuido** (Redis Redlock, ZooKeeper/etcd): un lock compartido entre instancias. Sirve, pero agrega una dependencia y es más frágil que apoyarse en la propia base; se usa cuando el recurso no es una sola base.

La idea de fondo: **la exclusión mutua tiene que vivir en el componente que todas las instancias comparten** (la base), no en la memoria de un proceso.

---

## 4. Endpoint corregido

Estrategia: convertir el "verificar y marcar usado" en **una operación atómica de compare-and-set en la base** (`ExecuteUpdateAsync` con `WHERE Code=@code AND !Used`), acreditar solo si ganamos el canje, e **incrementar el saldo de forma atómica** (sin leer-y-escribir en memoria). Todo dentro de una transacción.

```csharp
[Authorize]
[ApiController]
[Route("api/coupons")]
public class CouponsController : ControllerBase
{
    private readonly AppDbContext _db;
    public CouponsController(AppDbContext db) => _db = db;

    [HttpPost("{code}/redeem")]
    public async Task<IActionResult> Redeem(string code)
    {
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier)!;

        // Necesito el monto; lo leo, pero NO decido con esta lectura si el cupón está libre.
        var coupon = await _db.Coupons.SingleOrDefaultAsync(c => c.Code == code);
        if (coupon is null)
            return BadRequest("Cupón inválido o ya usado");

        await using var tx = await _db.Database.BeginTransactionAsync();

        // CHECK + USE ATÓMICOS: marca Used=true SOLO si todavía estaba en false.
        // El motor serializa el UPDATE de la fila -> una única petición obtiene affected == 1,
        // sin importar cuántas instancias ni hilos compitan.
        int won = await _db.Coupons
            .Where(c => c.Code == code && !c.Used)
            .ExecuteUpdateAsync(s => s.SetProperty(c => c.Used, true));

        if (won == 0)
        {
            await tx.RollbackAsync();
            return BadRequest("Cupón inválido o ya usado");   // otra petición lo canjeó primero
        }

        // Incremento atómico del saldo (Balance = Balance + amount en la base, sin race de lost-update).
        await _db.Wallets
            .Where(w => w.UserId == userId)
            .ExecuteUpdateAsync(s => s.SetProperty(w => w.Balance, w => w.Balance + coupon.Amount));

        await tx.CommitAsync();

        var balance = await _db.Wallets
            .Where(w => w.UserId == userId)
            .Select(w => w.Balance)
            .SingleAsync();

        return Ok(new { Balance = balance });
    }
}
```

**Por qué esto cierra la carrera:** el paso que decide el canje es un único `UPDATE ... WHERE Used = 0`. La base garantiza que solo **una** petición cambia la fila de `false` a `true`; todas las demás obtienen `affected = 0` y reciben "ya usado". Como la garantía la impone el motor (recurso compartido), funciona igual con 1 o con 50 instancias. El saldo se suma con un incremento atómico, evitando además la *lost update* de leer-sumar-escribir.

### Alternativas equivalentes

- **Concurrencia optimista (EF):** agregar `[Timestamp] public byte[] RowVersion { get; set; }` a `Coupon`, leer, setear `Used=true`, y manejar `DbUpdateConcurrencyException` → el segundo canje falla.
- **Restricción de unicidad:** tabla `CouponRedemptions(CouponId UNIQUE, UserId, RedeemedAt)`; insertar antes de acreditar; el `INSERT` duplicado viola la constraint y se rechaza.

Ambas dejan la exclusión mutua **en la base**, que es lo que hay que lograr para que resista bajo despliegue multi-instancia.
