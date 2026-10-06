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

Durante el Sprint 2 se amplía el Plan de Pruebas realizado en el Sprint 1 de NutriApp.

En la primera entrega, el alcance del Testing estuvo centrado principalmente en la navegación entre Activities, la interfaz de usuario, los formularios y el correcto funcionamiento de las pantallas sin conexión real al backend.

En este Sprint 2, además de revalidar las funcionalidades ya aprobadas anteriormente, se incorporan pruebas de integración con la API REST desarrollada en Django, persistencia de datos en MySQL, autenticación, autorización, validaciones, seguridad de sesión y automatización de pruebas.

El objetivo principal es comprobar que la aplicación móvil funcione correctamente de forma integral y que la incorporación del backend no genere regresiones sobre las funcionalidades desarrolladas durante el Sprint 1.

---

## Alcance de las pruebas

Las pruebas del Sprint 2 abarcan los siguientes módulos y funcionalidades:

- Login y autenticación real contra la API.
- Registro de usuarios.
- Dashboard y navegación entre pantallas.
- Perfil de usuario.
- Rutinas y ejercicios asignados.
- Plan alimenticio y comidas.
- Persistencia de datos mediante API REST.
- Roles y permisos.
- Manejo seguro de la sesión y token.
- Comunicación HTTPS con el backend desplegado.
- Pruebas de regresión de funcionalidades del Sprint 1.
- Pruebas unitarias.
- Pruebas instrumentadas en Android.
- Pruebas de integración.
- Pruebas End-to-End mediante Appium.
- Pruebas de accesibilidad.

---

## Entorno de pruebas

| Componente | Tecnología / Herramienta |
|---|---|
| Aplicación móvil | Android nativo — Java |
| Backend | Django REST Framework |
| Base de datos | MySQL |
| Backend desplegado | Railway |
| Protocolo | HTTPS |
| Pruebas backend | Django TestCase / DRF APIClient |
| Pruebas Android | JUnit |
| Pruebas instrumentadas | AndroidJUnitRunner |
| Dispositivo físico | Samsung SM-A217M |
| Automatización E2E | Appium |

---

## Estrategia de Testing

Durante este Sprint se utilizan distintos niveles de prueba.

### Pruebas de regresión

Se vuelven a verificar funcionalidades aprobadas en el Sprint 1, principalmente navegación, interfaz y comportamiento de las Activities.

El objetivo es comprobar que la incorporación de la API REST y la persistencia de datos no hayan afectado funcionalidades previamente aprobadas.

### Pruebas de backend

Se ejecuta la suite automatizada desarrollada en Django para validar:

- Usuarios.
- Autenticación.
- Roles y permisos.
- Perfil.
- Rutinas.
- Planes alimenticios.
- Ejercicios y comidas completadas.
- Validaciones.
- Historial de peso.
- Cálculos nutricionales.

Comando utilizado:

`python manage.py test`

Resultado obtenido:

**25 tests ejecutados — 25 tests aprobados — OK**

Django utiliza una base de datos temporal durante estas pruebas, por lo que no se modifica la base de datos de producción desplegada en Railway.

### Pruebas unitarias Android

Se ejecutan pruebas locales mediante JUnit para validar componentes individuales de la aplicación móvil.

Comando utilizado:

`.\gradlew.bat testDebugUnitTest`

Se validaron, entre otros aspectos:

- Normalización de tokens.
- Rechazo de tokens vacíos.
- Generación correcta del encabezado de autenticación.
- Formato `Authorization: Token <token>`.

Resultado:

**BUILD SUCCESSFUL**

### Pruebas instrumentadas Android

Se realizaron pruebas que requieren componentes reales del sistema Android utilizando AndroidJUnitRunner sobre un dispositivo físico.

Se probó el funcionamiento de `SessionManager`, verificando:

- Almacenamiento del token.
- Recuperación del token.
- Normalización del valor almacenado.
- Reconocimiento de una sesión válida.
- Rechazo de tokens vacíos.

Dispositivo utilizado:

**Samsung SM-A217M**

Resultado:

**OK (2 tests)**

### Pruebas de integración

Se verifican flujos completos entre la aplicación móvil y el backend.

Un caso ya ejecutado corresponde al módulo Perfil:

`Android → Retrofit → HTTPS → Railway → Django → MySQL`

