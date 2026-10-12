 # Evidencia Evaluativa 5 ‐Proyecto Integrador II‐ISPC
**NutriApp** es una aplicación móvil diseñada para brindar planes personalizados de nutrición y entrenamiento físico, adaptados a las necesidades de cada usuario. La plataforma tiene como objetivo principal ayudar a las personas a mejorar su salud y condición física, ya sea aumentando o disminuyendo su masa corporal, mediante recomendaciones específicas basadas en su perfil.

## Objetivo General

Desarrollar una aplicación móvil nativa en Android para la gestión nutricional mediante la arquitectura cliente-servidor, integrando prácticas estrictas de ciberseguridad y testing automatizado para garantizar una administración segura de roles y el acceso confiable a servicios de salud digital en la comunidad durante el año 2026.

## Objetivos Específicos

- **Persistencia y Arquitectura de Datos**: diseñar e implementar el modelo de base de datos relacional en el servidor, complementado con un esquema de almacenamiento local seguro en el dispositivo móvil que garantice la consistencia y persistencia de la información.
- **API REST y Seguridad Móvil**: consumir la API REST backend implementando protocolos de ciberseguridad robustos en el cliente Android (autenticación, comunicación cifrada mediante HTTPS y control de acceso basado en roles: Usuario, Administrador y Nutricionista).
- **Interfaz Gráfica e Interacción Asíncrona**: desarrollar la interfaz de usuario nativa en Android (XML/Material Design) integrando peticiones asincrónicas para ofrecer una experiencia fluida y reactiva al consumir los servicios web.
- **Aseguramiento de Calidad y Testing**: diseñar e implementar una suite de pruebas que asegure la estabilidad, resistencia ante fallos y la protección de datos sensibles.

## Equipo de Trabajo

- Johana Vanessa Acosta — Registro
- Fernando Andreoli — Login
- Ariel Fernandez — Splash, Contacto, Mi Plan Alimenticio (administración del repositorio)
- Tomás Nieto — Mi Rutina
- Catalina Rodas — Dashboard
- Pablo Romero — Perfil

## Identidad Visual

Paleta de colores: definida para mantener una estética profesional y limpia acorde al sector de salud y fitness.

Tipografía principal: Inter.

Logotipo oficial: integrado en la interfaz de la plataforma.

### Documento de Identidad Visual
[text](url)https://docs.google.com/document/d/1kr0aubSXeBxBL8iUS6k5N6zvKSnFim6EfBklBnnHtUE/edit?usp=sharing

## Stack Tecnológico

Las herramientas y tecnologías empleadas en el desarrollo del proyecto son:

Frontend / Vistas: Android (Activities / XML), HTML, CSS, JavaScript / Angular.

Backend: Python (Django / Django REST Framework).

Base de Datos: MySQL.

Control de Versiones: Git y GitHub.

Entorno de Desarrollo: Visual Studio Code / Android Studio.

Diseño e Identidad: Tipografía Inter, Paleta de colores institucional.

## Ciberseguridad

El proyecto implementa protocolos de seguridad robustos en la comunicación cliente-servidor y en la gestión de accesos, incluyendo autenticación de usuarios, comunicación cifrada mediante HTTPS y control de acceso basado en roles (Usuario, Administrador y Nutricionista).

### Documento de Ciberseguridad
[Ver documentación completa](https://docs.google.com/document/d/1G9ADx2zFCfAqvY7ie4OxKDWtXbEQtu4D/edit)

### Actualización técnica — Sprint 2 (12/10/2026)

La API actual usa **TokenAuthentication de DRF**, no JWT; no hay expiración
automática de 24 horas. Las referencias a JWT que aparecen en los registros
históricos no describen la implementación actual. Login/registro móviles
siguen pendientes de integración por sus responsables.

Perfil y su evidencia de seis pruebas de pantalla aprobadas están en `develop`
por el [PR #62](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/pull/62).
Ver [Testing actualizado](Testing). La integración no equivale a deploy,
accesibilidad manual aprobada ni APK final firmado.

Plan de pruebas, README y guía de seguridad/accesibilidad actualizados para
revisión en el [PR #64](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/pull/64),
desde `feature/PabloRomero` (reemplaza al PR #63, cerrado sin merge).
Incluye dos comprobaciones estructurales adicionales: **8/8 pruebas de Perfil
aprobadas dos veces** en dispositivo, con HTTP simulado. No acredita TalkBack
ni fuente ampliada; el PR sigue pendiente de integración.

# Avances individuales y de equipo — Sprint 1

# Avances individuales

### Ariel Fernandez — Desarrollador / Administrador del repositorio
**Historias asignadas:** Splash, Contacto, Mi Plan Alimenticio
- [ ] Splash: [pantalla de carga inicial con logo y transición a Login]
- [ ] Contacto: [formulario de contacto conectado a la Activity]
- [ ] Mi Plan Alimenticio: [ consumo de la API de planes desde el backend]
**Estado general:** [En progreso, no esta conectado con el backend]

### Fernando Andreoli — Desarrollador
**Historia asignada:** Login
- [ ] [pantalla de Login con validación de JWT contra el backend]
**Estado general:** [Completado]

### Johana Vanessa Acosta — Desarrolladora
**Historia asignada:** Registro
- [ ] [formulario de registro con validaciones de campos obligatorios]
**Estado general:** [ Completado]

### Catalina Rodas — Desarrolladora
**Historia asignada:** Dashboard
- [ ] DashboardActivity con navegación a Mi Rutina, Mi Plan Alimenticio, Perfil y Contacto
- [ ] Retorno a la Activity padre implementado según lo pedido en Sprint 1
- [ ] Diseño responsive y componentes reutilizables con Angular Material (frontend web)
**Estado general:** [En progreso (aun no se vincula el backend)]

### Tomás Nieto — Desarrollador
**Historia asignada:** Mi Rutina
- [ ] [MiRutinaActivity con listado de ejercicios]
**Estado general:** [Completado]

### Pablo Romero — Desarrollador
**Historia asignada:** Perfil
- [ ] [PerfilActivity con edición de datos de usuario]
**Estado general:** [ Completado]

## Avances de equipo

- **Ceremonias realizadas:** 
- **Estado del tablero Kanban:** [corregido y actualizado]
- **Velocity del sprint:** [23 puntos]
- **Bloqueos o riesgos del equipo:** [dependencia entre Dashboard y las demás Activities para las pruebas de navegación]

- **Próximos pasos:** [ integrar testing end-to-end de la navegación entre Activities antes del cierre]


## Vídeo navegación & Capturas

- 🔗 [Evidencia y Archivo de navegación de la App](https://drive.google.com/file/d/1sPxGSkXx3gr8MmMe8ypwPvnBfQfO5mfR/view)
- 🔗 [Capturas de las activities. VER ANEXO II](https://docs.google.com/document/d/1bSTuPG_1N8pP4JD_YUiJMbZYOTMIuogm/edit)
