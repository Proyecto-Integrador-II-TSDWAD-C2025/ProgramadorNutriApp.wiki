# Testing — NutriApp — Sprint 1

## 1. Resumen
Este apartado documenta el proceso de testing del Sprint 1 del proyecto NutriApp: el Plan de Pruebas inicial, el diseño y ejecución de los 12 casos de prueba (2 por integrante) y el reporte de bugs encontrados durante la ejecución.

## 2. Documentos

**Plan de Pruebas** — alcance, historias de usuario, criterios de aceptación y estrategia de testing
[Ver documento](https://drive.google.com/file/d/1Qos0cnZk1Lb0NkQ_ibW_BIWF8i_u8Hds/view?usp=sharing)

**Planilla de Test Cases** — diseño, ejecución y resultados de los 12 casos de prueba
[Ver planilla](https://docs.google.com/spreadsheets/d/1AW6dkT5VOpjQKgdY5jqfWcHJELs9N05n/edit?usp=sharing&ouid=115913515134276250300&rtpof=true&sd=true)

## 3. Módulos probados y estado

| Integrante | Módulo | Casos | Estado |
|---|---|---|---|
| Ariel Fernandez | Contacto / Mi Plan Alimenticio | 2 | ✅ Ejecutado — 2 PASS |
| Fernando Andreoli | Login | 2 | ✅ Ejecutado — 2 PASS |
| Johana Vanessa Acosta | Registro | 2 | ✅ Ejecutado — 2 PASS |
| Catalina Rodas | Dashboard | 2 | ✅ Ejecutado — 2 PASS |
| Tomás Nieto | Mi Rutina | 2 | ✅ Ejecutado — 2 PASS |
| Pablo Romero | Perfil | 2 | ✅ Ejecutado — 2 PASS |

**Resultado general: 12/12 casos ejecutados, 12/12 PASS.**

## 4. Criterios de aceptación del Sprint
Se considera aprobado el Sprint 1 de Testing cuando:
- Los 12 casos de prueba estén diseñados y ejecutados
- Al menos el 80% tenga status PASS
- Los casos con status FAIL cuenten con evidencia y comentario explicando la causa

## 5. Reporte de Bugs
No se registraron bugs durante la ejecución de los 12 casos de prueba del Sprint 1 (12/12 PASS).

## 6. Entorno de pruebas
- Dispositivo: Android físico (mínimo API 24)
- Android Studio Giraffe | 2022.3.1
- Repositorio: ProgramadorNutriApp, rama develop

# Testing — Sprint 2

## Plan de Pruebas

Durante el Sprint 2 se continúa el trabajo de Testing realizado en el Sprint 1.

En esta etapa se incorporan pruebas sobre la integración real de la aplicación Android con la API REST desarrollada en Django y la base de datos remota.

También se vuelven a ejecutar funcionalidades aprobadas en el Sprint 1 para verificar que la integración con el backend no haya generado errores o regresiones.

## Alcance de las pruebas

Durante este Sprint se evalúan:

- Login y registro de usuarios.
- Dashboard y navegación.
- Perfil de usuario.
- Mi Rutina.
- Mi Plan Alimenticio.
- Integración Android con API REST.
- Persistencia de datos.
- Roles y permisos.
- Seguridad de sesión.
- Pruebas de regresión.
- Accesibilidad.
- Automatización mediante Appium.

## Enfoque de pruebas

Se utilizan pruebas manuales y automatizadas.

Las pruebas incluyen:

- Pruebas funcionales.
- Pruebas de regresión.
- Pruebas de integración.
- Pruebas unitarias Android.
- Pruebas instrumentadas Android.
- Pruebas automatizadas del backend.
- Pruebas de accesibilidad.
- Pruebas End-to-End con Appium.

## Casos de Prueba

Se mantiene la misma estructura de Test Cases utilizada durante el Sprint 1.

Los casos se documentan indicando:

**ID, Título, Descripción, Precondiciones, Datos de Prueba, Pasos, Resultado Esperado, Status, Prioridad, Etiquetas, Evidencia, Diseñado por, Ejecutado por, Fecha de Ejecución, Resultado Obtenido y Comentarios.**

Los casos que dependen de funcionalidades todavía no integradas permanecen con estado **PENDIENTE** hasta que puedan ser ejecutados sobre la versión integrada.

## Evidencias actuales

Actualización verificada al **12/10/2026**, tras integrar el PR móvil #62:

| Prueba | Resultado y alcance |
|---|---|
| Backend Django | **40/40 PASS**, repetidos el 12/10 en SQLite aislado; no valida MySQL de producción |
| Unitarias Android | **31/31 PASS** |
| Funcionales instrumentadas de Perfil | **6/6 PASS**, dos ejecuciones en Samsung SM-A217M/Android 12; HTTP simulado, sin Railway |
| Ampliación de Perfil en PR #64, desde feature/PabloRomero | **8/8 PASS** dos veces (6 funcionales + 2 estructurales); propuesta todavía no integrada a develop |
| SessionManager instrumentado | Antecedente documentado: **2/2 PASS**; no repetido en esta actualización |
| Perfil/API, MySQL y HTTPS | PASS declarado en el registro anterior; falta repetir y enlazar evidencia sobre la versión final |

[Registro de Perfil](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/blob/develop/docs/EVIDENCIA_PERFIL_DISPOSITIVO_2026-10-12.md)
y [salida real del runner](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/blob/develop/docs/PERFIL_ANDROIDJUNIT_2026-10-12.txt).
Los tests de pantalla no reemplazan Appium, TalkBack ni integración con MySQL.

## Estado actual

El Testing del Sprint 2 se encuentra **EN PROGRESO**.

Las pruebas restantes se completarán a medida que las funcionalidades de los distintos módulos sean integradas en la rama `develop`.

Al finalizar la integración se ejecutarán también las pruebas de regresión completas, accesibilidad y automatización con Appium.

---

## Documentación

- [Planilla Test Case — Sprint 2](https://drive.google.com/file/d/16tmCbjcoSpipI8RmOmbiR8WhEJBT160I/view?usp=sharing)
- [Evidencia ejecutada de Perfil](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/blob/develop/docs/EVIDENCIA_PERFIL_DISPOSITIVO_2026-10-12.md)
- [Plan de Pruebas — Sprint 2](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/blob/f7de7756ce48a63f4baf7156b9a5f2e78164650a/docs/PLAN_PRUEBAS_SPRINT2.md)
- [Guía/checklist de accesibilidad de Perfil](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/blob/f7de7756ce48a63f4baf7156b9a5f2e78164650a/docs/ACCESIBILIDAD_PERFIL.md)
- [Evidencia de las ocho pruebas de Perfil](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/blob/f7de7756ce48a63f4baf7156b9a5f2e78164650a/docs/EVIDENCIA_ACCESIBILIDAD_PERFIL_2026-10-12.md)
- Evidencia manual de accesibilidad: **PENDIENTE**, no ejecutada; no confundir con revisión XML o tests funcionales.
- Evidencia Appium: **PENDIENTE**, depende del login real y de revisar entorno/selectores.

El plan, la guía y la ampliación de Perfil están publicados para revisión en
el [PR #64](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/pull/64),
desde `feature/PabloRomero`, todavía sin mergear. Reemplaza al PR #63, cerrado
sin merge. Los enlaces fijan el commit para conservar trazabilidad.

Por caso, adjuntar commit/APK, dispositivo, fecha, ejecutor, resultado y evidencia
sin credenciales ni datos personales reales. Conservar los fallos y bloqueos;
no marcar PASS a partir de una compilación exitosa.
