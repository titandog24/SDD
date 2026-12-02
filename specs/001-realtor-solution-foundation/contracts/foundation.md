# Contrato de la base de aplicaciones

Este contrato auxiliar describe los límites visibles de los dos proyectos web previstos. No define una API de negocio, datos, autenticación, ni una interfaz funcional que no figure en la especificación.

## Backend

- La aplicación debe poder alojarse en ASP.NET Core y registrar sus endpoints mediante Minimal APIs, sin controllers.
- El mapeo inicial puede ser solo infraestructura de arranque; este contrato no exige ninguna ruta, método HTTP, cuerpo ni código de estado específico.
- `Program.cs` se limita a servicios, middleware y mapeo inicial, sin lógica de negocio.
- Cuando una iniciativa futura defina endpoints con entradas o errores, deberá especificar su contrato y aplicar validación consistente y ProblemDetails conforme a la constitución.

## Frontend

- La aplicación debe ser una Blazor Web App con Razor Components. El modo inicial previsto es representación estática en servidor.
- Solo se requiere el esqueleto de aplicación; no se promete una página, navegación, contenido funcional ni interacción específicos.
- Los estilos propios se centralizan en `wwwroot/app.css`; no se añaden frameworks CSS. Los íconos Lucide se usan cuando una funcionalidad aprobada requiera íconos.

## Comprobación

Inspeccionar la estructura y compilar de acuerdo con [quickstart.md](../quickstart.md). La compilación no certifica comportamiento HTTP ni experiencia de usuario; esas pruebas requieren contratos y alcance aprobados por iniciativas posteriores.
