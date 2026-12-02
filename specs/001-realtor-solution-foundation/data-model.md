# Modelo estructural: Fundación de la solución Realtor

No existen entidades de dominio, base de datos, migraciones, relaciones de negocio ni transiciones de estado en esta iniciativa. Los elementos siguientes describen únicamente la estructura de construcción.

## Solución compartida

| Atributo | Valor o regla |
|---|---|
| Ruta | `app/Realtor.sln` |
| Formato | `.sln`, no `.slnx` como sustituto |
| Contenido | Referencia exactamente los cuatro proyectos iniciales definidos a continuación |
| SDK de construcción | Seleccionado desde `global.json`; debe coincidir con `11.0.100-preview.5.26302.115` |

## Proyectos de aplicación

| Elemento | Ruta del proyecto | Responsabilidad y validación |
|---|---|---|
| `RealtorApi` | `app/backend/src/RealtorApi/RealtorApi.csproj` | ASP.NET Core con Minimal APIs; sin controllers, entidades o features. `Program.cs` solo contiene arranque, middleware y mapeo inicial. |
| `RealtorWeb` | `app/frontend/src/RealtorWeb/RealtorWeb.csproj` | Blazor Web App con Razor Components y representación estática inicial; sin funcionalidades de negocio. Estilos propios centralizados en `wwwroot/app.css`. |

Ambos tienen como destino `net11.0` y forman parte de la misma solución.

## Proyectos de pruebas

| Elemento | Ruta del proyecto | Relación | Restricción |
|---|---|---|---|
| `RealtorApiTests` | `app/backend/tests/RealtorApiTests/RealtorApiTests.csproj` | Referencia `RealtorApi` | MSTest/VSTest; exclusivamente unitarias |
| `RealtorWeb.Tests` | `app/frontend/test/RealtorWeb/RealtorWeb.Tests.csproj` | Referencia `RealtorWeb` | MSTest/VSTest; exclusivamente unitarias |

Ambos tienen como destino `net11.0` y forman parte de la solución. Su existencia o compilación no garantiza la presencia ni la calidad de pruebas.

## Invariantes y ciclo

- `global.json` debe existir antes de crear archivos de la solución y no debe modificarse.
- Los cuatro proyectos deben compilar con el SDK exactamente seleccionado; no se permite añadir soluciones paralelas.
- La preparación, compilación y ejecución de pruebas son actividades de validación, no estados de entidades de dominio.
- Interfaces y exclusiones observables: [contrato de la base](contracts/foundation.md).
