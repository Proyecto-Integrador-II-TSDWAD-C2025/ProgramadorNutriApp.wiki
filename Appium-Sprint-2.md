# Appium · Ampliación de Testing

[Testing Sprint 2](Testing-Sprint-2) · [Accesibilidad](Accesibilidad-Sprint-2)

## Alcance

Appium automatiza acciones sobre el APK instalado, desde fuera de la app.
La guía general considera deseable un flujo smoke E2E; la aclaración de
mínimos lo posterga a una etapa posterior. No sustituye los tests locales,
de red ni el flujo de Espresso solicitados para esta etapa.

## Material disponible

- [Suite Appium en el repositorio](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/tree/develop/appium-tests).
- [Instrucciones de la suite](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/blob/develop/appium-tests/README.md).
- [Registro de ceremonias del equipo](Bitácora-de-Sprint-2).

La base actual utiliza JavaScript, WebdriverIO y UiAutomator2, y contiene un
escenario de login, navegación a Mi Rutina, completar un ejercicio y comprobar
su persistencia al reingresar. La existencia del script no acredita una ejecución.

## Antes de ejecutar

Confirmar login real integrado, versiones compatibles de Node/Appium/driver,
dependencias del servicio, dispositivo/API, localizadores y arranque del servidor.
La preparación crea una cuenta y un perfil por API y apunta a Railway por
defecto: acordar entorno y tratamiento de datos antes de correrla.

## Evidencia de cierre

**PENDIENTE vincular** el reporte de ejecución, caso e historia asociados,
commit/APK, entorno, dispositivo, fecha, resultado y captura o grabación.
Las menciones de éxito en actas se conservan como registro del equipo y deben
respaldarse con esas evidencias antes de presentarlas como resultado verificado.
