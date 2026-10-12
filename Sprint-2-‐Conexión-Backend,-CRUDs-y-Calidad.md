# Sprint 2 - Integración, CRUD y calidad

## Objetivo

Evolucionar la interfaz navegable del Sprint 1 hacia una aplicación Android
integrada con una API REST y una base de datos remota, incorporando gestión
de datos, autenticación, autorización, accesibilidad y aseguramiento de calidad.

## Alcance del incremento

- Comunicación Android/API mediante HTTPS.
- Registro, autenticación, recuperación de sesión y cierre de sesión.
- CRUD de usuarios y planes, con permisos por rol.
- Consulta y actualización del perfil personal.
- Rutinas, alimentación y registro de actividades completadas.
- Manejo de carga, reintentos, validaciones, errores y estados vacíos.
- Accesibilidad, regresión y automatización end-to-end.

La lista define el alcance, no funcionalidades ya aprobadas.
La integración final de autenticación y gestión móvil de usuarios, la
regresión por rol y la validación del despliegue requieren cierre.

## Criterios de aceptación de la entrega

1. Los recorridos funcionan sobre la versión integrada.
2. La API valida permisos y mantiene el aislamiento entre cuentas.
3. Los cambios persisten en el entorno remoto aprobado.
4. Los errores se comunican sin cierres inesperados ni confirmaciones falsas.
5. Las pruebas y revisiones de accesibilidad cuentan con registros y evidencias.
6. La documentación refleja la versión entregada y sus limitaciones.
7. El APK firmado instala correctamente y utiliza el backend HTTPS aprobado.
8. La versión aprobada se publica en `main` y se enlazan APK y video grupal final.

## Organización del trabajo

Las tareas y responsables se gestionan en el tablero del equipo.
Los cambios se desarrollan en ramas individuales y se integran a `develop`
mediante Pull Requests. La versión de entrega se publica en `main` tras
la revisión del incremento.

## Fecha y estado del cierre

Entrega prevista: **13/10/2026 a las 23:59**, hora de Argentina.

El cierre está pendiente de integración y validación final.
No se declaran aprobadas pruebas sin ejecutar ni se sustituyen actas de
ceremonias por resúmenes técnicos.

Ver [Testing](Testing) y [Documentación y entrega](Documentación-y-entrega).
