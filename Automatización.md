# Automatización

[Testing](Testing) · [Accesibilidad](Accesibilidad) · [Resultados y evidencias](Resultados-y-evidencias)

NutriApp combina pruebas locales, integración de red y pruebas de interfaz. Los escenarios y las evidencias se vinculan con sus casos en la planilla.

## Pruebas locales

JUnit y Mockito permiten comprobar validaciones, modelos, formato de datos, sesión y estados del ViewModel con dependencias simuladas. El código está en [app/src/test](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/tree/main/app/src/test).

## Pruebas de red con MockWebServer

Las pruebas del repositorio de datos de Perfil utilizan Retrofit y respuestas HTTP controladas para verificar conversión de datos y manejo de errores. Se ejecutan sin depender del servidor remoto. El código se encuentra junto a las [pruebas locales](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/tree/main/app/src/test/java/com/example/nutriappmovil/perfil).

## Flujo de UI con Espresso y Screen Objects

El flujo instrumentado utiliza ActivityScenarioRule, un Screen Object y respuestas de red simuladas. Comprueba carga, edición, guardado, validaciones y errores de Perfil; incorpora Accessibility Test Framework.

[Código de pruebas instrumentadas](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/tree/main/app/src/androidTest).

## Flujo E2E con Appium

La suite WebdriverIO/Appium contiene un escenario de inicio de sesión, acceso a Mi Rutina, marcado de un ejercicio y comprobación de persistencia al volver a ingresar.

[Suite e instrucciones](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/tree/main/appium-tests). El código está disponible; falta vincular un reporte que acredite su ejecución y resultado.

## Ejecución

Requisitos: JDK 17, SDK Android 33 y dispositivo o emulador API 24 o superior para las pruebas instrumentadas. Configurar la ruta del SDK en `local.properties`.

Desde la raíz del repositorio, en PowerShell:

```powershell
.\gradlew.bat testDebugUnitTest
.\gradlew.bat connectedDebugAndroidTest
```

Los reportes se generan en `app/build/reports/tests/` y `app/build/reports/androidTests/`. Registrar fecha, versión, entorno y resultado junto al reporte. La preparación de Appium crea datos mediante API; utilizar el entorno y las cuentas de prueba acordados.

## Alcance y seguimiento

El [Plan de Pruebas](https://drive.google.com/file/d/1AIjCbKsKbHQCB_MQIkfpTEX9hDFltQ2r/view) y la [aclaración de mínimos](https://drive.google.com/file/d/1s_Ti6T8IslzsWDfYZKCRaS1kbWoLxqpE/view?usp=sharing) contienen los requisitos de la etapa. La colección Postman/Newman y los reportes de cobertura todavía no están vinculados en la documentación revisada. Los resultados disponibles se reúnen en [Resultados y evidencias](Resultados-y-evidencias).
