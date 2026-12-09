# Módulo II — Objetivo 3: Ejercicio de Defensa .NET #2 — Autorización basada en recursos (`IAuthorizationService`)

## Consigna

Cuando las reglas de acceso son más complejas que "es mío / no es mío", repetir `if`s en cada controlador termina en olvidos (y en IDOR). ASP.NET Core ofrece la autorización basada en recursos para centralizar esa lógica.

Tenés una entidad `Document` compartible entre usuarios. Implementá el `DocumentAuthorizationHandler` con estas reglas:

- El propietario (`OwnerId`) puede Leer, Editar y Eliminar.
- Los usuarios incluidos en `SharedWithUserIds` solo pueden Leer.
- Un usuario con el rol `"Auditor"` puede Leer cualquier documento, pero nunca Editar ni Eliminar.
- Cualquier otro caso: denegado.

**Se pide:**

1. Completar el método `HandleRequirementAsync`.
2. Usar `IAuthorizationService` en los endpoints GET, PUT y DELETE del `DocumentsController` (usá el esqueleto provisto).

- **Formato de entrega:** Enlace al archivo `.md` o `.docx` con el código (o enlace a un repositorio/gist).

### Recursos provistos (esqueleto)

```csharp
public class Document
{
    public int Id { get; set; }
    public string Title { get; set; } = "";
    public string Content { get; set; } = "";
    public string OwnerId { get; set; } = "";
    public List<string> SharedWithUserIds { get; set; } = new();
}

public static class DocumentOperations
{
    public static readonly OperationAuthorizationRequirement Read =
        new() { Name = nameof(Read) };
    public static readonly OperationAuthorizationRequirement Update =
        new() { Name = nameof(Update) };
    public static readonly OperationAuthorizationRequirement Delete =
        new() { Name = nameof(Delete) };
}

public class DocumentAuthorizationHandler
    : AuthorizationHandler<OperationAuthorizationRequirement, Document>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        OperationAuthorizationRequirement requirement,
        Document resource)
    {
        var userId = context.User.FindFirstValue(ClaimTypes.NameIdentifier);

        // TODO: aplicar las reglas del enunciado.
        // Llamar a context.Succeed(requirement) SOLO cuando corresponda.
        // Si no se llama a Succeed, el acceso queda denegado.

        return Task.CompletedTask;
    }
}

// Program.cs
builder.Services.AddScoped<IAuthorizationHandler, DocumentAuthorizationHandler>();

[Authorize]
[ApiController]
[Route("api/[controller]")]
public class DocumentsController : ControllerBase
{
    private readonly AppDbContext _db;
    private readonly IAuthorizationService _authz;

    public DocumentsController(AppDbContext db, IAuthorizationService authz)
    {
        _db = db;
        _authz = authz;
    }

    [HttpGet("{id:int}")]
    public async Task<IActionResult> Get(int id)
    {
        var doc = await _db.Documents.FindAsync(id);
        if (doc is null) return NotFound();

        var result = await _authz.AuthorizeAsync(User, doc, DocumentOperations.Read);
        if (!result.Succeeded) return NotFound();

        return Ok(new { doc.Id, doc.Title, doc.Content });
    }

    // TODO: PUT /api/documents/{id}  -> DocumentOperations.Update
    // TODO: DELETE /api/documents/{id} -> DocumentOperations.Delete
}
```

---

# Resolución: Autorización Basada en Recursos (`IAuthorizationService`)

## ¿Por qué hacemos esto?

Cuando los permisos de un sistema van más allá de un simple *"este registro es mío"*, llenar cada controlador de `if` y validaciones repetidas es una receta para el desastre: tarde o temprano nos olvidamos de un chequeo en algún endpoint y dejamos abierta una vulnerabilidad IDOR.

Con `IAuthorizationService` y un `AuthorizationHandler` personalizado, sacamos toda esa lógica de los controladores y la centralizamos en un solo lugar. De esta forma, si mañana cambia una regla de negocio (por ejemplo, permitir que alguien con quien compartimos un archivo también pueda editarlo), tocamos una sola clase y todo el proyecto queda actualizado.

---

## 1. Implementación de `DocumentAuthorizationHandler`

En este manejador definimos exactamente quién puede hacer qué sobre un documento:

- **El dueño (`OwnerId`):** Tiene vía libre para leer, editar y eliminar.
- **Usuarios invitados (`SharedWithUserIds`):** Solo pueden leer el documento.
- **Rol `"Auditor"`:** Puede leer cualquier documento del sistema, pero jamás modificarlo ni borrarlo.
- **El resto:** Si no cumple ninguna de estas condiciones, no llamamos a `context.Succeed(requirement)` y ASP.NET Core rechaza el acceso automáticamente.

