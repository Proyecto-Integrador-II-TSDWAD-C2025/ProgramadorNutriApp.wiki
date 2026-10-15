# Ciberseguridad · Sprint 2

[Inicio](Home) · [Índice de Ciberseguridad](Ciberseguridad) · [Testing Sprint 2](Testing-Sprint-2)

## Alcance y documentos

Esta página reúne las políticas del [Sprint 1](Ciberseguridad-Sprint-1), su aplicación a
Android/API, los responsables y las evidencias del Sprint 2. Una implementación presente
en el código no equivale a una prueba aprobada.

- [Documento de seguridad del equipo](https://docs.google.com/document/d/1Gc7s8cz_l_UHSRkxqGd4U9vlCtcKGIcOsVRnmwMxa7Y/edit).
- [Consigna de entrega](https://docs.google.com/document/d/12Zcq7IckMen_Gnz_A1XAZzsOe7gxziNKL1pWvUBdCUQ/edit).
- [Cliente Android](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/tree/develop).
- [Backend Django y cliente web](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/Programador-Web-TSDWAD-C2025/tree/develop).
- [Planilla de casos, resultados y capturas](https://docs.google.com/spreadsheets/d/1GdLyngvUkjq4eWV24LxXn83cLdkSiwc7i22htZQwHVQ/edit).

La referencia técnica es `develop`. La publicación de la versión aprobada en `main`
corresponde a la etapa final de entrega.

## Datos y principios de protección

| Información | Protección del proyecto |
|---|---|
| Nombre, apellido y email | Autenticación y permisos sobre los recursos de usuarios |
| Contraseña | Hash con `set_password()` de Django; no se devuelve en la API |
| Rol | Rol de usuario en el registro público y autorización en Django |
| Perfil e historial de peso | Consulta y modificación limitadas al propietario según el endpoint |
| Rutina, plan asignado y actividades completadas | Comprobación de la cuenta y de la pertenencia de la asignación |
| Token de sesión | HTTPS, cabecera `Authorization: Token <token>`, cifrado local con Android Keystore y vencimiento en el backend a los 25 minutos |

La confidencialidad depende de autenticación, permisos y aislamiento entre cuentas:
`IsAuthenticated` por sí solo no garantiza ese aislamiento. La integridad se apoya en
validadores, serializers y transacciones. El throttling de DRF contribuye a la
disponibilidad, pero no sustituye protección de infraestructura ni una prueba de carga.

## Políticas, frecuencias y responsables

Se conservan las asignaciones del documento del equipo.

| Política | Control y riesgo que aborda | Revisión | Responsables |
|---|---|---|---|
| Secretos | Variables de entorno y `.env` excluido de Git; previene exposición de credenciales | Antes de integrar a `main` o release | Todo el equipo; revisión final de Pablo Romero |
| Autenticación y sesión | Token en recursos protegidos, almacenamiento cifrado y logout; previene reutilización indebida | Semanal y antes de cada entrega | Fernando Andreoli |
| Datos personales y de salud | Filtrado por cuenta y pertenencia; previene acceso cruzado a datos privados | En cada PR de Perfil o Planes | Catalina Rodas y Pablo Romero |
| Acceso por roles | Permisos en Django y controles de interfaz; previene acciones administrativas indebidas | Semanal durante la integración | Johana Acosta |
| Registros de seguridad | Eventos auditables sin contraseñas, tokens ni datos de salud | Semanal y antes de cada entrega | Tomás Nieto y Ariel Fernandez |

Contraseñas robustas y transporte HTTPS también deben verificarse en el cierre.
Esta reorganización no asigna nuevos responsables.

## Autenticación y sesión

El mecanismo implementado es **Token Authentication de Django REST Framework**, no JWT.
Se utiliza para integrar un cliente propio con DRF: el servidor valida el token y permite
revocarlo al cerrar sesión. Su simplicidad requiere documentar estas limitaciones.

1. `POST /api/register/` crea una cuenta con rol de usuario y devuelve token, usuario y `expires_at`.
   El flujo móvil vuelve a Login para iniciar sesión.
2. `POST /api/login/` devuelve token, usuario y `expires_at` tras validar las credenciales.
3. Android guarda el token cifrado y lo incorpora a las solicitudes protegidas.
4. `GET /api/me/` obtiene identidad y rol; un `401` invalida la sesión local.
5. `POST /api/logout/` elimina el token en el servidor. Android limpia su estado local
   y vuelve a Login sin permitir regresar a pantallas protegidas con Atrás.

El backend incorpora una autenticación personalizada con **vencimiento absoluto a los
25 minutos desde la emisión**, configurable mediante `AUTH_TOKEN_TTL_MINUTES`.
La actividad no renueva ese plazo. Un login con token vigente lo reutiliza sin extenderlo;
si ya venció, el login emite uno nuevo. Android detecta el vencimiento al realizar la
siguiente solicitud protegida y recibir `401`; no se agregó un temporizador visual.
Los tokens previos con más de 25 minutos también requieren volver a iniciar sesión.
Login y registro ignoran el token antiguo que pueda acompañar la solicitud, pero siguen
validando credenciales y datos de registro. El cambio está integrado en
[PR backend #43](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/Programador-Web-TSDWAD-C2025/pull/43).

En Android, las pantallas protegidas aplican la misma regla. Por ejemplo,
`MiPlanAlimenticioActivity` envía el token en cada solicitud y, ante un `401` al cargar
el plan o al completar una comida, limpia la sesión local y vuelve a Login
([PR #43](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/pull/43),
[PR #44](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/pull/44)).

DRF mantiene un token por cuenta: la cuenta compartida de pruebas comparte vencimiento
y cerrar sesión en un dispositivo revoca el acceso de todos. La cuenta se crea mediante
el comando interactivo `crear_admin_pruebas`, ingresando la contraseña privadamente;
tiene rol `administrador` de la aplicación, sin acceso de staff/superusuario a Django.
No publicar la contraseña ni utilizar datos personales reales; deshabilitar la cuenta
al terminar las pruebas. Esta documentación no acredita que la cuenta ya esté creada.

El vencimiento se verificó con pruebas automáticas y reloj simulado, sin esperar 25 minutos
en Railway ni acceder a su base durante las pruebas. **PENDIENTE adjuntar la captura del
flujo real en Android**. El plazo de tokens no modifica las sesiones por cookies de Django.
Si falla la comunicación durante el logout, borrar la sesión local no demuestra revocación
remota: ese escenario requiere verificación y documentación.
HTTPS cifra el transporte; el token no es un JWT ni una contraseña cifrada enviada en
cada solicitud.

## Autorización y relación con requisitos

| Función protegida | Regla del backend | Control que se verifica |
|---|---|---|
| Registro público | Fuerza el rol `usuario` | Un payload no puede crear un administrador |
| Perfil e historial de peso | Cuenta autenticada y recursos propios | No consultar ni modificar datos privados ajenos |
| Gestión de usuarios | Listado, alta y eliminación reservados al administrador; consulta/edición propia o de administrador | Rechazo de acciones y recursos no autorizados |
| Catálogo de planes | Usuario autenticado consulta planes activos; administrador y nutricionista gestionan el catálogo | Escritura denegada al usuario común |
| Plan y rutina asignados | Se obtienen según la cuenta; completar exige pertenencia a la asignación | No completar comidas ni ejercicios ajenos (comidas: TC-PLAN-SEC-03, PASS) |
| Sesión | Token en cada recurso protegido, expiración a los 25 minutos y revocación con logout | Rechazo de credenciales ausentes, inválidas, vencidas o revocadas (plan alimenticio: TC-PLAN-SEC-01 y 02, PASS) |

Los planes del catálogo son recursos compartidos: leer un plan activo no demuestra IDOR.
La prueba de aislamiento debe usar un recurso privado o una asignación de otra cuenta.
Ocultar un botón en Android no sustituye la autorización de Django.

## Configuración y advertencias del plan original

La configuración de `develop` obtiene secretos desde el entorno, utiliza `DEBUG=False`
por defecto, limita hosts y orígenes, y contempla HTTPS detrás de un proxy confiable.
Consultar [Despliegue y configuración](Despliegue-y-configuración).

- La política solicitada exige más de 8 caracteres, letras, números y caracteres
  especiales. Los validadores estándar configurados no acreditan por sí solos todas
  esas condiciones: **PENDIENTE cerrar la diferencia con la política**.
- CORS regula clientes web; Android no depende de CORS y este no sustituye los permisos.
- Retirar credenciales del código no revoca las que ya estuvieron expuestas.
- Antes de aplicar la migración que retira el administrador heredado, revisar su impacto,
  disponer de respaldo y de otra cuenta administrativa válida. No ejecutarla como
  parte de una actualización documental.
- `requirements.txt` identifica dependencias; **PENDIENTE adjuntar una revisión de
  vulnerabilidades** antes de afirmar que fueron auditadas.

## Logs, monitoreo y auditoría

El backend registra excepciones con `logging` para errores internos de Perfil y de
comprobación de conexión. La plataforma recoge stderr. Esto **no equivale** a una
auditoría completa de seguridad.

**PENDIENTE acreditar** el registro de intentos de login fallidos, accesos denegados y
acciones administrativas relevantes. La muestra anonimizada debe identificar fecha/hora,
usuario o identificador, acción, recurso y resultado, sin contraseñas, tokens completos,
payloads biométricos ni datos privados innecesarios.

Los responsables y la frecuencia están en la tabla de políticas. La evidencia final
debe incluir una muestra del evento real y su caso de prueba.

## Casos de seguridad y evidencias

La hoja `S2_Seguridad` de la planilla conserva los resultados históricos
`TC-SEC-S2-01` a `TC-SEC-S2-06`, con responsables y frecuencias de re-ejecución.
No se cambian sus resultados ni se consideran pruebas automáticas de una versión posterior.

El plan de seguridad contiene además estos escenarios, cuyos códigos no deben confundirse
con los anteriores:

| Escenario del plan | Responsable | Resultado esperado |
|---|---|---|
| AUT-SEC-01: recurso protegido sin token | Fernando Andreoli | `401`, sin datos protegidos |
| AUT-SEC-02: acción administrativa con usuario común | Johana Acosta | `403`, sin realizar la acción |
| AUT-SEC-03: recurso privado ajeno | Catalina Rodas | `403` o `404`, sin lectura ni modificación ajena |
| AUT-SEC-04: logout y reutilización del token | Tomás Nieto | Token revocado y navegación protegida bloqueada |
| AUT-SEC-05: payload que incumple el contrato | Ariel Fernandez | `400` estructurado, sin detalles internos |
| AUT-SEC-06: configuración de producción y secretos | Pablo Romero | Configuración segura y ausencia de secretos publicados |

Usar caracteres especiales no vuelve malicioso un dato ni obliga a devolver `400`.
La prueba negativa debe identificar la regla de validación que incumple.

### AUT-SEC-05 — ejecución

**Responsable:** Ariel Fernandez · **Frecuencia:** en cada cambio de serializers o vistas
de completar comida/ejercicio y antes de cada release · **Versión:** API desplegada en
Railway (`develop`) · **Fecha:** 14/10/2026 · **Resultado:** **FAIL**

`POST /api/mi-plan-alimenticio/completar-comida/` con token válido de una cuenta de
prueba (el token no se muestra). El plan de la cuenta no cambió tras las pruebas.

| Payload | Respuesta obtenida | Evaluación |
|---|---|---|
| `{}` (falta `plan_comida_id`) | `400` JSON: "La comida no pertenece a tu plan alimenticio." | Rechaza, pero el mensaje no identifica la regla incumplida (campo requerido) |
| `{"plan_comida_id":"abc"}` (tipo inválido) | **`500` con página HTML "Server Error"** | **Incumple:** debe ser `400` estructurado |
| JSON mal formado | `400` JSON: "JSON parse error - Expecting value…" | Cumple: respuesta estructurada |

**Bug:** un `plan_comida_id` no numérico provoca un error interno en lugar de un `400`
de validación. **PENDIENTE** Issue en el repositorio del backend, corrección y re-ejecución.
Con `DEBUG=False` no se exponen trazas, pero el error indica que la entrada no se valida
antes de usarla.

### Casos de seguridad de Mi Plan Alimenticio

Ejecutados por Ariel Fernandez contra Railway; detalle en la hoja `S2_Plan` de la planilla.

| Caso | Control | Resultado | Fecha |
|---|---|---|---|
| TC-PLAN-SEC-01 | Completar comida sin token | PASS: `401` "Las credenciales de autenticación no se proveyeron." | 13/10/2026 |
| TC-PLAN-SEC-02 | Completar comida con token inválido | PASS: `401` "Token inválido." | 13/10/2026 |
| TC-PLAN-SEC-03 | Completar una comida de otro plan | PASS: `400` "La comida no pertenece a tu plan alimenticio."; el plan propio no cambió | 10/10/2026 |
| TC-SEC-S2-06 | Comunicación móvil solo por HTTPS | PASS (hoja `S2_Seguridad`) | 30/09/2026 |

**Limitación:** TC-PLAN-SEC-03 usó una comida de otro plan con una sola cuenta;
falta repetirlo con dos cuentas que tengan el mismo plan (aislamiento entre cuentas).

**PENDIENTE:** vincular cada escenario con su caso ejecutado, frecuencia, versión,
resultado y captura. Los códigos distintos no implican casos equivalentes.
Las evidencias no deben contener credenciales ni datos de usuarios reales.

## Publicación y cierre

| Entregable | Acceso o pendiente |
resultado y captura. Los códigos distintos no implican casos equivalentes.
Las evidencias no deben contener credenciales ni datos de usuarios reales.

## Publicación y cierre

| Entregable | Acceso o pendiente |
|---|---|
| Políticas y responsables | Publicados en esta página y en el documento del equipo |
| Implementación y participación | [Historial móvil](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/pulls) y [backend](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/Programador-Web-TSDWAD-C2025/pulls). Mi Plan Alimenticio: PR #41 a #44 (Ariel Fernandez). PENDIENTE completar trazabilidad de controles |
| Casos, resultados y capturas | Planilla oficial; AUT-SEC-05 y TC-PLAN-SEC-01 a 03 registrados arriba; PENDIENTE verificaciones finales |
| Logs de auditoría | PENDIENTE implementación/verificación y muestra anonimizada |
| Video explicativo | PENDIENTE enlace: autenticación móvil, recurso protegido, roles y acción permitida/denegada |
| Kanban | PENDIENTE enlace definitivo; [milestone Sprint 2](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/milestone/2) disponible |

Cada control registra requisito, riesgo, implementación, responsable, frecuencia, caso,
resultado, captura y limitación. El [checklist de entrega](Documentación-y-entrega)
separa los documentos publicados de las evidencias pendientes.

Última revisión documental: 14/10/2026.
