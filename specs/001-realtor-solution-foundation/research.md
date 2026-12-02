# Investigación: Fundación de la solución Realtor

Las decisiones son específicas de esta base y no establecen requisitos no descritos para funcionalidades futuras. No quedan aclaraciones estructurales bloqueantes.

## Selección del SDK y formato de solución

- **Decisión**: comprobar `global.json` y que `dotnet --version` devuelva exactamente `11.0.100-preview.5.26302.115`; usar `net11.0` y solicitar explícitamente el formato `sln`.
- **Fundamento**: el archivo raíz fija esa versión. En esta máquina `dotnet --list-sdks` y `dotnet --version` confirmaron su instalación y selección. La ayuda del SDK seleccionado para `dotnet new sln` muestra `--format <sln|slnx>`; las ayudas de `web`, `blazor` y `mstest` muestran `net11.0`.
- **Alternativas consideradas**: aceptar otra versión o modificar `global.json` incumple RF-002; depender del formato predeterminado puede producir `.slnx` en lugar de la ruta exigida.

## Backend mínimo

- **Decisión**: partir de `dotnet new web` y mantener únicamente arranque, middleware y mapeo inicial sin funcionalidades de negocio. Inspeccionar y eliminar cualquier contenido de plantilla ajeno al alcance. No se promete una ruta, método ni respuesta de negocio.
- **Fundamento**: la documentación oficial identifica `web` como plantilla ASP.NET Core vacía; reduce código de ejemplo y evita controllers. El registro estructurado base se conserva.
- **Alternativas consideradas**: `webapi` también admite Minimal APIs, pero puede introducir ejemplos o configuración adicionales que exigirían revisión; MVC y controllers contradicen la constitución.

## Frontend mínimo

- **Decisión**: usar la plantilla `blazor` con `--empty --interactivity None` y revisar sus archivos; conservar solo el esqueleto Razor necesario. Centralizar los estilos propios en `wwwroot/app.css` y retirar estilos de ejemplo o frameworks CSS. No introducir flujos de negocio.
- **Fundamento**: la ayuda del SDK seleccionado confirma que `--empty` omite páginas de ejemplo y estilos y que `None` usa representación estática de servidor. Es suficiente para una base sin interacción solicitada y evita añadir un proyecto cliente.
- **Alternativas consideradas**: `Server`, `WebAssembly` o `Auto` añaden capacidades de interacción no exigidas ahora; no se prohíbe decidirlas en una iniciativa posterior.

## Proyectos de pruebas

- **Decisión**: crear dos proyectos de pruebas unitarias MSTest con `--test-runner VSTest`, uno por aplicación y con referencia al proyecto correspondiente. No se introducen pruebas de integración ni muestras de negocio.
- **Fundamento**: la ayuda de `mstest` del SDK seleccionado ofrece `net11.0` y el ejecutor `VSTest`; `global.json` no selecciona otro ejecutor. La documentación oficial establece VSTest como predeterminado si no hay selección ni variable de entorno que lo sobrescriba.
- **Alternativas consideradas**: xUnit y NUnit son opciones viables, pero MSTest permite seleccionar explícitamente el ejecutor en la plantilla inspeccionada; Microsoft Testing Platform no es necesaria para esta base. No se impone el marco de pruebas a iniciativas ajenas.
- **Límite de evidencia**: la ayuda no prueba que la restauración, compilación o ejecución de los paquetes de la plantilla funcione con esta versión preliminar; debe comprobarse después. Los proyectos pueden existir sin pruebas significativas y un resultado de cero pruebas no demuestra comportamiento.

## Integraciones y contratos

- **Decisión**: no incorporar persistencia, clientes HTTP, validación de negocio ni íconos sin una necesidad especificada. Mantener el contrato de base en [contracts/foundation.md](contracts/foundation.md) para los límites visibles de API y frontend, sin inventar endpoints o comportamientos.
- **Fundamento**: la constitución determina EF Core/Npgsql/PostgreSQL, Refit/IHttpClientFactory, FluentValidation/ProblemDetails y Lucide cuando sean pertinentes; la especificación excluye features y entidades.
- **Alternativas consideradas**: integrar servicios sin uso o generar una API de ejemplo incrementaría el alcance sin un requisito. Posponer la configuración no supone sustituir el stack obligatorio.

## Fuentes y alcance de verificación

- [Plantillas del SDK de .NET](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-new-sdk-templates): catálogo, formatos y opciones documentadas. La documentación general puede describir una versión posterior al SDK preliminar fijado.
- [Comando dotnet test](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-test): selección de VSTest y posible sobrescritura por `DOTNET_TEST_RUNNER`.
- [Selección de SDK mediante global.json](https://learn.microsoft.com/en-us/dotnet/core/tools/global-json): selección de versiones y reglas de resolución.
- Verificación local de solo lectura: `dotnet --list-sdks`, `dotnet --version` y ayudas de `sln`, `web`, `blazor` y `mstest`. No se generaron proyectos ni se restauraron paquetes.