```csharp
using System.Security.Claims;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Authorization.Infrastructure;

public class DocumentAuthorizationHandler
    : AuthorizationHandler<OperationAuthorizationRequirement, Document>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        OperationAuthorizationRequirement requirement,
        Document resource)
    {
        var userId = context.User.FindFirstValue(ClaimTypes.NameIdentifier);
        if (string.IsNullOrEmpty(userId))
        {
            return Task.CompletedTask;
        }

        // 1. El propietario tiene control total (Leer, Editar y Eliminar)
        if (resource.OwnerId == userId)
        {
            if (requirement.Name == DocumentOperations.Read.Name ||
                requirement.Name == DocumentOperations.Update.Name ||
                requirement.Name == DocumentOperations.Delete.Name)
            {
                context.Succeed(requirement);
            }
            return Task.CompletedTask;
        }

        // 2. Para cualquier otro usuario, solo permitimos la operación de Lectura
        if (requirement.Name == DocumentOperations.Read.Name)
        {
            // Pueden leer quienes estén en la lista de compartidos o tengan el rol "Auditor"
            bool isSharedWithUser = resource.SharedWithUserIds.Contains(userId);
            bool isAuditor = context.User.IsInRole("Auditor");

            if (isSharedWithUser || isAuditor)
            {
                context.Succeed(requirement);
            }
        }

        // Cualquier otro caso (intentar editar o borrar sin ser dueño) queda denegado por defecto
        return Task.CompletedTask;
    }
}
```

---

## 2. Controlador `DocumentsController` completo

En el controlador seguimos siempre el mismo patrón limpio y seguro:

1. Buscamos el documento en la base de datos. Si no existe, devolvemos `404 Not Found`.
2. Le pasamos el documento y la operación que queremos hacer (`Read`, `Update` o `Delete`) a `_authz.AuthorizeAsync(...)`.
3. Si la autorización falla, también devolvemos `404 Not Found` para evitar que alguien pueda ir probando IDs y descubriendo qué documentos privados existen en el sistema.

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

[Authorize]
[ApiController]
[Route("api/[controller]")]
public class DocumentsController : ControllerBase
{
    private readonly AppDbContext _db;
    private readonly IAuthorizationService _authz;

    public DocumentsController(AppDbContext db, IAuthorizationService authz)
    {
        _db = db;
        _authz = authz;
    }

    // GET /api/documents/10
    [HttpGet("{id:int}")]
    public async Task<IActionResult> Get(int id)
    {
        var doc = await _db.Documents.FindAsync(id);
        if (doc is null) return NotFound();

        var result = await _authz.AuthorizeAsync(User, doc, DocumentOperations.Read);
        if (!result.Succeeded) return NotFound();

        return Ok(new { doc.Id, doc.Title, doc.Content });
    }

    // PUT /api/documents/10
    [HttpPut("{id:int}")]
    public async Task<IActionResult> Update(int id, [FromBody] UpdateDocumentDto dto)
    {
        var doc = await _db.Documents.FindAsync(id);
        if (doc is null) return NotFound();

        var result = await _authz.AuthorizeAsync(User, doc, DocumentOperations.Update);
        if (!result.Succeeded) return NotFound();

        doc.Title = dto.Title;
        doc.Content = dto.Content;
        await _db.SaveChangesAsync();

        return NoContent();
    }

    // DELETE /api/documents/10
    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Delete(int id)
    {
        var doc = await _db.Documents.FindAsync(id);
        if (doc is null) return NotFound();

        var result = await _authz.AuthorizeAsync(User, doc, DocumentOperations.Delete);
        if (!result.Succeeded) return NotFound();

        _db.Documents.Remove(doc);
        await _db.SaveChangesAsync();

        return NoContent();
    }
}

public record UpdateDocumentDto(string Title, string Content);
```

---

## 3. Detalles a tener en cuenta

- **Registro en `Program.cs`:** Como el handler no depende de `AppDbContext` directamente (recibe el `Document` ya cargado por parámetro), también podrías registrarlo como `AddSingleton` en lugar de `AddScoped` para ahorrar memoria en cada petición, aunque `AddScoped` funciona perfectamente.
- **Comportamiento del Auditor:** Fijate que en el handler primero validamos si es dueño y después si es lectura. Si un usuario tiene el rol `"Auditor"` pero además es el dueño de su propio documento, el primer bloque (`resource.OwnerId == userId`) le permite editarlo y borrarlo normalmente, mientras que sobre los documentos ajenos solo podrá leerlos.
