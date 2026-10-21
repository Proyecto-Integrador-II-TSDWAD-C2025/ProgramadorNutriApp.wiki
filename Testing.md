# Testing

[Inicio](Home) · [Automatización](Automatización) · [Accesibilidad](Accesibilidad) · [Resultados y evidencias](Resultados-y-evidencias)

Las pruebas de NutriApp verifican los recorridos de la aplicación, las validaciones, el manejo de errores, la comunicación con la API y la accesibilidad.

## Documentación de pruebas

| Recurso | Acceso y contenido |
|---|---|
| Plan de Pruebas | [Versión 2.0 · 14/10/2026](https://drive.google.com/file/d/1AIjCbKsKbHQCB_MQIkfpTEX9hDFltQ2r/view): alcance, estrategia y criterios de aceptación. Actualiza el Plan del Sprint 1. |
| Test Cases y ejecuciones | [Planilla de casos, resultados y evidencias](https://docs.google.com/spreadsheets/d/1GdLyngvUkjq4eWV24LxXn83cLdkSiwc7i22htZQwHVQ/edit). |
| Bugs | [Issues del proyecto](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/issues), con el caso que detecta el defecto y su seguimiento. |
| Gestión | [Milestone Sprint 2](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/milestone/2) y [Projects](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/projects). Falta identificar el tablero Kanban específico. |

El Plan conserva el estado documentado en su versión. Las ejecuciones posteriores se consultan en la planilla y en [Resultados y evidencias](Resultados-y-evidencias).

## Sprint 1

Pruebas manuales de la maqueta navegable: acceso a pantallas, formularios y navegación de retorno. Se mantienen como antecedentes el [Plan inicial](https://drive.google.com/file/d/1Qos0cnZk1Lb0NkQ_ibW_BIWF8i_u8Hds/view?usp=sharing) y la [planilla original](https://docs.google.com/spreadsheets/d/1AW6dkT5VOpjQKgdY5jqfWcHJELs9N05n/edit?usp=sharing).

## Sprint 2

Se amplían los casos del Sprint 1 para cubrir la integración con el backend, la persistencia, los datos inválidos y los errores de red. Se incorporan automatización por capas y revisiones de accesibilidad.

La continuidad se registra mediante la relación entre historia, criterio de aceptación, caso y ejecución. Cada ejecución identifica fecha, versión, entorno, resultado obtenido y evidencia. Los casos automatizados agregan la capa y la referencia `Clase#método`.

**Consolidación de la planilla pendiente:** el archivo actual todavía contiene pestañas separadas `S2_`. La organización prevista mantiene los casos por módulo y registra sus nuevas ejecuciones, conservando los resultados históricos. Esta actualización de la Wiki no modifica la planilla.

## Automatización y accesibilidad

| Área | Consulta |
|---|---|
| Pruebas locales, red, UI y Appium | [Automatización](Automatización): alcance, código y forma de ejecución. |
| Chequeos y revisión de pantallas | [Accesibilidad](Accesibilidad): resultados, hallazgos y seguimiento. |
| Reportes por versión | [Resultados y evidencias](Resultados-y-evidencias). |

## Seguimiento

Los estados de ejecución son PASS, FAIL o PENDIENTE; una prueba bloqueada registra el motivo. Cada PASS requiere evidencia y cada defecto detectado se vincula con un Issue. La corrección se comprueba con una nueva ejecución, conservando el resultado anterior.

El cierre documental requiere consolidar la planilla y su trazabilidad, respaldar los resultados faltantes y completar los Issues de bugs y accesibilidad. Los responsables y la autoría se mantienen en la planilla y en GitHub.
