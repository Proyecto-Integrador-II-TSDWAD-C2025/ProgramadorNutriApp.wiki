# Despliegue y configuración

[Inicio](Home) · [API y endpoints](Documentación-de-API-y-Endpoints-Principales) · [Entrega](Documentación-y-entrega)

## Arquitectura y entorno

```text
Android (Java / XML) -> API REST por HTTPS -> Django REST Framework -> MySQL
```

- API utilizada por el cliente de desarrollo: `https://nutriapp-appmovil.up.railway.app/api/`.
- Android: JDK 17, SDK de compilación 33 y dispositivo API 24 o superior.
- Backend: Python, dependencias de `back/requirements.txt` y MySQL remota.
- Autenticación: Token Authentication de DRF; los recursos protegidos reciben
  `Authorization: Token <token>`.

La aplicación funcional se integra en `develop`. La promoción a `main`, el tag y el
release se realizan al finalizar la validación y la documentación; no forman parte de
esta actualización de la Wiki.

## Variables del backend

Configurar los valores privados en el servicio de Railway, no en Git ni en capturas.
La [guía técnica del backend](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/Programador-Web-TSDWAD-C2025/blob/develop/back/README.md)
describe instalación y pruebas locales.

| Variable | Criterio |
|---|---|
| `SECRET_KEY` | Clave aleatoria privada y estable entre despliegues |
| `DEBUG` | `False` en producción |
| `ALLOWED_HOSTS` | Dominio aprobado, sin esquema ni comodín `*` |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | Datos reales de MySQL; usuario dedicado |
| `CORS_ALLOWED_ORIGINS` | Orígenes HTTPS del cliente web; puede quedar vacío si solo se usa Android |
| `CSRF_TRUSTED_ORIGINS` | Orígenes confiables que utilizan sesión/cookies |
| `TRUST_X_FORWARDED_PROTO` | `True` detrás del proxy confiable de Railway; no habilitar indiscriminadamente en otros entornos |

La configuración de producción activa redirección HTTPS y cookies seguras. Configurar
la confianza en el proxy antes de desplegar evita que Django interprete como HTTP cada
solicitud ya cifrada y produzca un bucle de redirecciones.

## Revisión previa al despliegue

1. Identificar la versión a publicar y conservar una referencia de la anterior.
2. Revisar variables, hosts y conexión con MySQL sin publicar valores privados.
3. Ejecutar `python manage.py check --deploy` con la configuración aprobada y revisar
   advertencias; no desactivar controles solo para eliminarlas.
4. Revisar `python manage.py migrate --plan` antes de aplicar migraciones.
5. Acordar respaldo, recuperación y responsables antes de una operación que cambie datos.

**Advertencia:** existe una migración que elimina el administrador heredado. Antes de
aplicarla debe existir otra cuenta administrativa válida y debe revisarse su impacto.
No ejecutar migraciones o suites de pruebas contra producción sin ese plan.

## Comprobaciones después del despliegue

| Comprobación | Evidencia a registrar |
|---|---|
| HTTPS responde sin bucles y con certificado válido | URL, fecha y resultado sin secretos |
| `GET /api/me/` sin token devuelve `401` | Respuesta anonimizada |
| `GET /api/perfil/` sin token devuelve `401` | Respuesta anonimizada |
| Login y utilización de un recurso protegido | Caso, versión, dispositivo y captura |
| Guardado y recuperación de datos | Resultado en una cuenta exclusiva de pruebas |
| Acciones permitidas y denegadas por rol | Casos positivos y negativos con capturas |
| Logout revoca el token | Reutilización denegada y navegación móvil |

Una respuesta `401` confirma solo ese control de acceso, no la versión desplegada ni
todo el funcionamiento del backend. Las pruebas con escritura requieren datos de prueba
y un entorno acordado. MockWebServer y los tests locales aislados no escriben en Railway.

## APK de distribución

La URL de release se configura con `NUTRIAPP_RELEASE_API_BASE_URL`. Por ejemplo,
si se aprueba el mismo entorno HTTPS:

```powershell
.\gradlew.bat assembleRelease -PNUTRIAPP_RELEASE_API_BASE_URL=https://nutriapp-appmovil.up.railway.app/api/
```

Este comando **no configura la firma**. El APK final debe firmarse con el keystore
privado del proyecto; claves, contraseñas y archivos de firma quedan fuera del repositorio.
No distribuir un APK con `https://example.invalid/api/` ni confundir el APK debug con
el artefacto final.

Antes de publicarlo, instalar y probar el APK firmado, identificar versión/commit y
registrar la regresión. El release debe incluir APK descargable, notas de versión y
enlaces a documentación y video. **PENDIENTE:** versión final, firma verificada, descarga
y video; se completan en la etapa de publicación.

Última revisión documental: 14/10/2026.
