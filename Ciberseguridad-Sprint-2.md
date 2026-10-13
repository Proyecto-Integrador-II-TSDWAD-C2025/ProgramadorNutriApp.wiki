# Ciberseguridad · Sprint 2

[Índice de Ciberseguridad](Ciberseguridad) · [Sprint 2](Sprint-2-‐Conexión-Backend,-CRUDs-y-Calidad)

## Objetivo y referencias

Retomar el [plan del Sprint 1](Ciberseguridad-Sprint-1) y las correcciones de
la Actividad N°3; completar pendientes y demostrar con evidencia real cómo
protegen la integración Android/API. No rehacer el diagnóstico desde cero.

- [Consigna de entrega](https://docs.google.com/document/d/12Zcq7IckMen_Gnz_A1XAZzsOe7gxziNKL1pWvUBdCUQ/edit).
- [Documento de trabajo del equipo: Sprint 2 WIKI](https://docs.google.com/document/d/12oILFmKdcksfxa5CtFf4ONQf-1IEPANeMz88C94AGsU/edit). Contiene material de seguridad y campos aún por completar; no se presenta como informe final.

## Documentación requerida

| Apartado | Qué debe quedar documentado | Estado documental |
|---|---|---|
| Políticas actualizadas | Control, riesgo, frecuencia de revisión y uno o más responsables | PENDIENTE consolidar la matriz final |
| Relación con Proyecto | Requisito funcional → política → implementación que lo protege | PENDIENTE completar trazabilidad |
| Autenticación y sesión | Mecanismo real, emisión, envío, almacenamiento y revocación del token | PENDIENTE explicación y evidencias finales |
| Autorización | Roles y propiedad del recurso; acciones permitidas y denegadas | PENDIENTE matriz y pruebas por rol |
| Logs, monitoreo y auditoría | Eventos, campos registrados, frecuencia y responsables | PENDIENTE documentación y muestra anonimizada |
| Casos de seguridad | Al menos 1 por integrante, con frecuencia, responsable, resultado y captura | [Planilla Sprint 2](https://docs.google.com/spreadsheets/d/16tmCbjcoSpipI8RmOmbiR8WhEJBT160I/edit); PENDIENTE cierre de evidencias |
| Participación y cambios | Vínculos a commits o PR que permitan reconocer aportes de todo el equipo | [Historial de PR](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/pulls); PENDIENTE seleccionar referencias verificables |
| Video explicativo | Registro o login móvil, acceso protegido, roles y acción permitida/denegada | PENDIENTE publicar enlace |

## Controles que deben comprobarse

- HTTPS válido, sin bucles, y configuración segura del proxy y del backend.
- Solicitudes protegidas con token; rechazo de tokens ausentes, inválidos o revocados.
- Cierre de sesión y revocación comprobados tanto en la app como en la API.
- Permisos en Django: ocultar botones en Android no impide llamadas directas.
- Aislamiento entre cuentas al consultar, modificar y eliminar datos por ID.
- Contraseñas y secretos fuera de Git, Logcat, capturas y reportes.
- Logs de eventos relevantes, sin contraseñas, tokens ni datos privados innecesarios.

## Advertencias del plan original

El token DRF no es JWT ni tiene caducidad automática por defecto. El cifrado
local no resuelve por sí solo un token remoto sin vencimiento. Documentar la
decisión y sus limitaciones, sin presentar propuestas como implementaciones.

Retirar credenciales del código no revoca cuentas o secretos ya desplegados.
Cualquier limpieza de cuentas o migración sobre producción requiere revisar
su impacto y preservar el acceso administrativo; esta página no autoriza
esas operaciones.

## Formato de evidencia

Para cada política: **requisito protegido · riesgo · control · implementación
o PR · responsable · frecuencia · caso · resultado · captura · limitación**.
La asignación final y la frecuencia deben acordarse con el equipo; no se
atribuyen responsabilidades nuevas mediante esta reorganización.

Ver también [Testing Sprint 2](Testing-Sprint-2) y [Entrega](Documentación-y-entrega).
