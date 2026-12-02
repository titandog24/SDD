# Especificación: Fundación de la solución Realtor

**Rama de funcionalidad**: No aplica (no se solicitó crear una rama)

**Fecha**: 2026-12-01

**Estado**: Borrador

**Entrada**: Iniciativa 001-solution-foundation descrita en `.github/prompts/001-foundation-solution.prompt.md`

## Escenarios de usuario y pruebas

### Historia 1 - Preparar la solución compartida (Prioridad: P1)

Como integrante del equipo de desarrollo, quiero una solución Realtor con proyectos de backend, frontend y pruebas en ubicaciones acordadas, para que las siguientes iniciativas puedan trabajar sobre una base común y compilable.

**Por qué esta prioridad**: La estructura compartida es el resultado principal de esta iniciativa y la base de todo el trabajo posterior.

**Prueba independiente**: Inspeccionar la solución y los proyectos requeridos en las rutas indicadas, y compilar la solución desde un checkout limpio.

**Escenarios de aceptación**:

1. **Dado** que existe `global.json` en la raíz, **cuando** se crea la base, **entonces** la solución principal está en `app/Realtor.sln` y la selección del SDK coincide con la versión indicada en ese archivo.
2. **Dado** que la base está creada, **cuando** el equipo compila la solución, **entonces** los proyectos iniciales de backend, frontend y pruebas compilan correctamente.

### Historia 2 - Establecer la base del backend (Prioridad: P2)

Como integrante del equipo, quiero que el backend exponga una estructura inicial basada en endpoints mínimos, para que las siguientes iniciativas puedan añadir casos de uso sin introducir una arquitectura de controladores.

**Por qué esta prioridad**: El backend es una de las dos partes de la solución compartida y debe partir de la arquitectura establecida por el proyecto.

**Prueba independiente**: Inspeccionar el proyecto `RealtorApi`, confirmar que usa Minimal APIs y que no contiene controladores ni lógica de negocio, y compilar el proyecto y sus pruebas.

**Escenarios de aceptación**:

1. **Dado** el proyecto backend inicial, **cuando** se inspecciona su configuración de inicio, **entonces** contiene únicamente configuración base de servicios, middleware y mapeo inicial de endpoints.
2. **Dado** el proyecto backend inicial, **cuando** se inspecciona su estructura, **entonces** no contiene controladores, entidades de dominio ni features de negocio.

### Historia 3 - Establecer la base del frontend (Prioridad: P2)

Como integrante del equipo, quiero un proyecto web inicial con componentes Razor y su proyecto de pruebas, para que las siguientes iniciativas puedan desarrollar la experiencia Realtor sobre la misma solución.

**Por qué esta prioridad**: El frontend completa la base full-stack requerida y debe estar disponible junto con su proyecto de pruebas.

**Prueba independiente**: Inspeccionar el proyecto `RealtorWeb` y su proyecto de pruebas en las rutas acordadas, y compilar ambos dentro de la solución.

**Escenarios de aceptación**:

1. **Dado** el proyecto frontend inicial, **cuando** se inspecciona su configuración, **entonces** corresponde a una Blazor Web App con Razor Components.
2. **Dado** el proyecto frontend inicial, **cuando** se compila la solución, **entonces** su proyecto y su proyecto de pruebas compilan correctamente.

### Casos límite

- Si `global.json` no existe en la raíz, la iniciativa debe detenerse sin crear ni modificar archivos de la solución.
- Si la versión del SDK seleccionada no coincide con `global.json`, la iniciativa no cumple el requisito de compilación y no debe cambiar ese archivo para resolverlo.
- Si una plantilla inicial incluye controladores, entidades de dominio, features o lógica de negocio, esos elementos deben excluirse de esta base.
- Si alguno de los proyectos requeridos no puede compilarse con el SDK indicado, el resultado no se considera completo.

## Requisitos

### Requisitos funcionales

- **RF-001**: La iniciativa DEBE comprobar que `global.json` existe en la raíz antes de crear archivos de la solución.
- **RF-002**: La versión de .NET usada para todos los proyectos DEBE derivarse de `global.json`; la iniciativa NO DEBE crear ni modificar ese archivo.
- **RF-003**: La solución principal DEBE ubicarse en `app/Realtor.sln`.
- **RF-004**: El backend DEBE ubicarse en `app/backend/src/RealtorApi/` y usar ASP.NET Core Minimal APIs. NO DEBE incluir controllers.
- **RF-005**: El proyecto de pruebas backend DEBE ubicarse en `app/backend/tests/RealtorApiTests/`.
- **RF-006**: El frontend DEBE ubicarse en `app/frontend/src/RealtorWeb/` y usar Blazor Web App con Razor Components.
- **RF-007**: El proyecto de pruebas frontend DEBE ubicarse en `app/frontend/test/RealtorWeb/`.
- **RF-008**: `Program.cs` DEBE limitarse a configuración base de servicios, middleware y mapeo inicial de endpoints; NO DEBE contener lógica de negocio.
- **RF-009**: Esta iniciativa NO DEBE implementar features, lógica de negocio ni entidades de dominio.
- **RF-010**: La solución y todos sus proyectos iniciales DEBEN compilar usando la versión de SDK establecida por `global.json`.

### Entidades clave

No se introducen entidades de dominio en esta iniciativa.

## Criterios de éxito

### Resultados medibles

- **CE-001**: Una persona del equipo puede comenzar trabajo de backend, frontend y pruebas desde una única base compartida, sin crear soluciones paralelas.
- **CE-002**: Al menos el 90 % de un grupo de cinco integrantes puede identificar, en menos de cinco minutos y sin ayuda, dónde continuar el trabajo de backend, frontend y sus pruebas.
- **CE-003**: El 100 % de los integrantes que prueban la base puede localizar, sin ayuda, los tres puntos de partida: servicios de backend, interfaz frontend y pruebas.

## Supuestos

- El `global.json` existente es la fuente de verdad para seleccionar el SDK de todos los proyectos de esta iniciativa y de futuras iniciativas .NET.
- La versión indicada actualmente en `global.json` es `11.0.100-preview.5.26302.115`; no se actualizará como parte de esta iniciativa.
- Los proyectos de pruebas constituyen la estructura inicial necesaria para validar que backend y frontend compilan; no se añadirán pruebas de integración ni lógica de negocio.
- La creación de `plan.md` y `tasks.md` corresponde a las fases posteriores `speckit.plan` y `speckit.tasks`, respectivamente.
