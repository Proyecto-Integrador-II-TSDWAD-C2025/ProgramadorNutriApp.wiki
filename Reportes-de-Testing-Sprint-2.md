# Reportes de Testing · Sprint 2

[Testing Sprint 2](Testing-Sprint-2) · [Checklist de entrega](Documentación-y-entrega)

## Integración validada en develop · 14/10/2026

El [PR #73](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/pull/73)
integró Perfil, tests y evidencias desde `feature/PabloRomero` a `develop` a las
23:27 de Argentina. Commit de integración: `aad7324cc1af19f104bcb7b825acd41599c812bd`.
`main` permanece sin modificar.

Antes del merge se incorporó `develop` con el PR #72 de registro y CRUD de usuarios,
sin conflictos ni modificaciones adicionales a esos archivos. Se probó el código
combinado `1aaf993f056bb958a47d941977ae618048e07d3e`:

- **45 tests JVM PASS**, 0 fallos, errores u omitidos; compilación de APK debug y
  APK de tests aprobada. Reporte generado a las 23:16:17.
- **9 tests de Perfil PASS** en Samsung SM-A217M, Android 12/API 31; reporte
  generado a las 23:20:01, con AccessibilityChecks en el flujo crítico.
- La captura se recuperó repitiendo directamente el flujo de guardado sobre los
  mismos APK: **OK (1 test)**, a las 23:23. Esa repetición no se suma como un caso
  nuevo a los nueve de la suite.

[Descargar ambos reportes, XML, ficha y capturas](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/raw/db00205d99b4a2f945d6223eacc9d519c66040dd/evidencias/integracion-2026-10-14/reportes-y-capturas.zip).
[Consultar la ficha de versión y límites](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/blob/db00205d99b4a2f945d6223eacc9d519c66040dd/evidencias/integracion-2026-10-14/ejecucion.json).
Descomprimir y abrir `reporte-gradle/index.html` o `reporte-android/index.html`.

![Reporte JVM de la versión combinada: 45 PASS](https://raw.githubusercontent.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/db00205d99b4a2f945d6223eacc9d519c66040dd/evidencias/integracion-2026-10-14/01-resumen-jvm.jpg)

[Captura real de guardado de Perfil en Samsung](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/blob/db00205d99b4a2f945d6223eacc9d519c66040dd/evidencias/integracion-2026-10-14/TC-PER-UI-01-guardado.png).
Los tests usan HTTP simulado/interceptado, sin modificar Railway/MySQL. No validan
CRUD de usuarios, login/registro reales, token remoto, Appium, Scanner, TalkBack ni
APK release. La visibilidad de Administrar usuarios sin condición de rol es un
pendiente previo de `develop` y no se corrigió en este PR.

El ejecutor legacy de Gradle retiró los APK y sus datos locales al finalizar. Se
reinstalaron los mismos APK y se recuperó la captura mediante AndroidJUnitRunner
directo, sin una nueva limpieza de datos. La app quedó instalada; puede requerir
iniciar sesión nuevamente. No se alteró ninguna cuenta remota.

Las siguientes secciones conservan las ejecuciones anteriores del día como historial.

## Pruebas locales y de red · 14/10/2026

**45 tests aprobados, 0 fallos, 0 errores y 0 omitidos.** Incluye un test de ejemplo
de Android Studio; no representa 45 recorridos completos de negocio ni cobertura total.

- [Descargar reporte, resultados XML y cuatro capturas en ZIP](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/raw/5a62da50ddcf3af85bf0145a13a3801f575a5036/evidencias/testing-2026-10-14/reporte-y-capturas.zip).
- [Consultar archivos de evidencia](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/tree/5a62da50ddcf3af85bf0145a13a3801f575a5036/evidencias/testing-2026-10-14).
- [Ficha de ejecución y límites](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/blob/5a62da50ddcf3af85bf0145a13a3801f575a5036/evidencias/testing-2026-10-14/ejecucion.json).

Descomprimir el ZIP y abrir `reporte-gradle/index.html` en el navegador. Conservar
las carpetas `css`, `js`, `classes` y `packages`: GitHub muestra el código del HTML,
no el reporte navegable. Las capturas complementan el reporte, no lo reemplazan.

| Dato | Registro |
|---|---|
| Código probado | `d8e50c01cee3873e6bddd28ffce495bc87f60997` |
| Último develop incorporado | `5b96434a45bbdf47d7841923b1cdcda9371b87db` |
| Entorno | Windows, JDK 17.0.6, Gradle 8.7; JVM y HTTP simulado sobre loopback |
| Generación del reporte | 14/10/2026, 20:55:08 · America/Buenos_Aires |
| Integración | Posteriormente validado con el PR #72 e integrado a develop mediante el PR #73; ver ejecución combinada al inicio |

No se modificaron datos de Railway/MySQL, login, registro ni sesión durante esta ejecución.

![Resumen real de Gradle: 45 tests aprobados](https://raw.githubusercontent.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/5a62da50ddcf3af85bf0145a13a3801f575a5036/evidencias/testing-2026-10-14/01-resumen-gradle.jpg)

## Alcance verificado

| Grupo | Tests | Captura |
|---|---:|---|
| ViewModel con repositorio simulado | 6 | [Resultado](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/blob/5a62da50ddcf3af85bf0145a13a3801f575a5036/evidencias/testing-2026-10-14/02-viewmodel.jpg) |
| Validaciones de campos | 8 | [Resultado](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/blob/5a62da50ddcf3af85bf0145a13a3801f575a5036/evidencias/testing-2026-10-14/04-validaciones.jpg) |
| Repositorio con MockWebServer | 4 | [Resultado](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/blob/5a62da50ddcf3af85bf0145a13a3801f575a5036/evidencias/testing-2026-10-14/03-red-mockwebserver.jpg) |
| Errores por campo, adaptadores, modelos, multimedia, cabecera, sesión y ejemplo | 27 | Detalle por clase en el HTML y XML |

Métodos ejecutados que permiten localizar las seis pruebas locales y las dos de red del mínimo:

| Capa | Clase | Métodos identificables en el reporte |
|---|---|---|
| Local · ViewModel | `PerfilViewModelTest` | `respuestaValida_publicaPerfilListo`, `respuesta500_publicaErrorSinPerfil` |
| Local · Validador | `ValidacionPerfilTest` | `edadValida_aceptaValorInterior`, `edadVacia_rechazaCampoObligatorio`, `edadEnLimiteInferior_aceptaTrece`, `edadFueraDeFormato_rechazaTexto` |
| Red · HTTP 200 y 500 | `RetrofitPerfilRepositoryTest` | `respuesta200_convierteJsonEnPerfil`, `respuesta500_devuelveErrorHttpSinRomperElRepositorio` |

La [trazabilidad de Perfil](Trazabilidad-Sprint-2) vincula los métodos con sus casos,
requisitos, historia US06, Issue del incremento y evidencias. Los resultados
históricos de pruebas reales contra Railway se conservan con sus fechas originales;
no se consideran reejecutados por estas suites simuladas.

## Pruebas de pantalla en Android · 14/10/2026

**9 tests aprobados, 0 fallos, 0 errores y 0 omitidos**, ejecutados en un Samsung
SM-A217M físico, Android 12/API 31. La suite usa HTTP interceptado y datos
sintéticos: no escribe en Railway ni acredita persistencia en MySQL.

- [Descargar reporte HTML, XML y captura real](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/raw/76cf03f6c678deb7ccaf1ab8ddc296e705765f7c/evidencias/ui-2026-10-14/reporte-y-captura.zip).
- [Ficha de ejecución, comando y límites](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/blob/76cf03f6c678deb7ccaf1ab8ddc296e705765f7c/evidencias/ui-2026-10-14/ejecucion.json).
- [Resultado XML original](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/blob/76cf03f6c678deb7ccaf1ab8ddc296e705765f7c/evidencias/ui-2026-10-14/resultados-junit/TEST-Perfil-Android12.xml).

Descomprimir y abrir `reporte-gradle/index.html`. El XML registra
`2026-10-15T00:14:59` en UTC: corresponde al **14/10 a las 21:14:59 de Argentina**.
El código probado es `d8e50c01cee3873e6bddd28ffce495bc87f60997`, sin cambios de código
posteriores durante la ejecución; el HEAD al ejecutar era `5a62da5` (solo evidencias).

| Casos | Verificación | Resultado |
|---|---|---|
| TC-PER-UI-01 | Guardado con Espresso, ActivityScenarioRule, PerfilScreen y AccessibilityChecks | PASS; captura real |
| TC-PER-UI-02 y 06 | Etiquetas, encabezado, región de estado, altura de Volver y contraste de Guardar | PASS; reporte y XML |
| TC-PER-UI-03 | Recreación de Activity conserva edición y evita PUT duplicados | PASS; reporte y XML |
| TC-PER-UI-04, 08 y 09 | Errores HTTP 500/400, datos conservados y reintentos | PASS; reporte y XML |
| TC-PER-UI-05 y 07 | Edad fuera de rango y bloqueo de edición ante HTTP 401 simulado | PASS; reporte y XML |

![Captura real del Samsung: perfil guardado con datos simulados](https://raw.githubusercontent.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/76cf03f6c678deb7ccaf1ab8ddc296e705765f7c/evidencias/ui-2026-10-14/TC-PER-UI-01-guardado.png)

La captura corresponde solo a TC-PER-UI-01. No existen capturas individuales de los
otros ocho casos: se acreditan mediante su nombre y resultado en el HTML/XML.
`AccessibilityChecks.enable().setRunChecksFromRootView(true)` no produjo errores
que hicieran fallar ese flujo. No equivale a una auditoría completa ni a ausencia
de advertencias.

### Incidencia del ejecutor de pruebas

UTP abortó antes de iniciar los tests por un `IllegalAccessError` entre clases
protobuf del entorno de Gradle. No fue un fallo de un caso de la aplicación.
Se ejecutaron correctamente los nueve tests con AndroidJUnitRunner directo y,
después, con Gradle utilizando el ejecutor anterior mediante el parámetro
`-Pandroid.experimental.androidTest.useUnifiedTestPlatform=false`.
Resultado de Gradle: `BUILD SUCCESSFUL in 2m 36s`.

El parámetro se aplicó solo a esa ejecución, no a la configuración del proyecto.
Es una alternativa documentada por [Android](https://developer.android.com/studio/releases/past-releases/as-bumblebee-release-notes?hl=en),
pero obsoleta en AGP 8.1; debe revisarse al actualizar herramientas, no perpetuarse
como solución de compatibilidad.

## Compilación y límites

Se ejecutó:

```powershell
.\gradlew.bat testDebugUnitTest assembleDebug assembleDebugAndroidTest --rerun-tasks --no-daemon --max-workers=2
```

Resultado: `BUILD SUCCESSFUL`, 61 tareas ejecutadas. La app debug y su APK de tests
compilan. Los avisos de APIs y funciones Gradle obsoletas siguen presentes.

| Verificación restante | Estado |
|---|---|
| Espresso, ActivityScenarioRule y Screen Object | PASS: TC-PER-UI-01 ejecutado en Samsung |
| AccessibilityChecks · ACC-01 | PASS limitado al flujo de Perfil ejecutado |
| Scanner en 3 pantallas e Issues · ACC-02 | PENDIENTE capturas y hallazgos reales |
| TalkBack, fuente ampliada y Appium | PENDIENTE evidencia real |
| Regresión de Perfil antes de integrar a develop | 9 tests de pantalla PASS, repetidos tras el PR #72; integrado por PR #73 |
| Login/registro reales, expiración remota y APK release | No validados por esta suite JVM |

La ejecución JVM de las 20:55 no tenía Android disponible; posteriormente se
conectó el Samsung y se ejecutó la suite instrumentada. Ambos registros se
conservan por separado. No se ejecutó SessionManagerInstrumentedTest ni se
validaron login/registro reales. El plan de pruebas de Ariel permanece sin cambios.
