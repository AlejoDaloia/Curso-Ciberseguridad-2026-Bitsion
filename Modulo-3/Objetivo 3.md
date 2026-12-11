# Módulo III — Objetivo 3: Auditoría de implementación 2FA en ASP.NET Core

## Consigna

Un atacante obtuvo las credenciales de un usuario y quiere superar el segundo factor mediante fuerza bruta.

1. Identificá la vulnerabilidad que permite realizar intentos ilimitados.
2. ¿Cuántas combinaciones posibles tiene el OTP?
3. ¿Cuánto tardaría un atacante en probar todas las combinaciones si pudiera realizar 10 solicitudes por segundo?
4. Modificá el código para limitar los intentos fallidos.
5. Proponé protecciones adicionales para evitar ataques automatizados.

- **Formato de entrega:** Enlace al archivo `.md` o `.docx` con el código corregido.

### Código provisto

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Identity;

[ApiController]
[Route("api/auth")]
public class AuthController : ControllerBase
{
    private readonly UserManager<IdentityUser> _userManager;
    private readonly IJwtService _jwtService;
    private readonly IEmailService _emailService;

    public AuthController(
        UserManager<IdentityUser> userManager,
        IJwtService jwtService,
        IEmailService emailService)
    {
        _userManager = userManager;
        _jwtService = jwtService;
        _emailService = emailService;
    }

    [HttpPost("login")]
    public async Task<IActionResult> Login(LoginRequest request)
    {
        var user = await _userManager.FindByEmailAsync(request.Email);

        if (user == null)
            return Unauthorized();

        // Validar contraseña
        var validPassword = await _userManager.CheckPasswordAsync(
            user, request.Password);

        if (!validPassword)
            return Unauthorized();

        // Generar OTP de 4 dígitos
        var otp = Random.Shared.Next(0, 10000).ToString("D4");

        // Guardar OTP
        user.PhoneNumber = otp;
        await _userManager.UpdateAsync(user);

        // Enviar OTP por email
        await _emailService.SendAsync(user.Email!, otp);

        return Ok(new
        {
            message = "Se envió un código de verificación",
            requiresTwoFactor = true
        });
    }

    [HttpPost("verify-otp")]
    public async Task<IActionResult> VerifyOtp(VerifyOtpRequest request)
    {
        var user = await _userManager.FindByEmailAsync(request.Email);

        if (user == null)
            return Unauthorized();

        // Verificar OTP
        if (user.PhoneNumber != request.Code)
            return Unauthorized("Código incorrecto");

        // Generar JWT después del segundo factor
        var token = _jwtService.GenerateToken(user);

        return Ok(new
        {
            access_token = token
        });
    }
}

public class LoginRequest
{
    public string Email { get; set; } = "";
    public string Password { get; set; } = "";
}

