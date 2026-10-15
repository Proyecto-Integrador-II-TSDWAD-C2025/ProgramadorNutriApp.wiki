# Trazabilidad · Sprint 2

[Testing Sprint 2](Testing-Sprint-2) · [Reportes y capturas](Reportes-de-Testing-Sprint-2)

## Planilla oficial editable

[Abrir casos y trazabilidad en Google Sheets](https://docs.google.com/spreadsheets/d/1GdLyngvUkjq4eWV24LxXn83cLdkSiwc7i22htZQwHVQ/edit).
Se creó una copia nativa con las 19 pestañas, valores y fórmulas del archivo del
equipo. Cualquier persona con el vínculo puede editar, igual que en el original.
No cargar contraseñas, tokens ni datos personales reales.

El [Excel original con macros](https://drive.google.com/file/d/16tmCbjcoSpipI8RmOmbiR8WhEJBT160I/view)
se conserva sin modificar como antecedente. Las macros no se trasladaron.
Desde este cierre, completar nuevos resultados en la copia nativa para evitar
dos versiones divergentes. Las pestañas del Sprint 1 se conservan como historia.

## Cierre verificado de Perfil · 14/10/2026

En `S2_Perfil`, filas 10–39, cada caso automatizado tiene:
**Capa → Clase#método → Requisito → Historia → Versión probada → Issue**
(columnas Q–V), además de resultado, fecha y evidencia.

| Grupo | Casos | Evidencia de la última ejecución |
|---|---|---|
| ViewModel | TC-PER-AUT-01 a 06 | 6 PASS; JVM con repositorio simulado |
| Validador | TC-PER-AUT-07 a 14 | 8 PASS; JVM |
| Repositorio HTTP | TC-PER-AUT-15 a 18 | 4 PASS; MockWebServer |
| Errores por campo | TC-PER-AUT-19 a 21 | 3 PASS; JVM |
| Pantalla de Perfil | TC-PER-UI-01 a 09 | 9 PASS; Samsung Android 12/API 31, HTTP interceptado |

La historia es [US06 · #32](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/issues/32),
antecedente del Sprint 1; el incremento corresponde a
[Módulo de Perfil de Usuario · #55](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/issues/55),
del milestone Sprint 2. Vincular estos Issues no los cierra automáticamente.

Código probado: `d8e50c01cee3873e6bddd28ffce495bc87f60997`.
Evidencias JVM: commit `5a62da5`; Android: commit `76cf03f`.
Publicados en `feature/PabloRomero` e integrados a `develop` mediante el
[PR #73](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/pull/73)
el 14/10 a las 23:27 de Argentina. No se modificó `main`.

Después de incorporar el PR #72 se repitieron **45 tests JVM y 9 tests Android**, todos
PASS, sobre `1aaf993f056bb958a47d941977ae618048e07d3e`. La ejecución combinada,
los reportes y la captura nueva están en
[Reportes de Testing](Reportes-de-Testing-Sprint-2#integración-validada-en-develop--14102026).
Commit integrado en `develop`: `aad7324cc1af19f104bcb7b825acd41599c812bd`.
Los registros previos de la planilla conservan sus versiones históricas; no se
reescribieron como si hubieran sido pruebas nuevas del APK de entrega.

En `S2_Automatizados`, EV-MOV-JVM-20261014 y EV-PER-UI-20261014 contienen los
reportes descargables y las capturas. Los resultados anteriores del 13/10 y los
casos históricos contra Railway conservan su contexto; no se acreditó una nueva
ejecución contra Railway mediante tests simulados.

## Mínimo local y de red: localización de métodos

| Caso | Clase#método |
|---|---|
| TC-PER-AUT-01 | PerfilViewModelTest#respuestaValida_publicaPerfilListo |
| TC-PER-AUT-02 | PerfilViewModelTest#respuesta500_publicaErrorSinPerfil |
| TC-PER-AUT-07 | ValidacionPerfilTest#edadValida_aceptaValorInterior |
| TC-PER-AUT-08 | ValidacionPerfilTest#edadVacia_rechazaCampoObligatorio |
| TC-PER-AUT-09 | ValidacionPerfilTest#edadEnLimiteInferior_aceptaTrece |
| TC-PER-AUT-10 | ValidacionPerfilTest#edadFueraDeFormato_rechazaTexto |
| TC-PER-AUT-15 | RetrofitPerfilRepositoryTest#respuesta200_convierteJsonEnPerfil |
| TC-PER-AUT-16 | RetrofitPerfilRepositoryTest#respuesta500_devuelveErrorHttpSinRomperElRepositorio |
| TC-PER-UI-01 | PerfilFlujoTest#datosValidos_guardaPerfilYCapturaResultado |

Los nombres completos del paquete están en la planilla y en los XML. El flujo UI
utiliza ActivityScenarioRule y PerfilScreen, con AccessibilityChecks activado.

## Límites y pendientes del equipo

- Completar trazabilidad/evidencias faltantes de los demás módulos y los Issues
  específicos por código AUT/ACC exigidos por la aclaración docente. Esta matriz
  no certifica aportes individuales de todos los integrantes.
- Ejecutar Accessibility Scanner en tres pantallas y documentar hallazgos reales
  (ACC-02), además de las revisiones ampliadas de TalkBack y Appium que correspondan.
- Conservar el FAIL ya registrado en TC-MM-ACC-01 y el pendiente TC-MM-S2-05
  hasta que el responsable documente su resolución y reejecución.
- La integración de Perfil ya tiene PR y versión verificados. PENDIENTE vincular
  el APK de entrega y validar cambios posteriores. Un resultado de una versión
  anterior no valida automáticamente una nueva versión.

Se corrigió el rango del resumen de `S2_Plan`: antes contaba solo las filas 6–8;
ahora incluye 6–22, sin cambiar ningún resultado del equipo.
El resumen contiene **73 casos registrados: 65 PASS, 7 PENDIENTE y 1 FAIL** al
14/10/2026. Mezcla ejecuciones históricas y actuales: no representa 73 pruebas
recién ejecutadas ni un cierre global del Sprint 2. La planilla es editable y
estos conteos pueden cambiar.
