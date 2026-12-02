# Tareas: Fundación de la solución Realtor

**Entrada**: Documentos de diseño en `specs/001-realtor-solution-foundation/`

**Prerequisitos**: `plan.md` y `spec.md`; decisiones complementarias en `research.md`, `data-model.md`, `contracts/foundation.md` y `quickstart.md`.

**Pruebas**: La especificación no solicita escribir pruebas; no se incluyen tareas para crear pruebas. La compilación e inspección indicadas son verificaciones de aceptación, no pruebas nuevas.

**Organización**: Tareas agrupadas por historia de usuario y ordenadas por prioridad.

## Fase 1: Preparación

**Propósito**: Comprobar el SDK fijado antes de crear archivos de la solución.

- [X] T001 Verificar que `global.json` existe, que su versión es `11.0.100-preview.5.26302.115` y que `dotnet --version` devuelve exactamente esa versión; si falta el archivo o no coincide, detenerse sin crear archivos bajo `app/` y sin modificar `global.json`.

---

## Fase 2: Fundamentos

**Propósito**: Completar los prerrequisitos compartidos que bloquean las historias.

T001 es el único prerrequisito compartido. No se añaden paquetes, configuración global, bases de datos ni infraestructura sin un requisito aprobado.

---

## Fase 3: Historia de usuario 1 — Preparar la solución compartida (Prioridad: P1) 🎯 MVP

**Objetivo**: Crear la solución Realtor canónica y los cuatro proyectos iniciales compilables con sus referencias, para que esta historia entregue por sí sola la base compartida indicada en la especificación.

**Criterio de aceptación independiente**: Desde un checkout limpio con el SDK verificado, confirmar `app/Realtor.sln` y los cuatro proyectos en las rutas especificadas, comprobar que la solución incluye exactamente esos proyectos y ejecutar restauración y compilación correctas de la solución.

- [X] T002 [US1] Crear la solución en formato `.sln` mediante `dotnet new sln --format sln --name Realtor --output app`, generando `app/Realtor.sln` y no `app/Realtor.slnx`.
- [X] T003 [P] [US1] Crear el proyecto inicial de backend `app/backend/src/RealtorApi/RealtorApi.csproj` desde `dotnet new web --name RealtorApi --output app/backend/src/RealtorApi --framework net11.0`.
- [X] T004 [P] [US1] Crear el proyecto de pruebas backend `app/backend/tests/RealtorApiTests/RealtorApiTests.csproj` con `dotnet new mstest --name RealtorApiTests --output app/backend/tests/RealtorApiTests --framework net11.0 --test-runner VSTest`.
- [X] T005 [P] [US1] Crear el proyecto inicial de frontend `app/frontend/src/RealtorWeb/RealtorWeb.csproj` desde `dotnet new blazor --empty --interactivity None --name RealtorWeb --output app/frontend/src/RealtorWeb --framework net11.0`.
- [X] T006 [P] [US1] Crear el proyecto de pruebas frontend `app/frontend/test/RealtorWeb/RealtorWeb.Tests.csproj` con `dotnet new mstest --name RealtorWeb.Tests --output app/frontend/test/RealtorWeb --framework net11.0 --test-runner VSTest`.
- [X] T007 [P] [US1] Añadir a `app/backend/tests/RealtorApiTests/RealtorApiTests.csproj` una referencia a `app/backend/src/RealtorApi/RealtorApi.csproj` y eliminar únicamente `app/backend/tests/RealtorApiTests/UnitTest1.cs` si la plantilla lo generó, sin crear pruebas nuevas.
- [X] T008 [P] [US1] Añadir a `app/frontend/test/RealtorWeb/RealtorWeb.Tests.csproj` una referencia a `app/frontend/src/RealtorWeb/RealtorWeb.csproj` y eliminar únicamente `app/frontend/test/RealtorWeb/UnitTest1.cs` si la plantilla lo generó, sin crear pruebas nuevas.
- [X] T009 [US1] Añadir `app/backend/src/RealtorApi/RealtorApi.csproj`, `app/backend/tests/RealtorApiTests/RealtorApiTests.csproj`, `app/frontend/src/RealtorWeb/RealtorWeb.csproj` y `app/frontend/test/RealtorWeb/RealtorWeb.Tests.csproj` a `app/Realtor.sln` mediante `dotnet sln app/Realtor.sln add`.
- [X] T010 [US1] Restaurar y compilar `app/Realtor.sln` con el SDK verificado; confirmar con `dotnet sln app/Realtor.sln list` que aparecen exactamente los cuatro proyectos.

