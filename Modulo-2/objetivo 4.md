# Módulo II — Objetivo 4: Ejercicio de Defensa .NET #4 — Probar la defensa con tests de integración

## Consigna

Seleccionar un proyecto desarrollado por Bitsion e implementar, como mínimo, un caso de prueba automatizado que permita verificar que los recursos de la aplicación estén protegidos frente a vulnerabilidades IDOR (Insecure Direct Object Reference).

El test deberá comprobar que un usuario autenticado no pueda acceder, consultar, modificar o eliminar recursos que pertenecen a otro usuario, cuando no cuenta con los permisos correspondientes.

Adjuntar un enlace a un documento con el código fuente del test y una captura de pantalla con su ejecución.

---

# Resolución

## El proyecto

Usé el Programa de Gestión y Seguimiento de OKR de Bitsion: una API en ASP.NET Core con EF Core, SQL Server y JWT, y un front en React. El proyecto ya tenía tests de integración (xUnit con `WebApplicationFactory`) que corren contra un SQL Server real, así que sumé el test nuevo a esa misma suite.

## Cómo se ve un IDOR en este sistema

Acá los datos no pertenecen a un usuario sino a un **área** de la empresa. Cada Responsable de área lleva su `areaId` en el token, cada indicador tiene su propio `AreaId`, y la API compara los dos antes de dejar pasar el pedido.

El ataque que pruebo es el clásico: un Responsable del área A consigue (o adivina) el id de un indicador del área B y lo usa en la URL, por ejemplo `/api/indicadores/{id}`.

Lo que tiene que pasar es siempre lo mismo: la API responde **403** con el código `OKR_FUERA_DE_AREA`. Y tiene que responder igual si el id no existe, así nadie puede averiguar qué ids son reales. Como el sistema no borra datos de verdad, «eliminar» es archivar.

## El test

Armé 8 casos. En todos el atacante es un Responsable del área A y el recurso es un indicador del área B:

- **Consultar:** pedir la ficha y el historial de un indicador ajeno → 403.
- **Modificar:** intentar cambiarle el nombre y la meta → 403, y además miro la base para confirmar que no cambió nada.
- **Eliminar (archivar):** intentar archivarlo → 403, y confirmo en la base que sigue activo.
- **Id inexistente:** tiene que dar exactamente lo mismo que un id ajeno.
- **Control positivo:** sobre su propio indicador, el mismo usuario sí puede consultar y archivar. Sirve para asegurarme de que el 403 viene de la defensa y no de un error mío al armar el pedido.
- **Sin token:** → 401.

Los tokens los emito directamente con el servicio real del proyecto, sin pasar por el login.

### Código fuente