Se comprobó que el usuario pueda guardar su perfil mediante `PUT /api/perfil/` y posteriormente recuperar los mismos datos mediante `GET /api/perfil/`.

Resultado:

**PASS**

Esto permite comprobar que la información enviada desde Android se persiste correctamente en MySQL y vuelve a ser recuperada desde la API.

---

## Casos de prueba — Sprint 2

Para este Sprint se utiliza nuevamente la planilla de Test Cases definida por la cátedra.

Cada caso contiene:

**ID, Título, Descripción, Precondiciones, Datos de Prueba, Pasos, Resultado Esperado, Status, Prioridad, Etiquetas, Evidencia, Diseñado por, Ejecutado por, Fecha de Ejecución, Resultado Obtenido y Comentarios.**

La nueva planilla conserva los casos del Sprint 1 y agrega casos correspondientes a:

| Módulo | Tipo de pruebas |
|---|---|
| Login | Autenticación, credenciales inválidas y regresión |
| Registro | Creación de usuario, validaciones y regresión |
| Dashboard | Navegación y cierre de sesión |
| Perfil | GET, PUT, validaciones y regresión |
| Mi Rutina | Consulta de rutina y registro de ejercicios |
| Plan Alimenticio | Consulta de plan y registro de comidas |
| Seguridad | Autenticación, roles, contraseñas, token y HTTPS |
| E2E | Flujo completo mediante Appium |
| Accesibilidad | Revisión de las pantallas principales |

Los casos que todavía dependen de funcionalidades en desarrollo permanecen con estado **PENDIENTE** y serán ejecutados una vez que las correspondientes ramas sean integradas en `develop`.

---

## Evidencias obtenidas

Hasta el momento se registraron las siguientes evidencias de Testing del Sprint 2:

| Evidencia | Resultado |
|---|---|
| Suite automatizada backend Django | 25 tests — OK |
| Pruebas unitarias Android | BUILD SUCCESSFUL |
| Pruebas instrumentadas SessionManager | 2 tests — OK |
| Guardado del Perfil mediante API | PASS |
| Recuperación del Perfil desde API | PASS |
| Autenticación de endpoints protegidos | PASS |
| Validación de roles y permisos | PASS |
| Almacenamiento seguro de sesión Android | PASS |
| Comunicación Android → Railway mediante HTTPS | PASS |

Las capturas y resultados correspondientes se adjuntan como evidencia de ejecución de los Test Cases.

---

## Pruebas pendientes

Una vez finalizada la integración de todas las funcionalidades móviles se realizarán:

- Reejecución completa de los casos del Sprint 1 como pruebas de regresión.
- Login real desde Android.
- Registro real desde Android.
- Integración completa de Mi Rutina.
- Integración completa de Mi Plan Alimenticio.
- Flujo completo Registro → Login → Perfil → Rutina → Plan.
- Automatización End-to-End con Appium.
- Pruebas de accesibilidad.
- Ejecución final de todas las pruebas sobre la rama integrada.

---

## Criterios de aceptación

Se considera aprobado el Testing del Sprint 2 cuando:

1. Los casos de prueba correspondientes a las funcionalidades integradas hayan sido ejecutados.
2. Las funcionalidades críticas no presenten errores bloqueantes.
3. Los casos que resulten FAIL cuenten con evidencia y descripción de la causa.
4. Las pruebas automatizadas del backend finalicen correctamente.
5. Las pruebas Android unitarias e instrumentadas sean ejecutadas correctamente.
6. Se realicen las pruebas de regresión correspondientes al Sprint 1.
7. Se incorporen evidencias de Appium y accesibilidad.
8. Los resultados finales sean documentados en la Wiki y en la Planilla de Test Cases.

---

## Planilla de Test Cases

La planilla utilizada para el Sprint 2 conserva la documentación correspondiente al Sprint 1 e incorpora nuevos casos para las funcionalidades conectadas al backend.

**Archivo:** `Planilla Test Case - NutriApp Sprint 2.xlsx`

El estado de cada caso se actualizará a medida que las funcionalidades sean integradas y probadas.

---

## Estado actual

El proceso de Testing del Sprint 2 se encuentra **EN PROGRESO**.

Actualmente ya se validaron correctamente la suite automatizada del backend, las pruebas unitarias Android, las pruebas instrumentadas de sesión y la integración completa del módulo Perfil.

Los módulos restantes serán probados progresivamente a medida que cada integrante complete y mergee su funcionalidad en la rama `develop`.