**Punto de control**: La solución única y sus cuatro proyectos iniciales, con referencias correspondientes, compilan desde un checkout limpio.

---

## Fase 4: Historia de usuario 2 — Establecer la base del backend (Prioridad: P2)

**Objetivo**: Dejar el arranque backend limitado a Minimal APIs sin controladores ni contenido de negocio.

**Criterio de aceptación independiente**: Inspeccionar `app/backend/src/RealtorApi/Program.cs` y confirmar que solo contiene arranque, middleware y mapeo inicial, sin rutas de ejemplo ni lógica de negocio; confirmar que no hay controllers, entidades, features ni bases de datos. Compilar la API y su proyecto de pruebas.

- [X] T011 [US2] Limitar `app/backend/src/RealtorApi/Program.cs` al arranque y la canalización mínima de ASP.NET Core; quitar la respuesta o ruta de ejemplo de la plantilla y no añadir controllers, entidades, endpoints de negocio ni lógica de negocio.
- [X] T012 [US2] Compilar `app/backend/src/RealtorApi/RealtorApi.csproj` y `app/backend/tests/RealtorApiTests/RealtorApiTests.csproj` con el SDK verificado, resolviendo errores de configuración sin ampliar el alcance.

**Punto de control**: El backend y su proyecto MSTest/VSTest compilan por separado y el arranque no contiene lógica de negocio.

---

## Fase 5: Historia de usuario 3 — Establecer la base del frontend (Prioridad: P2)

**Objetivo**: Dejar el frontend como Blazor Web App con Razor Components y estilos propios centralizados, sin muestras funcionales ni frameworks CSS.

**Criterio de aceptación independiente**: Inspeccionar `app/frontend/src/RealtorWeb/RealtorWeb.csproj` y confirmar que es una Blazor Web App con Razor Components y sin interactividad seleccionada; verificar que `app/frontend/src/RealtorWeb/wwwroot/app.css` centraliza los estilos propios y no importa un framework CSS. Compilar el proyecto web y `app/frontend/test/RealtorWeb/RealtorWeb.Tests.csproj`.

- [X] T013 [US3] Revisar `app/frontend/src/RealtorWeb/` y retirar páginas, estilos de demostración, referencias y archivos de frameworks CSS que no requiera el esqueleto Razor; conservar la Blazor Web App con interactividad `None` y centralizar los estilos propios en `app/frontend/src/RealtorWeb/wwwroot/app.css`, sin añadir contenido funcional.
- [X] T014 [US3] Compilar `app/frontend/src/RealtorWeb/RealtorWeb.csproj` y `app/frontend/test/RealtorWeb/RealtorWeb.Tests.csproj` con el SDK verificado, resolviendo errores de configuración sin agregar una aplicación cliente u otros proyectos.

**Punto de control**: El frontend y su proyecto MSTest/VSTest compilan por separado, con estilos propios centralizados y sin frameworks CSS.

---

## Fase 6: Pulido y verificaciones transversales

**Propósito**: Confirmar los criterios de aceptación integrados sin introducir funcionalidades o pruebas nuevas.

