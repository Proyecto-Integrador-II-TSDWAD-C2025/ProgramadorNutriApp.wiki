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

Durante el Sprint 2 se amplía el Plan de Pruebas realizado en el Sprint 1.

En esta etapa se incorporan pruebas sobre la integración real de la aplicación Android con la API REST desarrollada en Django, además de pruebas de regresión para verificar que las funcionalidades aprobadas anteriormente continúen funcionando correctamente. :chatgpt-content-reference{index="0"}

## Alcance

Las pruebas incluyen:

- Login y registro con backend.
- Perfil de usuario.
- Mi Rutina.
- Mi Plan Alimenticio.
- Roles y permisos.
- Persistencia de datos.
- Seguridad de sesión.
- Comunicación HTTPS.
- Pruebas de regresión.
- Pruebas automatizadas.
- Appium.
- Accesibilidad.

## Estrategia

Se utilizan:

- Pruebas manuales.
- Pruebas unitarias con JUnit.
- Pruebas instrumentadas con AndroidJUnitRunner.
- Pruebas automatizadas del backend con Django TestCase.
- Pruebas de integración Android → API → MySQL.
- Pruebas End-to-End con Appium.

## Casos de Prueba

Se mantiene la misma estructura utilizada en Sprint 1:

**ID, Título, Descripción, Precondiciones, Datos de Prueba, Pasos, Resultado Esperado, Status, Prioridad, Etiquetas, Evidencia, Diseñado por, Ejecutado por, Fecha, Resultado Obtenido y Comentarios.** :chatgpt-content-reference{index="1"}

Los casos se encuentran documentados en la planilla:

**Planilla Test Case - NutriApp Sprint 2.xlsx**

## Evidencias actuales

- Backend Django: **25 tests — OK**
- Tests unitarios Android: **BUILD SUCCESSFUL**
- SessionManager instrumentado: **2 tests — OK**
- Perfil GET desde API: **PASS**
- Perfil PUT hacia API: **PASS**
- Persistencia en MySQL: **PASS**
- Comunicación HTTPS con Railway: **PASS**

## Estado actual

El Testing del Sprint 2 se encuentra **EN PROGRESO**.

Los casos restantes se ejecutarán cuando las funcionalidades de Login, Registro, Dashboard, Mi Rutina y Mi Plan Alimenticio estén integradas en `develop`.

Una vez finalizada la integración se realizarán también las pruebas de regresión, Appium y accesibilidad.