# 🛡️ Plan y Políticas de Ciberseguridad - NutriApp

## 1. Datos de los Integrantes y del Proyecto
* **Integrantes del equipo (TeraCode):** 
  * Acosta, Johana
  * Andreoli, Fernando
  * Fernandez, Ariel
  * Nieto, Tomas
  * Rodas, Catalina
  * Romero, Pablo
* **Enlaces del Proyecto:**
  * Repositorio de Programación Web (Backend/Frontend): [GitHub ProgramadorNutriApp](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp)
  * Repositorio de Proyecto Integrador (Mobile): [GitHub Proyecto Integrador](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025)

---

## 2. Datos y Principios CIA
Clasificación de la información gestionada por la aplicación y sus mecanismos de protección:

| Dato | Modelo | ¿Sensible? | Protección Implementada |
| :--- | :--- | :--- | :--- |
| **Nombre, apellido, email** | Usuario | Sí (personal) | Control de acceso por sesión autenticada. |
| **Contraseña (hasheada)** | Usuario | Sí (crítico) | Almacenamiento seguro con PBKDF2 (`set_password` de Django). |
| **Rol (usuario/nutricionista/admin)** | Usuario/Rol | Medio | Validación estricta en UI y restricciones por permisos en backend. |
| **Edad, peso, altura, objetivo** | PerfilUsuario | Sí (dato de salud) | Acceso restringido exclusivamente al propietario del recurso (`request.user`). |
| **Historial de peso por fecha** | HistorialPeso | Sí (dato de salud) | Filtrado de *queryset* por usuario autenticado. |
| **Plan alimenticio y rutina** | Plan / Rutina | Sí (dato de salud) | Restricción de lectura/escritura por roles y pertenencia. |
| **Token de autenticación** | Token (DRF) | Sí (crítico) | Transmisión cifrada en cabeceras HTTP (`Authorization: Token`). |

* **Confidencialidad:** Garantizada mediante `permission_classes = [IsAuthenticated]` en los endpoints sensibles.
* **Integridad:** Asegurada a través de validaciones robustas en los *serializers*.
* **Disponibilidad:** Mitigación de abusos básicos mediante *throttling* (`AnonRateThrottle`, `UserRateThrottle`).

---

## 3. Vulnerabilidades del Backend (OWASP Top 10) y Plan de Mitigación
1. **Secretos en código / Configuración por defecto:** Se eliminan fallbacks inseguros en producción y se exige el uso estricto de variables de entorno (`.env`).
2. **Modo de desarrollo activo:** Configuración de `DEBUG = False` por defecto para evitar la exposición de trazas internas del servidor.
3. **Orígenes permitidos (CORS):** Limitado explícitamente con `CORS_ALLOWED_ORIGINS` sin comodines abiertos (`ALLOW_ALL_ORIGINS`).
4. **Control de acceso e IDOR:** Previsto mediante validaciones de propiedad de recursos en las vistas de Django.
5. **Dependencias:** Librerías monitoreadas y documentadas en `requirements.txt`.

---

## 4. Políticas de Seguridad Actualizadas (Frecuencias y Responsables)

| Política de Seguridad | Descripción | Frecuencia de Auditoría | Responsable |
| :--- | :--- | :--- | :--- |
| **Gestión de Secretos** | Credenciales y claves fuera del código fuente mediante `.env` (excluido en `.gitignore`). | Antes de cada merge a `main` o `release`. | Todo el equipo (Revisión final: **Pablo Romero**) |
| **Control de Sesiones** | Uso de tokens de autenticación para validar sesiones en cabeceras HTTP de forma segura. | Semanal / Previo a entregas. | **Fernando Andreoli** |
| **Protección de Datos de Salud** | Aislamiento y control de acceso estricto sobre perfiles, planes y registros biométricos. | En cada revisión de Pull Request. | **Catalina Rodas** y **Pablo Romero** |
| **Control de Acceso por Roles (RBAC)** | Restricción de funciones administrativas y de terceros tanto en la app como en el backend. | Semanal durante pruebas. | **Johana Acosta** |
| **Registro de Eventos (Logs)** | Registro en backend de eventos sensibles (intentos fallidos, accesos denegados) sin datos privados. | Semanal / Previo a entregas. | **Tomás Nieto** y **Ariel Fernández** |

---

## 5. Interrelación Ciberseguridad y Proyecto
* **Requerimiento Protegido:** Registro, autenticación y gestión de planes nutricionales.
* **Implementación:** La aplicación móvil interactúa con la API REST enviando credenciales cifradas y tokens en cada petición. Las variables críticas residen en el servidor mediante entornos seguros y el backend restringe la manipulación de datos ajenos mediante validaciones de usuario.

---

## 6. Registros, Monitoreo y Auditoría (Logs)
* Se registran eventos de seguridad relevantes (intentos de acceso inválidos, errores 401/403).
* Cada log incluye fecha, hora, identificador del usuario, acción y recurso afectado.
* **Política de privacidad:** Queda estrictamente prohibido registrar contraseñas, tokens completos o información médica privada en archivos de texto o consolas.

---

## 7. Casos de Prueba de Seguridad (Testing)

* **AUT-SEC-01 (Responsable: Fernando Andreoli):** Petición a endpoint protegido sin token $\rightarrow$ Esperado: `401 Unauthorized`.
* **AUT-SEC-02 (Responsable: Johana Acosta):** Usuario común intentando acceder a rutas administrativas $\rightarrow$ Esperado: `403 Forbidden`.
* **AUT-SEC-03 (Responsable: Catalina Rodas):** Intento de acceso cruzado (IDOR) alterando el ID de un recurso ajeno $\rightarrow$ Esperado: `404 Not Found` / `403 Forbidden`.
* **AUT-SEC-04 (Responsable: Tomás Nieto):** Verificación de destrucción de token y bloqueo de sesión al realizar *logout* $\rightarrow$ Esperado: Revocación total de sesión.
* **AUT-SEC-05 (Responsable: Ariel Fernández):** Envío de payloads con caracteres especiales o inyección en formularios $\rightarrow$ Esperado: Rechazo con `400 Bad Request`.
* **AUT-SEC-06 (Responsable: Pablo Romero):** Auditoría de entorno productivo con `DEBUG=False` y ausencia de secretos expuestos $\rightarrow$ Esperado: Respuesta genérica segura ante fallos.

---

## 8. Enlaces y Evidencias Multimedia
* **Video Explicativo del Sprint:** [Enlace al video grupal ]
* **Tablero Kanban y Milestones:** [Enlace al tablero de GitHub Projects]