```csharp
using System.Net;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Okr.Api.Autorizacion;
using Okr.Api.Tests.Soporte;
using Okr.Domain.Enums;
using Okr.Infrastructure.Persistencia;

namespace Okr.Api.Tests.Permisos;

/// <summary>
/// Defensa contra IDOR (referencia directa e insegura a objetos) en indicadores. El ataque que se simula:
/// un ResponsableArea del área A conoce (o adivina) el id de un indicador del área B y lo usa en la ruta
/// para consultarlo, modificarlo o «eliminarlo» (archivarlo: no hay borrado físico). La propiedad es por área:
/// el claim <c>areaId</c> del token se compara con el <c>AreaId</c> del recurso. Cada intento ajeno tiene que
/// dar 403 <c>OKR_FUERA_DE_AREA</c> y, en las escrituras, la base tiene que quedar intacta.
/// </summary>
public sealed class IdorEnIndicadoresTests : IClassFixture<EscenarioDePermisos>
{
    private const string FilaCualquiera = "AAAAAAAAB9E=";

    private readonly EscenarioDePermisos _escenario;

    public IdorEnIndicadoresTests(EscenarioDePermisos escenario) => _escenario = escenario;

    // ---- CONSULTAR

    [Theory]
    [InlineData("")]
    [InlineData("/historial")]
    public async Task ResponsableDeA_ConsultandoIndicadorDeB_RecibeProhibidoFueraDeArea(string sufijo)
    {
        // Arrange: el atacante es del área A y apunta al id de un indicador del área B.
        var token = await _escenario.TokenDeResponsableAsync(_escenario.AreaA);
        var ajeno = await _escenario.CrearRecursosDeIndicadorAsync(_escenario.AreaB);
        var cliente = _escenario.Fabrica.CreateClient();

        // Act
        var respuesta = await cliente.GetConTokenAsync($"/api/indicadores/{ajeno.IndicadorId}{sufijo}", token);

        // Assert
        Assert.Equal(HttpStatusCode.Forbidden, respuesta.StatusCode);
        Assert.Equal(CodigosDeErrorDeAutorizacion.FueraDeArea, await respuesta.LeerCodigoDeErrorAsync());
    }

    // ---- MODIFICAR

    [Fact]
    public async Task ResponsableDeA_EditandoIndicadorDeB_RecibeProhibidoYLaBaseNoCambia()
    {
        // Arrange: cuerpo válido que cambia un campo observable (el nombre).
        var token = await _escenario.TokenDeResponsableAsync(_escenario.AreaA);
        var ajeno = await _escenario.CrearRecursosDeIndicadorAsync(_escenario.AreaB);
        var antes = await LeerIndicadorAsync(ajeno.IndicadorId);
        var cliente = _escenario.Fabrica.CreateClient();
        var cuerpo = new
        {
            nombre = $"Pisado por el atacante {Guid.NewGuid():N}",
            procesoDeAreaId = ajeno.ProcesoId,
            frecuencia = "Mensual",
            meta = "Meta manipulada",
            versionFila = FilaCualquiera,
        };

        // Act
        var respuesta = await cliente.PutConTokenAsync($"/api/indicadores/{ajeno.IndicadorId}", token, cuerpo);

        // Assert: 403 y la fila sigue exactamente igual en la base.
        Assert.Equal(HttpStatusCode.Forbidden, respuesta.StatusCode);
        Assert.Equal(CodigosDeErrorDeAutorizacion.FueraDeArea, await respuesta.LeerCodigoDeErrorAsync());

        var despues = await LeerIndicadorAsync(ajeno.IndicadorId);
        Assert.Equal(antes.Nombre, despues.Nombre);
        Assert.Equal(antes.Meta, despues.Meta);
        Assert.Equal(antes.AreaId, despues.AreaId);
        Assert.Equal(antes.EstadoRegistro, despues.EstadoRegistro);
    }

    // ---- ELIMINAR (archivar)

    [Fact]
    public async Task ResponsableDeA_ArchivandoIndicadorDeB_RecibeProhibidoYSigueActivo()
    {
        // Arrange
        var token = await _escenario.TokenDeResponsableAsync(_escenario.AreaA);
        var ajeno = await _escenario.CrearRecursosDeIndicadorAsync(_escenario.AreaB);
        var cliente = _escenario.Fabrica.CreateClient();

        // Act
        var respuesta = await cliente.PostConTokenAsync($"/api/indicadores/{ajeno.IndicadorId}/archivar", token, new { });

        // Assert
        Assert.Equal(HttpStatusCode.Forbidden, respuesta.StatusCode);
        Assert.Equal(CodigosDeErrorDeAutorizacion.FueraDeArea, await respuesta.LeerCodigoDeErrorAsync());
        Assert.Equal(EstadoRegistro.Activo, (await LeerIndicadorAsync(ajeno.IndicadorId)).EstadoRegistro);
    }

    // ---- CONTROL POSITIVO

    [Fact]
    public async Task ResponsableDeA_SobreSuPropioIndicador_PuedeConsultarSuHistorial()
    {
        // Arrange: mismo token, mismo armado, pero el recurso es de su área.
        var token = await _escenario.TokenDeResponsableAsync(_escenario.AreaA);
        var propio = await _escenario.CrearRecursosDeIndicadorAsync(_escenario.AreaA);
        var cliente = _escenario.Fabrica.CreateClient();

        // Act
        var historial = await cliente.GetConTokenAsync($"/api/indicadores/{propio.IndicadorId}/historial", token);

        // Assert: el 403 de los otros tests viene del chequeo de área, no de un mal armado.
        // (Se usa el historial y no la ficha: la ficha exige un período de carga vigente, ajeno a este test.)
        Assert.Equal(HttpStatusCode.OK, historial.StatusCode);
    }

    [Fact]
    public async Task ResponsableDeA_ArchivandoSuPropioIndicador_PuedeYQuedaArchivado()
    {
        // Arrange
        var token = await _escenario.TokenDeResponsableAsync(_escenario.AreaA);
        var propio = await _escenario.CrearRecursosDeIndicadorAsync(_escenario.AreaA);
        var cliente = _escenario.Fabrica.CreateClient();

        // Act
        var respuesta = await cliente.PostConTokenAsync($"/api/indicadores/{propio.IndicadorId}/archivar", token, new { });

        // Assert: la misma operación sobre un recurso propio sí se permite.
        Assert.Equal(HttpStatusCode.NoContent, respuesta.StatusCode);
        Assert.Equal(EstadoRegistro.Archivado, (await LeerIndicadorAsync(propio.IndicadorId)).EstadoRegistro);
    }

    // ---- SIN ORÁCULO DE EXISTENCIA

    [Fact]
    public async Task ResponsableDeA_IdInexistente_DaLoMismoQueUnIndicadorAjeno()
    {
        // Arrange: si el estado o el código difirieran, el atacante podría enumerar ids existentes.
        var token = await _escenario.TokenDeResponsableAsync(_escenario.AreaA);
        var ajeno = await _escenario.CrearRecursosDeIndicadorAsync(_escenario.AreaB);
        var cliente = _escenario.Fabrica.CreateClient();

        // Act
        var contraAjeno = await cliente.GetConTokenAsync($"/api/indicadores/{ajeno.IndicadorId}", token);
        var contraInexistente = await cliente.GetConTokenAsync($"/api/indicadores/{Guid.NewGuid()}", token);

        // Assert
        Assert.Equal(HttpStatusCode.Forbidden, contraAjeno.StatusCode);
        Assert.Equal(contraAjeno.StatusCode, contraInexistente.StatusCode);
        var codigoAjeno = await contraAjeno.LeerCodigoDeErrorAsync();
        var codigoInexistente = await contraInexistente.LeerCodigoDeErrorAsync();
        Assert.Equal(codigoAjeno, codigoInexistente);
        Assert.Equal(CodigosDeErrorDeAutorizacion.FueraDeArea, codigoInexistente);
    }

    // ---- SIN TOKEN

    [Fact]
    public async Task SinToken_ConsultandoIndicador_RecibeNoAutorizado()
    {
        // Arrange
        var ajeno = await _escenario.CrearRecursosDeIndicadorAsync(_escenario.AreaB);
        var cliente = _escenario.Fabrica.CreateClient();

        // Act
        var respuesta = await cliente.GetAsync($"/api/indicadores/{ajeno.IndicadorId}");

        // Assert
        Assert.Equal(HttpStatusCode.Unauthorized, respuesta.StatusCode);
    }

    private async Task<(string Nombre, string? Meta, Guid? AreaId, EstadoRegistro EstadoRegistro)> LeerIndicadorAsync(Guid id)
    {
        using var alcance = _escenario.Fabrica.Services.CreateScope();
        var contexto = alcance.ServiceProvider.GetRequiredService<OkrDbContext>();
        var fila = await contexto.Indicadores.AsNoTracking().IgnoreQueryFilters().SingleAsync(i => i.Id == id);
        return (fila.Nombre, fila.Meta, fila.AreaId, fila.EstadoRegistro);
    }
}
```

