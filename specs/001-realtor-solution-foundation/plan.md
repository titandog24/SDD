# Plan de implementación: Fundación de la solución Realtor

**Identificador de funcionalidad de la preparación**: `001-realtor-solution-foundation` | **Fecha**: 2026-12-01 | **Especificación**: [spec.md](spec.md)

**Entrada**: `specs/001-realtor-solution-foundation/spec.md`. La preparación devolvió `BRANCH=001-realtor-solution-foundation`; la rama Git comprobada durante el plan es `main`. El identificador de funcionalidad no implica que exista o se haya creado una rama Git con ese nombre.

## Resumen

Preparar una sola solución `app/Realtor.sln` con cuatro proyectos compilables: API mínima, Blazor Web App y sus dos proyectos de pruebas unitarias. Se propone partir de las plantillas instaladas `web`, `blazor --empty --interactivity None` y `mstest --test-runner VSTest`, retirando cualquier muestra fuera del alcance. La creación y la validación corresponden a fases posteriores; este plan no implementa proyectos ni funcionalidades.

## Contexto técnico

- **Lenguaje y versión**: C# con los valores predeterminados del SDK; destino `net11.0`, derivado de `global.json`; SDK seleccionado `11.0.100-preview.5.26302.115`.
- **Dependencias principales**: ASP.NET Core Minimal APIs y Blazor Web App/Razor Components del SDK; MSTest y su adaptador VSTest para pruebas unitarias. No fijar versiones de paquetes sin comprobar compatibilidad de las plantillas del SDK seleccionado.
- **Almacenamiento**: no hay persistencia en esta iniciativa. EF Core, Npgsql y PostgreSQL son obligatorios cuando se incorpore persistencia, no se incorporan anticipadamente.
- **Pruebas**: solo proyectos y pruebas unitarias; MSTest con VSTest. No hay excepción aprobada para integración. La compilación de los proyectos de pruebas no demuestra que existan pruebas ejecutadas.
- **Plataforma de destino**: aplicaciones web ASP.NET Core sobre .NET 11; el modo inicial de Razor Components es representación estática en servidor, sin elegir una estrategia interactiva futura.
- **Tipo de proyecto**: solución compartida de aplicación web con API y frontend, más dos proyectos de pruebas.
- **Rendimiento**: sin objetivos cuantitativos especificados; no se inventan umbrales.
- **Restricciones**: no modificar `global.json`; comprobar su existencia y la selección exacta del SDK antes de crear archivos; una sola solución `.sln`; sin controllers, entidades, lógica o features de negocio; `Program.cs` limitado a servicios, middleware y mapeo inicial.
- **Alcance**: cuatro proyectos iniciales; sin escala de usuarios o despliegue comprometida. No se crean capas, integraciones o interfaces de negocio anticipadas.

## Verificación de la constitución

**Puerta previa a la investigación: APROBADA.**

| Principio o restricción | Comprobación y decisión |
|---|---|
| I. Solución única | Los cuatro proyectos pertenecen a `app/Realtor.sln`; no hay solución paralela. |
| II. Desarrollo dirigido por especificación | El alcance procede de la especificación; `tasks.md` e implementación se dejan para sus fases obligatorias. |
| III. Arquitectura | Minimal APIs sin controllers; Blazor Web App. Las futuras features backend usarán vertical slices; no se crean features vacías. `Program.cs` se limita al arranque. |
| IV. Stack | .NET 11 y tipos de aplicaciones obligatorios desde el inicio. EF Core/Npgsql/PostgreSQL, Refit/IHttpClientFactory, FluentValidation/ProblemDetails y Lucide se aplicarán cuando exista alcance que los necesite, sin añadir funcionalidad anticipada. Estilos propios centralizados en `wwwroot/app.css`, sin framework CSS. |
| V. Calidad | Sin lógica de dominio. El registro base estructurado de ASP.NET Core se conserva. Los futuros endpoints que requieran validación y errores aplicarán validación consistente y ProblemDetails; no se inventa un contrato de error para un endpoint inexistente. Solo pruebas unitarias. |
| VI. Idioma | Documentación propia en español, salvo identificadores técnicos y comandos. |
| VII. Gobernanza y rutas | La ruta devuelta está bajo `specs/001-realtor-solution-foundation/`, conforme a la constitución; no se mueven archivos ni se alteran scripts. La discrepancia entre identificador de funcionalidad y rama Git se informa, sin tratarla como cambio de ruta. |
| Artefactos | `spec.md`, `plan.md` y el futuro `tasks.md` son los únicos canónicos. Los documentos de investigación, modelo, contrato y guía son auxiliares de este plan. |

**Puerta posterior al diseño: APROBADA.** Los documentos auxiliares describen solo estructura y límites observables, sin datos ni contratos de negocio. La representación estática y el ejecutor de pruebas son decisiones iniciales acotadas, no excepciones constitucionales. La compatibilidad real de los proyectos y paquetes queda pendiente de la implementación y validación posterior; no se afirma que haya sido demostrada.

## Estructura del proyecto

### Documentación de esta funcionalidad

```text
specs/001-realtor-solution-foundation/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── contracts/
│   └── foundation.md
├── quickstart.md
└── tasks.md             # fase posterior; no creado por este plan
```

### Código previsto en la raíz del repositorio

```text
app/
├── Realtor.sln
├── backend/
│   ├── src/RealtorApi/RealtorApi.csproj
│   └── tests/RealtorApiTests/RealtorApiTests.csproj
└── frontend/
    ├── src/RealtorWeb/RealtorWeb.csproj
    └── test/RealtorWeb/RealtorWeb.Tests.csproj
```

**Decisión de estructura**: una solución incluye los cuatro proyectos; cada proyecto de pruebas referencia el proyecto de aplicación correspondiente. `RealtorWeb.Tests` distingue el nombre del proyecto de pruebas del proyecto web, aunque ambos directorios finales se llamen `RealtorWeb`. Las rutas de pruebas respetan `tests` para backend y `test` para frontend. Los nombres de archivo de proyecto concretan el diseño, no representan archivos ya existentes.

## Fases y dependencias

1. **Fase 0 terminada**: [investigación](research.md) y decisiones; ninguna aclaración estructural pendiente.
2. **Fase 1 terminada**: [modelo estructural](data-model.md), [contrato de la base](contracts/foundation.md) y [guía de validación](quickstart.md).
3. **Fase posterior**: generar `tasks.md` y solo después implementar y validar. No se aprueban pruebas de integración ni funcionalidades adicionales.

## Seguimiento de complejidad

No se han identificado violaciones constitucionales ni excepciones que justificar.
