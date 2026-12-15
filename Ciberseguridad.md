# Ciberseguridad

[Inicio](Home) · [Testing](Testing) · [Resultados y evidencias](Resultados-y-evidencias)

La seguridad de NutriApp contempla autenticación, permisos por rol y propiedad del recurso, protección de datos personales, gestión de secretos y transporte HTTPS.

## Sprint 1

El [Plan de seguridad inicial](https://docs.google.com/document/d/1G9ADx2zFCfAqvY7ie4OxKDWtXbEQtu4D/edit) identifica datos sensibles, riesgos del backend y políticas de protección. El diagnóstico inicial se conserva como antecedente de las correcciones del Sprint 2.

## Sprint 2

El [documento de seguridad del proyecto](https://docs.google.com/document/d/1Gc7s8cz_l_UHSRkxqGd4U9vlCtcKGIcOsVRnmwMxa7Y/edit) reúne las políticas, responsables y frecuencias de revisión, junto con la fundamentación de autenticación y autorización.

### Políticas y revisión

| Política | Aplicación en el proyecto | Frecuencia documentada |
|---|---|---|
| Gestión de secretos | Variables de entorno y exclusión de archivos con credenciales. | Antes de integrar a `main` o publicar una release. |
| Autenticación y sesión | Token, almacenamiento cifrado y logout. | Semanal y antes de cada entrega. |
| Datos personales y de salud | Filtrado por cuenta y pertenencia de los recursos. | En cada PR que afecte Perfil o Planes. |
| Acceso por roles | Permisos del backend y visibilidad de acciones en la interfaz. | Semanal durante la integración. |
| Registros de seguridad | Eventos relevantes sin contraseñas, tokens ni datos privados innecesarios. | Semanal y antes de cada entrega. |
| Estrategia y Arquitectura de Ciberseguridad - Para el Final | [Estrategia y Arquitectura de Ciberseguridad](https://docs.google.com/document/d/1cR6VMsDcbYukCAljzyb7h_UUjz423c2FKvUR-92YeDs/edit?tab=t.0#heading=h.rkvcxgl1uogm) |


Las asignaciones de responsables se mantienen en el documento de seguridad y en los casos de la planilla.

### Autenticación y sesión

El proyecto utiliza **Token Authentication de Django REST Framework**. Android incorpora la credencial a las solicitudes protegidas y la guarda cifrada mediante Android Keystore. El backend documenta un vencimiento absoluto de 25 minutos, configurable, y revocación mediante logout.

Un `401` en una solicitud protegida invalida la sesión local. La comprobación automática con reloj simulado y la verificación real desde Android se registran por separado; falta vincular la evidencia final del flujo remoto de vencimiento.

### Permisos y datos

| Función | Protección |
|---|---|
| Registro público | Rol de usuario; el registro público no debe permitir crear administradores. |
| Perfil y datos privados | Acceso según la cuenta propietaria. |
| Gestión de usuarios | Operaciones administrativas sujetas al rol. |
| Catálogo de planes | Consulta y gestión según los permisos definidos. |
| Rutina y plan asignados | Comprobación de pertenencia al completar ejercicios o comidas. |

Las pruebas de autorización contemplan acciones permitidas y denegadas y acceso cruzado entre cuentas. Ocultar una acción en la interfaz se complementa con el control del servidor.

### Monitoreo y auditoría

La documentación registra logs de errores internos del backend. Falta acreditar el conjunto de eventos de seguridad requerido: intentos de acceso fallidos, accesos denegados y acciones administrativas, con fecha, recurso, resultado y una muestra anonimizada. La frecuencia de revisión se mantiene junto a cada política.

### Pruebas y seguimiento

Los casos de seguridad, responsables y frecuencias se conservan en la [planilla actualizada del proyecto](https://docs.google.com/spreadsheets/d/1jROUIgWU2UAcb8CTxx8KyAFsOnX4D8tRz8Q8vH4-0To/edit). El [resumen de resultados y defectos](Resultados-y-evidencias) incluye el FAIL de `AUT-SEC-05` y los hallazgos pendientes de gestionar.

Quedan por completar las evidencias de aislamiento entre dos cuentas con el mismo plan, la correspondencia de los validadores con la política de contraseñas, la revisión de dependencias y la muestra de auditoría. La demostración del proyecto se encuentra en [Entrega y demostración](Documentación-y-entrega).