- [X] T015 [P] Ejecutar `dotnet restore app/Realtor.sln` y `dotnet build app/Realtor.sln --no-restore` con el SDK de `global.json`; confirmar que `app/Realtor.sln` contiene exactamente los cuatro proyectos previstos y seguir `specs/001-realtor-solution-foundation/quickstart.md` desde un checkout limpio.
- [X] T016 [P] Inspeccionar `app/backend/src/RealtorApi/Program.cs`, `app/backend/src/RealtorApi/RealtorApi.csproj`, `app/backend/tests/RealtorApiTests/RealtorApiTests.csproj`, `app/frontend/src/RealtorWeb/RealtorWeb.csproj`, `app/frontend/src/RealtorWeb/wwwroot/app.css` y `app/frontend/test/RealtorWeb/RealtorWeb.Tests.csproj`; confirmar ausencia de controllers, entidades, features, lógica de negocio, persistencia, frameworks CSS y proyectos adicionales, y que `global.json` no se modificó.

## Dependencias y orden de ejecución

### Dependencias entre fases

- **Preparación (Fase 1)**: T001 no depende de otras tareas y debe completarse antes de crear archivos.
- **Fundamentos (Fase 2)**: no requiere tareas adicionales; T001 es el prerrequisito compartido.
- **US1 (Fase 3)**: depende de T001 y crea la solución, los cuatro proyectos y referencias para cumplir el criterio de compilación independiente.
- **US2 (Fase 4)**: depende de US1; modifica únicamente el arranque backend y compila sus dos proyectos.
- **US3 (Fase 5)**: depende de US1; modifica únicamente los archivos frontend y compila sus dos proyectos. US2 y US3 pueden avanzar en paralelo una vez completada US1.
- **Pulido (Fase 6)**: T015 y T016 dependen de US1, US2 y US3.

### Dependencias dentro de las historias

- En US1, T003–T006 crean proyectos en rutas distintas y pueden ejecutarse en paralelo después de T002. T007 depende de T003 y T004; T008 depende de T005 y T006. T009 espera a T003–T008 y T010 a T009.
- En US2, T011 requiere el proyecto API de US1 y T012 espera a T011.
- En US3, T013 requiere el proyecto web de US1 y T014 espera a T013.

## Oportunidades de paralelismo

Las tareas con `[P]` operan en archivos o directorios distintos y no dependen de tareas incompletas.

### Ejemplo: Historia US1

```text
Después de T002, ejecutar en paralelo T003, T004, T005 y T006.
Después de que existan sus proyectos, ejecutar T007 y T008 en paralelo.
Ejecutar T009 y T010 en orden.
```

### Ejemplo: Historias US2 y US3

```text
Después de US1, ejecutar el trabajo backend de US2 y el trabajo frontend de US3 en paralelo.
Dentro de cada historia, ejecutar la inspección/configuración antes de su compilación.
```

### Otras oportunidades

Después de completar todas las historias, T015 (compilación integrada) y T016 (inspección de alcance) pueden ejecutarse en paralelo.

## Estrategia de implementación

### MVP primero

1. Completar T001 y las tareas T002–T010 de US1.
2. **Detenerse y validar**: confirmar en un checkout limpio que `app/Realtor.sln` contiene exactamente los cuatro proyectos y compila.
3. US1 constituye el MVP de base compartida compilable; US2 y US3 endurecen por separado los límites aprobados del backend y frontend.

### Entrega incremental

1. Completar US1 y validar independientemente solución, rutas, referencias y compilación.
2. Completar US2 y verificar el backend sin controladores ni lógica de negocio.
3. Completar US3 y verificar el frontend estático y sus estilos centralizados.
4. Completar T015 y T016 para verificar la solución integrada y los límites de alcance.

## Resumen de aceptación independiente por historia

- **US1**: `app/Realtor.sln` es una solución `.sln` válida con los cuatro proyectos y sus referencias; restauración y compilación correctas desde un checkout limpio.
- **US2**: `RealtorApi` usa el esqueleto de ASP.NET Core Minimal APIs sin controllers ni lógica de negocio; la API y su proyecto de pruebas compilan.
- **US3**: `RealtorWeb` usa Blazor Web App/Razor Components con interactividad `None`, estilos propios centralizados y su proyecto de pruebas; ambos compilan.
- **Formato**: las 16 tareas usan casilla e ID secuencial; cada tarea de historia lleva la etiqueta correspondiente, las de otras fases no llevan etiqueta de historia, y `[P]` identifica trabajo independiente. Cada descripción incluye rutas concretas.
