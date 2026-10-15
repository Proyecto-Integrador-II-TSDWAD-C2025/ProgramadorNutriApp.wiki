# Documentación y entrega

[Inicio](Home) · [Documentación general](Documentación-general)

Checklist de cierre del **Sprint 2 · Evidencia 3**. Los documentos históricos
del [Sprint 1](Sprint-1) tienen su propio apartado y no se usan como evidencia
automática de la versión final. PENDIENTE identifica documentación por
completar, revisar o vincular; no certifica ausencia o presencia de código.

## Sprint 1 · Antecedentes

Consultar [documentos y entregables del Sprint 1](Sprint-1),
[Testing Sprint 1](Testing-Sprint-1) y [Ciberseguridad Sprint 1](Ciberseguridad-Sprint-1).

## Sprint 2 · Documentación del proyecto

| Documento | Referencia disponible | Pendiente para el cierre |
|---|---|---|
| Presentación, arquitectura e instalación | [README](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp) y [Home](Home) | Actualizar si cambia la versión o el entorno |
| Especificación IEEE 830 | [Documento del equipo](https://docs.google.com/document/d/1bSTuPG_1N8pP4JD_YUiJMbZYOTMIuogm/edit) | PENDIENTE revisión final, anexos y trazabilidad del Sprint 2 |
| Identidad visual | [Documento registrado](https://docs.google.com/document/d/1kr0aubSXeBxBL8iUS6k5N6zvKSnFim6EfBklBnnHtUE/edit?usp=sharing) | PENDIENTE verificar acceso y correspondencia con la versión final |
| Ciberseguridad del incremento | [Plan, políticas y controles Sprint 2](Ciberseguridad-Sprint-2) | Publicados; PENDIENTE cierre de verificaciones, logs y evidencias finales |
| Plan de pruebas Sprint 2 | [PDF publicado por Ariel](https://drive.google.com/file/d/12Uc5AMsmBTP0BMrfM7q7eqs_0NcX2e3D/view) | Documento disponible; revisión de consistencia reservada para una etapa posterior |
| Casos y evidencias | [Planilla nativa editable del Sprint 2](https://docs.google.com/spreadsheets/d/1GdLyngvUkjq4eWV24LxXn83cLdkSiwc7i22htZQwHVQ/edit) | Perfil actualizado; PENDIENTE evidencias faltantes y resolver FAIL registrado |
| Reportes de Testing | [Reporte HTML, XML y capturas del 14/10/2026](Reportes-de-Testing-Sprint-2) | PUBLICADO: 45 tests JVM y 9 Android PASS; no representa regresión completa |
| Accesibilidad | [Apartado Sprint 2](Accesibilidad-Sprint-2) | ACC-01 ejecutado en Perfil; PENDIENTE Scanner/Issues ACC-02; auditoría ampliada por separado |
| Appium · ampliación | [Apartado de Appium](Appium-Sprint-2) | PENDIENTE vincular ejecución verificable; no bloquea el mínimo de la aclaración docente |
| Actas y bitácora del Sprint 2 | [Bitácora Sprint 2](Bitácora-de-Sprint-2) | Registros disponibles; PENDIENTE consolidar las cuatro ceremonias y sus respaldos |
| Trazabilidad | [Matriz, casos, historia e Issue](Trazabilidad-Sprint-2) | Perfil vinculado; PENDIENTE cierre global, Issues por código y versión final integrada |
| Guía de despliegue y configuración | [Backend, HTTPS y APK](Despliegue-y-configuración) | Publicada; PENDIENTE registrar versión y validación de la distribución final |

## Sprint 2 · Distribución y presentación

| Entregable | Estado |
|---|---|
| Backend HTTPS aprobado | PENDIENTE validación final y documentación del despliegue |
| APK firmado y descargable | PENDIENTE generar, validar y publicar enlace |
| Video grupal final de hasta 3 minutos | PENDIENTE producir y publicar enlace |
| Video explicativo de ciberseguridad | PENDIENTE publicar demostración de autenticación, recurso protegido y permisos; si se integra al video grupal, verificar que cubra ambos requisitos |
| Versión aprobada en main | ETAPA FINAL: integrar después del cierre documental y la validación |
| Enlaces y permisos de lectura | PENDIENTE revisión final |

El [video de navegación del Sprint 1](https://drive.google.com/file/d/1sPxGSkXx3gr8MmMe8ypwPvnBfQfO5mfR/view)
y el [anexo de capturas registrado](https://docs.google.com/document/d/1bSTuPG_1N8pP4JD_YUiJMbZYOTMIuogm/edit)
son antecedentes; no reemplazan el video ni las evidencias finales.

## Checklist documental

- [ ] Requisitos y documentación coinciden con la versión de entrega.
- [ ] Se identifican pruebas sin ejecutar y limitaciones.
- [ ] Cada caso ejecutado tiene resultado y captura en la planilla.
- [ ] Los documentos finales tienen versión, fecha y ubicación accesible.
- [ ] Actas y estimaciones se apoyan en registros reales del equipo.
- [ ] Los enlaces permiten lectura a quienes evalúan.
- [ ] No se publican contraseñas, tokens, claves de firma ni datos personales.
- [ ] Se enlazan APK firmado, backend aprobado y video final.

## Orden de cierre

Primero se completa la documentación y se vinculan las evidencias disponibles. La
aplicación se toma desde `develop`; login, sesión, logout y registro están integrados.
Los resultados sin ejecutar no se convierten en PASS al actualizar documentos.
El plan de pruebas de Ariel se conserva sin modificaciones en esta etapa.
Al terminar se revisan integración a `main`, APK, release y videos.

Última organización documental: 14/10/2026.
