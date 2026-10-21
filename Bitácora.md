# Bitácora del proyecto

[Inicio](Home) · [Sprint 1](Sprint-1) · [Sprint 2](Sprint-2)

Registro de las ceremonias Scrum, decisiones y acuerdos de NutriApp. Las actas originales se conservan desplegables; los resultados de pruebas se consultan en [Testing](Testing).

## Sprint 1

| Ceremonia | Fecha registrada | Síntesis |
|---|---|---|
| Planning | 04/09/2026 | Selección de historias, distribución del trabajo y estimación de la maqueta navegable. |
| Daily | 08, 10 y 11/09/2026 | Identidad visual, organización de pantallas, seguridad y primeras pruebas. |
| Review | 15/09/2026 | Presentación del incremento y registro de la integración con el backend como pendiente. |
| Retrospective | 16/09/2026 | Comunicación, estimaciones y necesidad de anticipar la documentación de API. |
| Refinamiento | 15/09/2026 | Estimaciones y dependencias para la continuidad del proyecto. |

<details>
<summary>Consultar actas originales del Sprint 1</summary>

### Sprint Planning (Planificación del Sprint)

**Fecha:** 04/09/2026

**Asistentes:**
- Product Owner: ISPC
- Scrum Master: Catalina Rodas
- Equipo de Desarrollo: Ariel Fernandez, Fernando Andreoli, Johana Acosta, Tomás Nieto, Pablo Romero

**Objetivo del Sprint:**
Desarrollar las funcionalidades base de navegación y acceso de NutriApp: pantalla de bienvenida, login, registro, dashboard y las secciones principales (rutina, plan alimenticio, perfil, contacto), dejando la app navegable de punta a punta para la Evidencia de Aprendizaje 5.

#### Registro de Actividades

- **Selección del Backlog:** el Product Owner presentó las historias de usuario priorizadas para este Sprint. El equipo analizó y aceptó un total de 8 (ocho) historias.
- **Definición del Objetivo del Sprint:** el equipo definió y acordó el objetivo principal del Sprint 1.
- **Estimación de Tareas:** el equipo diferenció las historias de usuario en tareas técnicas y estimó el esfuerzo necesario para completarlas.
- **Acuerdo de compromiso:** el equipo se comprometió a completar las tareas.

#### Historias de Usuario seleccionadas para el Sprint

| ID | Historia de Usuario | Prioridad | Responsable | Estimación (Planning Poker) |
|----|---------------------|-----------|-------------|------------------------------|
| US01 | Pantalla de bienvenida (Splash) | Alta | Ariel Fernandez | 2 |
| US02 | Iniciar sesión con email y contraseña | Crítica | Fernando Andreoli | 5 |
| US03 | Registro de usuario nuevo | Crítica | Johana Acosta | 3 |
| US04 | Resumen de actividad (Dashboard) | Alta | Catalina Rodas | 2 |
| US05 | Ver rutina de ejercicios asignada | Media | Tomás Nieto | 3 |
| US06 | Ver y gestionar información personal (Perfil) | Media | Pablo Romero | 2 |
| US07 | Ver plan alimenticio del día | Media | Ariel Fernandez | 5 |
| US08 | Formulario de contacto | Baja | Ariel Fernandez | 1 |

**Velocity comprometido para el Sprint 1:** 23 puntos

#### Criterios de aceptación acordados

- Cada Activity/pantalla debe permitir volver a la Activity padre (Dashboard) sin cerrar la sesión.
- El login y registro deben validar los campos obligatorios antes de enviar la solicitud al backend.
- Las secciones de rutina y plan alimenticio deben mostrar datos reales traídos desde la API (no datos hardcodeados).

#### Riesgos identificados

- Posible retraso si la documentación de la API del backend no está lista antes de empezar la integración.
- US07 (Plan Alimenticio) es la historia con más incertidumbre técnica del sprint.

#### Acuerdos del equipo

- Reuniones Daily de seguimiento durante la semana.
- Cada integrante trabaja en su rama `feature/<nombre>` y abre Pull Request a `develop` al terminar su historia.

---

### Daily Scrum (Reunión Diaria)

**Frecuencia:** Diaria (durante el Sprint)
**Asistentes:** Equipo de Desarrollo (Opcional: Scrum Master)
**Formato:** Grupo de WhatsApp/Discord durante 10 min

