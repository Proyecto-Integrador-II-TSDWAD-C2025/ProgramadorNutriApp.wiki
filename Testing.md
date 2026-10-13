# Testing - NutriApp

## Objetivo y alcance

Comprobar que los recorridos cumplen los requisitos, manejan los errores
de forma comprensible y protegen el acceso a los datos.

El alcance incluye registro, autenticación y sesión; navegación; usuarios,
roles y planes; perfil, alimentación y rutinas; persistencia; integración
Android/API/base de datos; validaciones, errores de red y accesibilidad.

La estrategia combina pruebas automatizadas, instrumentadas, manuales,
de integración, de regresión y end-to-end con Appium.
Una compilación correcta no equivale a aprobar casos ni a validar producción.

## Registro de casos y evidencias

Los resultados detallados se mantienen en las planillas y sus evidencias.

Cada caso debe incluir ID, requisito o historia asociada, precondiciones,
datos sintéticos, pasos, resultado esperado, resultado obtenido, estado,
prioridad, ejecutor, fecha y evidencia.

Adjuntar capturas a la planilla, identificando versión/commit o APK, entorno
y dispositivo. Para comportamientos que una captura no demuestra, como los
anuncios de un lector de pantalla, complementar con observación registrada
o grabación. No incluir credenciales, tokens ni datos personales reales.

Estados: PASS, FAIL o PENDIENTE. Conservar fallos y bloqueos; un caso sin
ejecución no se considera aprobado.

## Documentos de referencia

| Registro | Enlace | Estado documental |
|---|---|---|
| Plan de pruebas del Sprint 1 | [Documento](https://drive.google.com/file/d/1Qos0cnZk1Lb0NkQ_ibW_BIWF8i_u8Hds/view?usp=sharing) | Antecedente histórico |
| Casos del Sprint 1 | [Planilla](https://docs.google.com/spreadsheets/d/1AW6dkT5VOpjQKgdY5jqfWcHJELs9N05n/edit?usp=sharing) | Antecedente histórico |
| Casos del Sprint 2 | [Planilla editable](https://docs.google.com/spreadsheets/d/16tmCbjcoSpipI8RmOmbiR8WhEJBT160I/edit) | PENDIENTE completar resultados y capturas de cierre |
| Plan de pruebas final del Sprint 2 | Sin enlace definitivo | PENDIENTE publicación |
| Informe de accesibilidad | Sin enlace definitivo | PENDIENTE ejecución y documentación de cierre |
| Informe de Appium | Sin enlace definitivo | PENDIENTE ejecución y documentación de cierre |

Verificar permisos de lectura antes de entregar. Los antecedentes del
Sprint 1 no aprueban automáticamente el Sprint 2.

## Condiciones de ejecución y cierre

Utilizar cuentas y datos de pruebas. Acordar el entorno antes de ejecutar
automatizaciones que creen o modifiquen datos remotos; no ejecutarlas contra
producción sin un plan de datos y limpieza.

Completar la regresión de la versión integrada, verificar persistencia y
aislamiento entre cuentas, resolver fallos críticos y vincular requisitos,
casos y evidencias. Las validaciones aún no ejecutadas permanecen pendientes.

Consultar [Documentación y entrega](Documentación-y-entrega).
