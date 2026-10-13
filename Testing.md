# Testing - NutriApp

[Inicio](Home) · [Ciberseguridad](Ciberseguridad)

Punto de entrada único a la documentación de calidad, organizado por sprint.

## Sprint 1 · Plan inicial y casos manuales

Consultar [Testing Sprint 1](Testing-Sprint-1): plan de pruebas inicial,
planilla histórica, capturas y referencias a bugs del primer incremento.

## Sprint 2 · Automatización y validación del incremento

Consultar [Testing Sprint 2](Testing-Sprint-2): mínimos de la aclaración
docente, estrategia ampliada, planilla actualizada, reportes y trazabilidad.
Accesos específicos: [Accesibilidad](Accesibilidad-Sprint-2) y
[Appium como ampliación](Appium-Sprint-2).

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

## Cómo ejecutar los tests

Requisitos del proyecto: JDK 17, SDK Android 33 y emulador o dispositivo
API 24 o superior. Abrir el proyecto, sincronizar Gradle y configurar
`local.properties` con `sdk.dir` apuntando al SDK local, sin credenciales.

Desde la raíz del repositorio, en PowerShell:

```powershell
.\gradlew.bat testDebugUnitTest
.\gradlew.bat connectedDebugAndroidTest
```

El primer comando ejecuta pruebas locales. El segundo necesita un dispositivo
conectado y puede instalar componentes de prueba o limpiar datos: usar un
dispositivo y cuentas de pruebas, no una sesión personal que se deba conservar.

Reportes generados por Gradle: `app/build/reports/tests/` y
`app/build/reports/androidTests/`. Publicar el reporte de la ejecución real,
identificando versión, fecha y entorno; no declarar PASS si no se ejecutó.

Postman/Newman forma parte de la estrategia ampliada. Cuando la colección
v2.1 y el entorno estén publicados, su ejecución tendrá esta forma:

```powershell
newman run RUTA_COLECCION.json -e RUTA_ENTORNO.json
```

Las rutas son marcadores, no archivos ya disponibles. **PENDIENTE** vincular
colección, entorno sin secretos y reportes. Appium tiene preparación propia
en [su apartado](Appium-Sprint-2).

## Documentación por completar

Los documentos y estados se mantienen en cada sprint para evitar duplicados:
[Sprint 1](Testing-Sprint-1) y [Sprint 2](Testing-Sprint-2). Verificar acceso
docente a los reportes y al tablero. Los antecedentes del Sprint 1 no aprueban
automáticamente el Sprint 2.

## Condiciones de ejecución y cierre

Utilizar cuentas y datos de pruebas. Acordar el entorno antes de ejecutar
automatizaciones que creen o modifiquen datos remotos; no ejecutarlas contra
producción sin un plan de datos y limpieza.

Completar la regresión de la versión integrada, verificar persistencia y
aislamiento entre cuentas, resolver fallos críticos y vincular requisitos,
casos y evidencias. Las validaciones aún no ejecutadas permanecen pendientes.

Consultar [Documentación y entrega](Documentación-y-entrega).