Se realizó la Daily Scrum todos los días, donde cada miembro del equipo respondió a las tres preguntas clave:
1. ¿Qué hice ayer para ayudar al equipo a alcanzar el objetivo del Sprint?
2. ¿Qué haré hoy para ayudar al equipo a alcanzar el objetivo del Sprint?
3. ¿Veo algún impedimento que me esté obstaculizando a mí o al equipo alcanzar el objetivo del Sprint?

#### Registro de Daily — 08/09/2026

**Participantes:** Johana Acosta, Fernando Andreoli, Ariel Fernandez, Tomás Nieto, Pablo Romero, Catalina Rodas
**Plataforma:** Discord

**Temas tratados:**
- Definición de identidad visual: se detalló y acordó la paleta de colores, el logotipo, la tipografía y la fuente Inter que se emplearán en el proyecto.

**Próximos pasos:**
- Dividir y asignar las tareas correspondientes al Sprint 1.

---

#### Registro de Daily — 10/09/2026

**Participantes:** Johana Acosta, Fernando Andreoli, Ariel Fernandez, Tomás Nieto, Pablo Romero, Catalina Rodas
**Plataforma:** Discord
**Tema principal:** División y asignación de tareas del Sprint 1 (adaptadas al dominio real de NutriApp)

**Reparto de actividades asignadas:**

| Integrante | Activity NutriApp | Clase Java |
|---|---|---|
| Ariel Fernandez | Splash + Contacto + Mi Plan Alimenticio | `SplashActivity.java`, `ContactoActivity.java`, `MiPlanAlimenticioActivity.java` |
| Fernando Andreoli | Login | `LoginActivity.java` |
| Johana Vanessa Acosta | Registro | `RegisterActivity.java` |
| Catalina Rodas | Dashboard | `DashboardActivity.java` |
| Tomás Nieto | Mi Rutina | `MiRutinaActivity.java` |
| Pablo Romero | Perfil | `PerfilActivity.java` |

**Próximos pasos:**
- Seguimiento del avance en la codificación de las activities asignadas y revisión de posibles bloqueantes.

---

#### Registro de Daily — 11/09/2026 (Ciberseguridad)

**Participantes:** Johana Acosta, Fernando Andreoli, Ariel Fernandez, Tomás Nieto, Pablo Romero, Catalina Rodas
**Plataforma:** Discord
**Tema principal:** División y asignación de tareas del Sprint 1 (proyecto NutriApp)

**Actividades realizadas:**
- Se completaron las tareas relacionadas con Ciberseguridad.
- Se aplicaron los requerimientos y buenas prácticas solicitados (validación de datos, protección de rutas, manejo seguro de sesiones o encriptación, según corresponda) para blindar el sistema frente a vulnerabilidades básicas.

---

#### Registro de Daily — 11/09/2026 (Testing)

**Participantes:** Johana Acosta, Fernando Andreoli, Ariel Fernandez, Tomás Nieto, Pablo Romero, Catalina Rodas
**Plataforma:** Discord
**Tema principal:** División y asignación de tareas del Sprint 1 (proyecto NutriApp)

**Actividades realizadas:**
- Se ejecutó la batería de pruebas de testing sobre las funcionalidades desarrolladas e integradas. Se registró en planilla de Excel.
- Se verificó el correcto funcionamiento de los flujos principales, se identificaron y documentaron algunos detalles menores, y se validó que el sistema cumpla con los estándares de calidad esperados antes de su entrega o despliegue (captura de pantalla).

---

### Sprint Review (Revisión del Sprint)

**Fecha:** 15/09/2026
**Asistentes:** Product Owner (ISPC), Scrum Master (Catalina Rodas), Equipo de Desarrollo (Johana Acosta, Fernando Andreoli, Ariel Fernandez, Tomás Nieto, Pablo Romero)

#### Registro de Actividades

**Demostración de Incremento:** el equipo presentó el incremento del producto funcional completado durante el Sprint 1. Se demostraron las siguientes funcionalidades:
- Pantalla de Registro de Usuario con validaciones.
- Pantalla de Inicio de Sesión con recuperación de contraseña.

**Feedback de Stakeholders:** los stakeholders probaron la aplicación y proporcionaron retroalimentación valiosa.
> El flujo de registro es intuitivo, pero la validación del email es muy estricta.

**Evaluación del Objetivo:** se discutió si se logró el objetivo del Sprint 1.