public class VerifyOtpRequest
{
    public string Email { get; set; } = "";
    public string Code { get; set; } = "";
}
```

---

# Resolución: Auditoría del 2FA por OTP

## 1. La vulnerabilidad que permite intentos ilimitados

El endpoint `POST /api/auth/verify-otp` **no limita los intentos fallidos**: cada pedido con un código incorrecto devuelve `401` y no deja ninguna marca. Nada cuenta los errores, ni por cuenta, ni por IP, ni por código, y no hay bloqueo, ni retardo, ni *rate limiting*. El atacante puede probar los 10.000 códigos posibles una y otra vez.

Esa es la causa principal, pero el código tiene otras fallas que empeoran el problema y que conviene corregir en la misma pasada:

| # | Falla | Por qué importa |
|---|---|---|
| 1 | **Sin límite de intentos** en `verify-otp` | Permite la fuerza bruta del código. Es la vulnerabilidad pedida. |
| 2 | **El OTP nunca vence** | Una vez generado, sirve para siempre: el atacante no tiene apuro, y lo puede probar durante días. |
| 3 | **El OTP no es de un solo uso** | Tras un acierto, el código sigue valiendo: se puede repetir indefinidamente. |
| 4 | **Código de solo 4 dígitos** | Solo 10.000 combinaciones. |
| 5 | **`Random.Shared` no es criptográfico** | Es un generador pensado para simulaciones. Sus resultados pueden predecirse si se conoce parte de la secuencia. Hay que usar `RandomNumberGenerator`. |
| 6 | **El código se guarda en `PhoneNumber`** | Se pisa el teléfono real de la persona (dato personal), se guarda **en texto claro** en la base y queda sin vencimiento. |
| 7 | **`verify-otp` no depende de haber pasado el login** | Solo recibe el correo. No hay un «desafío» que ate el segundo paso al primero, así que se puede atacar el segundo factor sin haber superado la contraseña si ya hay un código vigente en la base. |
| 8 | **`CheckPasswordAsync` no cuenta los fallos** | No suma intentos fallidos al bloqueo de Identity, así que la contraseña también se puede adivinar sin límite. |
| 9 | **Mensajes distintos** (`"Código incorrecto"` frente a un `401` vacío) | Permite saber si el correo existe en el sistema (enumeración de usuarios). |
| 10 | **Comparación de texto normal** (`!=`) | Teóricamente vulnerable a ataques de tiempo. Se debe usar una comparación de tiempo constante. |
| 11 | **Sin límite de correos** en `login` | Cada login correcto envía un correo: se puede usar para inundar a una persona. |

## 2. ¿Cuántas combinaciones tiene el OTP?

El código tiene **4 dígitos**, cada uno de 0 a 9:

```
10 × 10 × 10 × 10 = 10⁴ = 10.000 combinaciones   (de 0000 a 9999)
```

Es un espacio muy pequeño. A modo de comparación, con 6 dígitos serían 1.000.000 y con 8, 100.000.000.

## 3. ¿Cuánto tarda en probarlas todas a 10 solicitudes por segundo?

```
10.000 combinaciones ÷ 10 solicitudes/s = 1.000 segundos ≈ 16 minutos 40 segundos   (peor caso)
```

El tiempo *esperado* es la mitad, porque el código es uniforme y el atacante lo encuentra en promedio a mitad de camino: **unos 8 minutos y 20 segundos**.

| Tiempo del ataque | Intentos | Probabilidad de acertar (código fijo) |
|---|---|---|
| 1 minuto | 600 | 6 % |
| 5 minutos | 3.000 | 30 % |
| 10 minutos | 6.000 | 60 % |
| 16 min 40 s | 10.000 | 100 % |

Como este OTP **no vence**, el ataque no tiene reloj: si el atacante se interrumpe, retoma donde dejó. Y 10 solicitudes por segundo es una cifra baja: con varias conexiones en paralelo, el tiempo cae a segundos.

**Efecto de los cambios propuestos:**

- Con **6 dígitos** (10⁶ combinaciones), sin ningún otro control, el peor caso sería de 100.000 s ≈ **27 horas y 47 minutos**.
- Con 6 dígitos y **5 intentos por código**, la probabilidad de acertar un código es 5 / 1.000.000 = **0,0005 %**, y el código además vence a los 5 minutos.
- Con el OTP original de 4 dígitos y solo 5 intentos, sería 5 / 10.000 = 0,05 % por código.

## 4. Código corregido

Los cambios principales:

- El segundo factor deja de guardarse en `PhoneNumber`: el servidor guarda un **desafío temporal** (en memoria) con el **hash** del código, su vencimiento y un contador de intentos.
- `login` devuelve un `challengeId` aleatorio y `verify-otp` lo exige, así el segundo paso queda atado al primero.
- **Máximo 5 intentos por desafío**, que se destruye al agotarse, al vencer (5 minutos) o al usarse con éxito (un solo uso).
- Código de **6 dígitos generado con un generador criptográfico**.
- Comparación de **tiempo constante** y mensajes de error **iguales** en todos los casos.
- Los fallos de contraseña y el agotamiento del desafío suman al **bloqueo de cuenta de Identity**.
- Un *rate limiter* en el controlador.

```csharp
using System.Security.Cryptography;
using System.Text;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.RateLimiting;
using Microsoft.Extensions.Caching.Memory;

[ApiController]
[Route("api/auth")]
[EnableRateLimiting("auth")]                       // límite por IP (ver Program.cs más abajo)
public class AuthController : ControllerBase
{
    private const int MaxIntentosPorCodigo = 5;
    private static readonly TimeSpan VigenciaDelCodigo = TimeSpan.FromMinutes(5);

