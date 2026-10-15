# Testing · Sprint 2

[Índice de Testing](Testing) · [Sprint 2](Sprint-2-‐Conexión-Backend,-CRUDs-y-Calidad)

## Referencias y prioridad

La [consigna general](https://docs.google.com/document/d/12Zcq7IckMen_Gnz_A1XAZzsOe7gxziNKL1pWvUBdCUQ/edit)
enlaza una [aclaración de mínimos de automatización](https://drive.google.com/file/d/1s_Ti6T8IslzsWDfYZKCRaS1kbWoLxqpE/view?usp=sharing)
y pide revisar sus entregables de la página 3. Se separa ese mínimo de la
estrategia ampliada para no exigir todo al mismo tiempo ni declarar pruebas
aprobadas por el solo hecho de tener archivos en el repositorio.

## Mínimo indicado para esta etapa

| Capa / requisito | Alcance del mínimo | Evidencia de cierre |
|---|---|---|
| Local · AUT-UNIT-01 a 04 | 6 tests: 2 de un ViewModel con repositorio simulado y 4 de un validador; patrón AAA | Suite y reporte HTML de Gradle |
| Red · AUT-NET-01 y 02 | 2 tests de repositorio con MockWebServer: 200 y 500, sin red real | Tests y reporte de ejecución |
| UI · AUT-UI-01 a 03 | 1 flujo crítico con Espresso, ActivityScenarioRule y al menos 1 Screen Object; sin `Thread.sleep()` | Código y reporte HTML |
| Accesibilidad · ACC-01 | `AccessibilityChecks.enable()` en el flujo instrumentado | Salida y resultado del test |
| Accesibilidad · ACC-02 | Accessibility Scanner en 3 pantallas principales y al menos 2 hallazgos como Issues | Issues con etiqueta accesibilidad y capturas |
| Gestión y trazabilidad | Issues por código, planilla con Capa e ID del test y aportes de todos los integrantes | Casos → tests → historia → Issue / PR |

Estos números son requisitos, **no cantidades ejecutadas o aprobadas**.
La [ejecución publicada del 14/10/2026](Reportes-de-Testing-Sprint-2) registra 45 tests
locales/de red aprobados y, posteriormente, 9 tests de Perfil aprobados en Samsung.
El flujo crítico y AccessibilityChecks se ejecutaron; la
[trazabilidad de Perfil](Trazabilidad-Sprint-2) está vinculada. Scanner (ACC-02),
los Issues por código y el cierre documental de los demás módulos siguen pendientes.
La preparación incluye URL de Retrofit inyectable, repositorios sustituibles,
dependencias de testing y animaciones desactivadas durante los tests.

## Documentación del sprint

| Registro | Acceso | Estado documental |
|---|---|---|
| Planilla de casos y capturas | [Planilla editable oficial del Sprint 2](https://docs.google.com/spreadsheets/d/1GdLyngvUkjq4eWV24LxXn83cLdkSiwc7i22htZQwHVQ/edit) | Perfil actualizado; conservar los pendientes y el FAIL del equipo |
| Plan de pruebas actualizado | [Esta estrategia y plan inicial del Sprint 1](https://drive.google.com/file/d/12Uc5AMsmBTP0BMrfM7q7eqs_0NcX2e3D/view?usp=sharing) | COMPLETO |
| Matriz de trazabilidad | [Ubicación, casos y límites](Trazabilidad-Sprint-2); S2_Perfil columnas Q–V | Perfil vinculado; PENDIENTE cierre global e Issues por código |
| Accesibilidad | [Revisión del Sprint 2](Accesibilidad-Sprint-2) | PENDIENTE evidencias e informe de cierre |
| Seguridad | [Ciberseguridad Sprint 2](Ciberseguridad-Sprint-2) y hoja de seguridad de la planilla | PENDIENTE casos y capturas finales |
| Bugs | [Issues del repositorio](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/issues) | PENDIENTE consolidar reporte y verificación |
| Reportes de ejecución | [HTML descargable, XML y capturas reales](Reportes-de-Testing-Sprint-2) | PUBLICADO: 45 tests JVM y 9 Android PASS; ACC-01 limitado a Perfil; ACC-02 pendiente |
| Milestone y Kanban | [Milestones](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/milestones) | PENDIENTE enlace del tablero y revisión del milestone aplicable |

Trazabilidad: **Historia → Caso → Test (Clase#método) → Último resultado → Bug**.
Las capturas complementan, no sustituyen, los reportes HTML ni el código.
El Excel original con macros se conserva sin modificar y se enlaza desde
[Trazabilidad Sprint 2](Trazabilidad-Sprint-2). La copia nativa permite edición
por vínculo y no contiene las macros.

## Estrategia ampliada

La guía completa contempla 15 tests locales, 5 de red, 3 flujos de UI,
Postman/Newman, cobertura, CI y una revisión más amplia de accesibilidad.
El PDF de mínimos los distribuye en etapas posteriores. UI Automator se
aplica si corresponde por interacción con el sistema; [Appium](Appium-Sprint-2)
queda documentado como ampliación, no como bloqueo del mínimo actual.

La colección Postman de la estrategia ampliada debe ser v2.1, con entorno
sin secretos, flujos CRUD, validaciones del contrato y casos negativos.
PENDIENTE publicar colección, entorno y reportes; crear un usuario con
Postman no equivale a ejecutar una colección de pruebas.

## Ejecución y condiciones

Consultar [Cómo ejecutar los tests](Testing#cómo-ejecutar-los-tests) para los
comandos y requisitos. Probar la versión integrada e identificar commit/APK,
entorno y dispositivo. No ejecutar la preparación de datos de Appium contra
Railway sin un plan acordado; las pruebas de MockWebServer no usan red real.

## Aclaraciones docentes pendientes

El documento general menciona cierre el 13/10 y un encabezado del Sprint 2
el 14/10; el PDF de mínimos menciona el 16/10 y un milestone llamado Sprint 4.
**PENDIENTE confirmar fecha y nombre de milestone con la cátedra**. Estas
inconsistencias no se resuelven renombrando el sprint o postergando la entrega
por cuenta del equipo; mantener el 13/10 como referencia conservadora hasta
contar con confirmación.