**Estado del Incremento:**
- [ ] El incremento cumple con la Definición de Hecho (DoD).
- [x] El incremento NO cumple completamente con la Definición de Hecho (DoD). Pendiente: aún no se conecta con el backend.

---

### Sprint Retrospective (Retrospectiva del Sprint)

**Fecha:** 16/09/2026
**Asistentes:** Product Owner (ISPC), Scrum Master (Catalina Rodas), Equipo de Desarrollo (Johana Acosta, Fernando Andreoli, Ariel Fernandez, Tomás Nieto, Pablo Romero)

#### Registro de Actividades

El equipo analizó su desempeño durante el Sprint 1 utilizando la técnica "Lo que salió bien / Lo que podemos mejorar / Acciones de mejora":

| Lo que hicimos bien (A seguir haciendo) | Lo que podemos mejorar (Problemas / Retos) | Acciones de mejora (Próximo Sprint) |
|---|---|---|
| La comunicación diaria fue fluida y efectiva. | La estimación de historias fue demasiado optimista. | Dividir las historias de usuario en tareas más pequeñas antes de estimar. |
| Se completó el 90% de las tareas comprometidas. | Hubo retrasos en la integración de la API debido a falta de documentación. | Solicitar la documentación de la API antes de iniciar el desarrollo. |

---

### Sprint Poker (Planning Poker / Refinamiento)

**Fecha:** 15/09/2026
**Asistentes:** Product Owner (ISPC), Scrum Master (Catalina Rodas), Equipo de Desarrollo (Johana Acosta, Fernando Andreoli, Ariel Fernandez, Tomás Nieto, Pablo Romero)

#### Registro de Actividades

- El equipo realizó sesiones de estimación para las historias de usuario que formarán parte de futuros Sprints.
- Se utilizaron técnicas de estimación ágil (como la secuencia de Fibonacci) para asignar puntos de historia a cada ítem del Backlog refinado.
- Se aclararon dudas y se afinaron los detalles de las historias de usuario con el Product Owner.

#### Resultados de la Sesión

- Se refinaron y estimaron 8 (ocho) historias de usuario para el Sprint 2.
- Se identificaron dependencias y riesgos técnicos para las próximas funcionalidades.

**Responsable del Registro:** Catalina Rodas — Scrum Master

#### Consenso — Planning Poker Sprint 1

| ID | Historia de Usuario | Puntuación por integrante |
|----|---------------------|------------------------------|
| US01 | Como usuario quiero ver una pantalla de bienvenida al iniciar la app, para reconocer la marca antes de acceder al sistema. | Ariel=2, Fernando=1, Johana=2, Catalina=1, Tomás=1, Pablo=2 |
| US02 | Como usuario quiero iniciar sesión con mi email y contraseña, para acceder a las funcionalidades personalizadas de la app. | Ariel=1, Fernando=1, Johana=1, Catalina=1, Tomás=2, Pablo=1 |
| US03 | Como usuario nuevo quiero registrarme con mis datos, para crear una cuenta en la aplicación. | Ariel=8, Fernando=5, Johana=5, Catalina=5, Tomás=5, Pablo=5 |
| US04 | Como usuario logueado quiero ver un resumen de mi actividad, para acceder rápidamente a las demás secciones de la app. | Ariel=5, Fernando=5, Johana=5, Catalina=3, Tomás=5, Pablo=3 |
| US05 | Como usuario quiero ver mi rutina de ejercicios asignada, para saber qué entrenamiento realizar. | Ariel=3, Fernando=3, Johana=3, Catalina=2, Tomás=3, Pablo=2 |
| US06 | Como usuario quiero ver y gestionar mi información personal, para mantener mis datos actualizados. | Ariel=2, Fernando=2, Johana=2, Catalina=2, Tomás=2, Pablo=2 |
| US07 | Como usuario quiero ver mi plan alimenticio del día, para conocer las comidas recomendadas. | Ariel=3, Fernando=3, Johana=3, Catalina=3, Tomás=3, Pablo=3 |
| US08 | Como usuario quiero enviar una consulta desde un formulario de contacto, para comunicarme con el equipo de NutriApp. | Ariel=2, Fernando=2, Johana=3, Catalina=2, Tomás=2, Pablo=3 |

**Velocity total del Sprint 1:** 23 puntos
*(Cálculo: 5 + 3 + 5 + 3 + 2 = 23)*

---

</details>

## Sprint 2