    private readonly UserManager<IdentityUser> _userManager;
    private readonly IJwtService _jwtService;
    private readonly IEmailService _emailService;
    private readonly IMemoryCache _cache;           // en varias instancias: IDistributedCache / Redis

    public AuthController(
        UserManager<IdentityUser> userManager,
        IJwtService jwtService,
        IEmailService emailService,
        IMemoryCache cache)
    {
        _userManager = userManager;
        _jwtService = jwtService;
        _emailService = emailService;
        _cache = cache;
    }

    [HttpPost("login")]
    public async Task<IActionResult> Login(LoginRequest request)
    {
        var user = await _userManager.FindByEmailAsync(request.Email);

        // Misma respuesta para: cuenta inexistente, bloqueada o clave incorrecta
        if (user is null || await _userManager.IsLockedOutAsync(user))
            return Unauthorized();

        if (!await _userManager.CheckPasswordAsync(user, request.Password))
        {
            await _userManager.AccessFailedAsync(user);   // suma al bloqueo de Identity
            return Unauthorized();
        }

        // Código de 6 dígitos con generador criptográfico
        var codigo = RandomNumberGenerator.GetInt32(0, 1_000_000).ToString("D6");
        var desafioId = Convert.ToHexString(RandomNumberGenerator.GetBytes(32));

        // Se guarda solo el hash, con vencimiento; nada va a la base ni a PhoneNumber
        _cache.Set(Clave(desafioId),
                   new Desafio(user.Id, HashDe(desafioId, codigo)),
                   VigenciaDelCodigo);

        await _emailService.SendAsync(user.Email!, codigo);

        return Ok(new
        {
            message = "Se envió un código de verificación",
            requiresTwoFactor = true,
            challengeId = desafioId
        });
    }

    [HttpPost("verify-otp")]
    public async Task<IActionResult> VerifyOtp(VerifyOtpRequest request)
    {
        var clave = Clave(request.ChallengeId);

        if (!_cache.TryGetValue(clave, out Desafio? desafio) || desafio is null)
            return Unauthorized();                          // inexistente o vencido

        // Contador atómico: dos pedidos en paralelo no pueden saltearse el tope
        if (Interlocked.Increment(ref desafio.Intentos) > MaxIntentosPorCodigo)
        {
            _cache.Remove(clave);                           // el código queda inutilizado
            await RegistrarFalloAsync(desafio.UserId);      // suma al bloqueo de la cuenta
            return Unauthorized();
        }

        var coincide = CryptographicOperations.FixedTimeEquals(
            desafio.Hash, HashDe(request.ChallengeId, request.Code));

        if (!coincide)
            return Unauthorized();                          // mismo mensaje que cualquier otro fallo

        // Éxito: un solo uso
        _cache.Remove(clave);

        var user = await _userManager.FindByIdAsync(desafio.UserId);
        if (user is null || await _userManager.IsLockedOutAsync(user))
            return Unauthorized();

        await _userManager.ResetAccessFailedCountAsync(user);

        return Ok(new { access_token = _jwtService.GenerateToken(user) });
    }

    private async Task RegistrarFalloAsync(string userId)
    {
        var user = await _userManager.FindByIdAsync(userId);
        if (user is not null) await _userManager.AccessFailedAsync(user);
    }

    private static string Clave(string desafioId) => $"2fa:{desafioId}";

    private static byte[] HashDe(string desafioId, string codigo) =>
        SHA256.HashData(Encoding.UTF8.GetBytes($"{desafioId}:{codigo}"));

    private sealed class Desafio(string userId, byte[] hash)
    {
        public string UserId { get; } = userId;
        public byte[] Hash { get; } = hash;
        public int Intentos;                                // se incrementa con Interlocked
    }
}

public class LoginRequest
{
    public string Email { get; set; } = "";
    public string Password { get; set; } = "";
}

public class VerifyOtpRequest
{
    public string ChallengeId { get; set; } = "";
    public string Code { get; set; } = "";
}
```

Configuración necesaria en `Program.cs`:

```csharp
builder.Services.AddMemoryCache();

// Bloqueo de cuenta de Identity: 5 fallos y 15 minutos
builder.Services.Configure<IdentityOptions>(o =>
{
    o.Lockout.AllowedForNewUsers = true;
    o.Lockout.MaxFailedAccessAttempts = 5;
    o.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(15);
});

