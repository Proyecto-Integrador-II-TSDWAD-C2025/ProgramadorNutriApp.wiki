# Reportes de Testing · Sprint 2

[Testing Sprint 2](Testing-Sprint-2) · [Checklist de entrega](Documentación-y-entrega)

## Ejecución del 14/10/2026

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
| Integración | Código y evidencias publicados en la rama de trabajo; la refactorización de Perfil aún no está integrada en develop |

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

**PENDIENTE:** asociar estos métodos con el ID real del caso, historia e Issue en la
planilla oficial. Esta tabla no reemplaza esa trazabilidad ni acredita los aportes
de todos los integrantes. No se alteraron resultados históricos de la planilla.

## Compilación y límites

Se ejecutó:

```powershell
.\gradlew.bat testDebugUnitTest assembleDebug assembleDebugAndroidTest --rerun-tasks --no-daemon --max-workers=2
```

Resultado: `BUILD SUCCESSFUL`, 61 tareas ejecutadas. La app debug y su APK de tests
compilan. Los avisos de APIs y funciones Gradle obsoletas siguen presentes.

| Verificación restante | Estado |
|---|---|
| Espresso, ActivityScenarioRule y Screen Object | Preparados y compilados; PENDIENTE ejecución en Android |
| AccessibilityChecks · ACC-01 | Incluido en el flujo; PENDIENTE resultado de ejecución |
| Scanner en 3 pantallas e Issues · ACC-02 | PENDIENTE capturas y hallazgos reales |
| TalkBack, fuente ampliada y Appium | PENDIENTE evidencia real |
| Regresión de Perfil antes de integrar a develop | PENDIENTE prueba de pantalla |
| Login/registro reales, expiración remota y APK release | No validados por esta suite JVM |

`adb devices` no mostró un Android conectado. No se ejecutaron tests instrumentados
ni se generaron capturas de una aplicación que no fue ejecutada.
El plan de pruebas de Ariel permanece sin cambios.
