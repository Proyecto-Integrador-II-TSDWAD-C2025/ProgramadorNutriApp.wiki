# Resultados y evidencias

[Testing](Testing) · [Automatización](Automatización) · [Accesibilidad](Accesibilidad)

Resumen de las ejecuciones documentadas de NutriApp. Los resultados se organizan por área y versión; el detalle permanece en los reportes y la planilla.

## Pruebas automatizadas

| Fecha | Área | Resultado registrado | Alcance |
|---|---|---|---|
| 14/10/2026 | Pruebas locales y de red | 45 aprobadas | Suite que incluye sesión, modelos y lógica de Plan Alimenticio, multimedia y Perfil; red simulada. |
| 14/10/2026 | Pruebas instrumentadas | 9 aprobadas | Pantalla y flujo de Perfil en Android 12; HTTP simulado y chequeos automáticos de accesibilidad. |
| Sin reporte vinculado | Appium | Código disponible | Login, Mi Rutina y persistencia de un ejercicio completado. |

[Consultar reportes HTML, XML, capturas y ficha de ejecución](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/tree/db00205d99b4a2f945d6223eacc9d519c66040dd/evidencias/integracion-2026-10-14). La ficha identifica la versión probada y el entorno. Esta ejecución no comprueba por sí sola la integración remota de todos los recorridos ni el APK de distribución.

## Pruebas manuales y accesibilidad

Los casos, las capturas y los resultados por módulo se consultan en la [planilla de Test Cases actualizada](https://docs.google.com/spreadsheets/d/1jROUIgWU2UAcb8CTxx8KyAFsOnX4D8tRz8Q8vH4-0To/edit). El [Plan versión 2.0](https://drive.google.com/file/d/1AIjCbKsKbHQCB_MQIkfpTEX9hDFltQ2r/view) registra un corte histórico de 73 casos: 65 PASS, 7 PENDIENTE y 1 FAIL. Es un resumen documental de fechas y versiones diferentes, no una ejecución única de la aplicación completa.

Se conserva el FAIL de accesibilidad de Guía en video y el pendiente de falla del recurso multimedia. Los hallazgos y las revisiones de Scanner y TalkBack se reúnen en [Accesibilidad](Accesibilidad).

## Defectos por gestionar

| Hallazgo registrado | Seguimiento |
|---|---|
| Visibilidad de una acción administrativa sin condición de rol en la interfaz | Vincular el Issue, la corrección y la verificación del comportamiento esperado. |
| Identificador de comida con tipo inválido provoca `500` en lugar de `400` estructurado | Caso `AUT-SEC-05`, registrado FAIL en Ciberseguridad el 14/10/2026; pendiente Issue y reejecución. |
| Hallazgos de accesibilidad de la guía multimedia | Vincular Issues y evidencia de corrección al caso `TC-MM-ACC-01`. |

[Issues de la aplicación](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/issues) · [Issues del backend](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/Programador-Web-TSDWAD-C2025/issues).

Las ejecuciones anteriores permanecen en el [historial de evidencias del repositorio](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/tree/main/evidencias). Cada nueva prueba registra su propia versión y evidencia, conservando el resultado anterior.