| Ceremonia | Fecha registrada | Síntesis |
|---|---|---|
| Planning | 28/09/2026 | Integración con Retrofit, autenticación, CRUD y criterios de permisos. |
| Daily | Semanas del 28/09 al 13/10/2026 | Modelos, endpoints, pantallas y preparación de pruebas y entrega. |
| Review | 12/10/2026 | Presentación de autenticación, gestión de datos, rutinas y alimentación. |
| Retrospective | Fecha no consignada en el acta | Mejorar la coordinación de contratos JSON y mantener PRs pequeños. |

[Tablero de retrospectiva](https://ideaboardz.com/for/Nutriapp/5836314).

<details>
<summary>Consultar actas originales del Sprint 2</summary>

### Sprint Planning

**Fecha de inicio:** 28/09/2026

**Integrantes:**
- Johana Acosta
- Fernando Andreoli
- Ariel Fernandez
- Tomas Nieto
- Catalina Rodas
- Pablo Romero

**Plataforma empleada:** Discord

**Objetivo:**

Definir la arquitectura de red con Retrofit, distribuir los módulos de autenticación y las operaciones CRUD entre los integrantes del equipo, y establecer los criterios de validación de seguridad (IDOR, HTTP 401 y HTTP 403).

---

### Daily Scrum (Resumen de Seguimiento)

#### Semana 1: Del 28/09/2026 al 04/10/2026

**Integrantes:** Johana Acosta, Fernando Andreoli, Ariel Fernandez, Tomas Nieto, Catalina Rodas y Pablo Romero.

**Plataforma empleada:** No especificada.

**Actividades realizadas:**
- Integración de la infraestructura base mediante Pull Requests (PR) en la rama `develop`.
- Primeras pruebas de conexión con Django REST.
- Estructuración de modelos de datos compartidos.

#### Semana 2: Del 05/10/2026 al 09/10/2026

**Integrantes:** Johana Acosta, Fernando Andreoli, Ariel Fernandez, Tomas Nieto, Catalina Rodas y Pablo Romero.

**Plataforma empleada:** Discord

**Actividades realizadas:**
- Desarrollo de pantallas de autenticación.
- Consumo de endpoints para planes, usuarios y rutinas.
- Validación cruzada de roles y permisos.

#### Semana 3: Del 10/10/2026 al 13/10/2026

**Integrantes:** Johana Acosta, Fernando Andreoli, Ariel Fernandez, Tomas Nieto, Catalina Rodas y Pablo Romero.

**Plataforma empleada:** Discord

**Actividades realizadas:**
- Ejecución de pruebas funcionales.
- Automatización de pruebas mediante Appium.
- Resolución de incidencias de accesibilidad.
- Generación y empaquetado del APK Release.

---

### Sprint Review

**Fecha:** 12/10/2026

#### Demostración del Incremento

Durante la revisión del Sprint se presentaron las siguientes funcionalidades:

1. **Autenticación y seguridad**
   - Login seguro con persistencia de token.
   - Redirección de usuarios según sus roles.

2. **Gestión de usuarios y planes**
   - Consumo en vivo de las operaciones CRUD de usuarios y planes.
   - Implementación de los estados de interfaz (UI): carga, éxito, vacío y error.

3. **Módulos funcionales**
   - Integración del módulo de rutinas.
   - Integración del módulo de planes alimenticios.
   - Prevención de solicitudes duplicadas.

4. **Pruebas automatizadas**
   - Ejecución exitosa del *smoke test* automatizado mediante Appium.

---

### Sprint Retrospective (Idea Board)

**Tablero de retrospectiva:** [Ver IdeaBoardz de Nutriapp](https://ideaboardz.com/for/Nutriapp/5836314)

#### Conclusiones principales

**🟢 Lo positivo**
- La base común integrada en la rama `develop` permitió evitar conflictos importantes durante la conexión de los servicios mediante Retrofit.

**🟡 Aspectos a mejorar**
- Sincronizar de manera más temprana los contratos JSON con el backend para facilitar y acelerar el desarrollo en paralelo.

**🔵 Acciones de mejora**
- Mantener Pull Requests pequeños y frecuentes para agilizar la revisión de código.

---

</details>

Las actas conservan las declaraciones del equipo en cada ceremonia. La mención de una prueba en un acta se contrasta con su [reporte de ejecución](Resultados-y-evidencias); Appium sigue sin reporte vinculado en la documentación revisada.