// Límite de pedidos por IP en los endpoints de autenticación
builder.Services.AddRateLimiter(o =>
{
    o.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    o.AddPolicy("auth", ctx => RateLimitPartition.GetFixedWindowLimiter(
        ctx.Connection.RemoteIpAddress?.ToString() ?? "desconocida",
        _ => new FixedWindowRateLimiterOptions
        {
            PermitLimit = 10,
            Window = TimeSpan.FromMinutes(1),
            QueueLimit = 0
        }));
});

app.UseRateLimiter();
```

**Qué logra cada cambio frente a la lista del punto 1:**

| Falla | Corrección |
|---|---|
| 1. Sin límite de intentos | 5 intentos por desafío, contador atómico y bloqueo de cuenta al agotarlo |
| 2. No vence | Vence a los 5 minutos |
| 3. Varios usos | Se elimina al usarse |
| 4 y 5. 4 dígitos y `Random.Shared` | 6 dígitos con `RandomNumberGenerator` |
| 6. Se guarda en `PhoneNumber` | No se guarda en la base: queda solo el hash, en un desafío temporal |
| 7. No hay vínculo con el login | `challengeId` aleatorio: solo se puede verificar un código si antes se superó la contraseña |
| 8. Contraseña sin contar fallos | `AccessFailedAsync` y `IsLockedOutAsync` |
| 9. Mensajes distintos | `Unauthorized()` sin texto en todos los casos |
| 10. Comparación normal | `CryptographicOperations.FixedTimeEquals` |
| 11. Correos sin límite | Límite por IP; conviene sumar un tope de códigos por cuenta (ver el punto 5) |

**Limitaciones del código corregido** (para no darlo por perfecto):

- El desafío vive en memoria de un solo proceso: con varias instancias de la API hay que moverlo a una caché compartida (Redis).
- Un atacante con la contraseña correcta puede pedir muchos desafíos nuevos (cada uno con 5 intentos). Lo frenan el límite por IP y el tope de códigos por cuenta del punto siguiente.
- El tope de intentos puede usarse para **bloquear la cuenta de otra persona** (denegación de servicio): es el equilibrio que se discute en el Objetivo 2 de este módulo.

## 5. Protecciones adicionales contra ataques automatizados

1. **Tope de códigos por cuenta:** por ejemplo, máximo 5 códigos emitidos en 15 minutos por persona. Así, aunque haya intentos por código, el total de adivinanzas por cuenta es acotado.
2. **Límites en capas:** por IP, por cuenta y global, con respuesta `429` y cabecera `Retry-After`. Los límites por IP solos no alcanzan si el ataque viene de muchas IP; por eso conviene vigilar también la **tasa global de fallos** y activar un modo defensivo.
3. **CAPTCHA adaptativo** en el login y en la verificación, después de los primeros fallos o cuando salta una alerta (no en cada intento, para no molestar).
4. **Retardo progresivo** (cada fallo agrega espera antes de responder).
5. **Mejor segundo factor:** preferir una aplicación de autenticación con **TOTP** (Google/Microsoft Authenticator) o claves **FIDO2/passkeys** antes que un código por correo, porque el correo es un canal más débil y se puede interceptar. Ofrecer **códigos de respaldo** de un solo uso.
6. **Notificar a la persona** por correo cuando hay intentos fallidos de segundo factor o cuando se bloquea su cuenta.
7. **Registrar y alertar:** cada intento (resultado, hora, IP, `User-Agent`, identificador de la cuenta), sin guardar nunca el código. Alertas sobre muchos fallos, muchas IP contra una cuenta o una misma IP contra muchas cuentas.
8. **Duración corta del paso intermedio:** no emitir ningún JWT hasta completar el segundo factor, y si se emite una credencial intermedia, que no sirva para nada más y venza en minutos.
9. **Atar el desafío al dispositivo o sesión** que inició el login (por ejemplo, con una cookie o un identificador del navegador), para que el código no pueda ser probado desde otra máquina distinta.
10. **Fortalecer el primer factor:** contraseñas largas, verificación contra claves filtradas y bloqueo de cuenta, porque el segundo factor solo se atacó porque la contraseña ya estaba comprometida.
11. **Revisar el canal:** el servicio que envía los correos debe tener su propio límite y no incluir el código en el asunto ni en notificaciones visibles en pantalla bloqueada.