## Cómo ejecutarlo

Hace falta .NET 10 y un SQL Server accesible (LocalDB o Docker), indicado en la variable de entorno `OKR_TEST_DB`. El test crea su propia base descartable y la borra al terminar.

```powershell
dotnet test tests/Okr.Api.Tests --filter "FullyQualifiedName~IdorEnIndicadoresTests" --logger "console;verbosity=normal"
```

## Resultado

Pasaron los **8 casos** (8 de 8). La corrida tarda entre 30 y 50 segundos, porque incluye crear y migrar la base descartable.

![Captura de pantalla test objetivo 4](Captura%20de%20pantalla%20test%20objetivo%204.png)

## ¿Y si alguien rompe la protección?

Un test que nunca falló no demuestra mucho, así que lo comprobé: rompí la defensa a propósito, en una copia descartable, para ver si el test se daba cuenta. Hice que la comparación entre el área del token y el área del recurso diera siempre «coincide»:

```diff
 internal static bool CoincideConElAreaDelToken(ClaimsPrincipal usuario, RecursoDeIndicador recurso) =>
+        true ||
         recurso.AreaId is Guid areaDelRecurso &&
         areaDelRecurso != Guid.Empty &&
```

Con ese defecto fallaron **5 de los 8 casos**:

- El historial de un indicador ajeno se pudo leer (200 en vez de 403).
- Archivar un indicador ajeno funcionó (204).
- Modificarlo dejó de frenarse en la autorización (409 en vez de 403).
- La ficha y el id inexistente dieron 404 en vez de 403, así que ya se podía distinguir qué ids existen.

Los 3 casos que siguieron en verde son los de control (lo propio y sin token), que no dependen de esa comparación, como corresponde. Después revertí el cambio, confirmé que no quedó ninguna modificación en el código y el test volvió a dar 8 de 8.

## Alcance

Este test cubre los **indicadores**, el recurso central del sistema, con las tres operaciones de la consigna. El proyecto ya tenía otras pruebas de permisos (una matriz que recorre todas las acciones de la API con cada rol, entre otras) que no toqué. Lo que suma este test es una prueba explícita de IDOR que además mira la base para confirmar que no se modificó nada. No probé los listados ni cada tipo de recurso por separado.
