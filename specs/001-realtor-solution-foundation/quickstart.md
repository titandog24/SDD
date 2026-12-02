# Guía de validación: Fundación de la solución Realtor

Esta guía se ejecuta **después** de completar las fases de tareas e implementación, desde PowerShell en la raíz del repositorio. Los proyectos todavía no existen por efecto de este plan.

## Requisitos

- `global.json` presente y sin modificar.
- SDK `11.0.100-preview.5.26302.115` instalado, con acceso a los paquetes necesarios para restaurar los proyectos.
- Los cuatro proyectos y referencias descritos en [data-model.md](data-model.md) ya implementados.

## 1. Comprobar el SDK y las rutas

```powershell
Set-Location C:\SDD
if (-not (Test-Path -LiteralPath 'global.json')) { throw 'Falta global.json; detener la validación.' }
$sdkEsperado = (Get-Content -LiteralPath 'global.json' -Raw | ConvertFrom-Json).sdk.version
if ($sdkEsperado -ne '11.0.100-preview.5.26302.115') { throw 'global.json no contiene el SDK esperado.' }
$sdkActivo = dotnet --version
if ($LASTEXITCODE -ne 0 -or $sdkActivo -ne $sdkEsperado) { throw 'El SDK seleccionado no coincide con global.json.' }
$rutas = @(
  'app/Realtor.sln',
  'app/backend/src/RealtorApi/RealtorApi.csproj',
  'app/backend/tests/RealtorApiTests/RealtorApiTests.csproj',
  'app/frontend/src/RealtorWeb/RealtorWeb.csproj',
  'app/frontend/test/RealtorWeb/RealtorWeb.Tests.csproj'
)
foreach ($ruta in $rutas) { if (-not (Test-Path -LiteralPath $ruta)) { throw "Falta: $ruta" } }
dotnet sln app/Realtor.sln list
if ($LASTEXITCODE -ne 0) { throw 'No se pudo listar la solución.' }
```

**Resultado esperado**: SDK exacto seleccionado y listado con los cuatro proyectos de [data-model.md](data-model.md), sin solución paralela. Si falta `global.json` o el SDK no coincide, detenerse sin cambiar el archivo ni crear la solución.

## 2. Restaurar y compilar

```powershell
dotnet restore app/Realtor.sln
if ($LASTEXITCODE -ne 0) { throw 'Falló la restauración.' }
dotnet build app/Realtor.sln --no-restore
if ($LASTEXITCODE -ne 0) { throw 'Falló la compilación.' }
```

**Resultado esperado**: restauración y compilación correctas de los cuatro proyectos. Ejecutar también desde un checkout limpio con los mismos requisitos; un fallo de restauración no es un fallo de prueba.

## 3. Ejecutar pruebas unitarias

Con los proyectos MSTest/VSTest previstos y sin un ejecutor distinto seleccionado en el entorno:

```powershell
$ejecutorAnterior = $env:DOTNET_TEST_RUNNER
try {
  Remove-Item Env:DOTNET_TEST_RUNNER -ErrorAction SilentlyContinue
  dotnet test app/backend/tests/RealtorApiTests/RealtorApiTests.csproj
  if ($LASTEXITCODE -ne 0) { throw 'Fallaron las pruebas del backend.' }
  dotnet test app/frontend/test/RealtorWeb/RealtorWeb.Tests.csproj
  if ($LASTEXITCODE -ne 0) { throw 'Fallaron las pruebas del frontend.' }
} finally {
  if ($null -eq $ejecutorAnterior) { Remove-Item Env:DOTNET_TEST_RUNNER -ErrorAction SilentlyContinue }
  else { $env:DOTNET_TEST_RUNNER = $ejecutorAnterior }
}
```

**Resultado esperado**: ambos comandos terminan correctamente; registrar los números de pruebas ejecutadas, aprobadas, fallidas y omitidas. Cero pruebas no demuestra comportamiento y debe informarse como tal. No añadir pruebas de integración para completar esta comprobación.

## 4. Inspección de alcance

- Revisar los proyectos, las referencias y ambos archivos `Program.cs`: solo configuración base, middleware y mapeo inicial; ningún controller, entidad de dominio, lógica ni feature de negocio.
- Comprobar Blazor Web App con Razor Components, estilos propios centralizados en `wwwroot/app.css` y ausencia de frameworks CSS.
- Comparar las superficies visibles con [contracts/foundation.md](contracts/foundation.md); no se exige ninguna ruta HTTP concreta.
- Verificar que `global.json` no haya cambiado y que no exista otra solución. La inspección y la compilación no reemplazan la ejecución de pruebas con casos reales.
