# Funcionalidades e instalación

[Inicio](Home) · [Ciberseguridad](Ciberseguridad) · [Testing](Testing)

## Funcionalidades

| Área | Función |
|---|---|
| Acceso | Registro, inicio de sesión, recuperación de sesión y logout. |
| Dashboard | Acceso a las secciones y presentación de la identidad y el rol. |
| Perfil | Consulta, validación y actualización de datos personales. |
| Rutina | Consulta de ejercicios y registro de su cumplimiento. |
| Plan alimenticio | Consulta de comidas por día y registro de comidas completadas. |
| Gestión | Listado, alta, modificación y eliminación de usuarios y planes, según permisos. |
| Guía en video | Reproducción, pausa y reinicio de contenido incluido en la app. |
| Contacto | Formulario y confirmación en pantalla; sin endpoint de envío real. |

## Arquitectura

```text
Android (Java / XML) → API REST por HTTPS → Django REST Framework → MySQL
```

El cliente utiliza Retrofit, OkHttp y Gson. El ecosistema incluye un cliente web Angular. La API emplea Token Authentication de DRF y verifica los permisos en el servidor.

## Instalación

1. Descargar el [APK publicado](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/releases/download/v2.0.0/NutriApp-v2.0.apk).
2. Instalarlo en un dispositivo Android compatible, autorizando la instalación desde el origen utilizado cuando el sistema lo solicite.
3. Abrir NutriApp y registrarse o iniciar sesión. Las funciones conectadas requieren acceso a Internet.

La configuración del proyecto indica Android API 24 o superior. La descarga y las notas de la versión están en [Entrega y demostración](Documentación-y-entrega).

## Desarrollo e integración

El [README del cliente móvil](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/blob/main/README.md) contiene los requisitos de desarrollo: JDK 17, Android SDK 33 y el Gradle Wrapper. La [guía del backend](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/Programador-Web-TSDWAD-C2025/blob/develop/back/README.md) documenta su instalación.

API configurada: `https://nutriapp-appmovil.up.railway.app/api/`.

| Recurso | Operaciones |
|---|---|
| Sesión | `POST /api/login/`, `POST /api/logout/`, `GET /api/me/` |
| Registro y usuarios | `POST /api/register/`, CRUD en `/api/usuarios/` |
| Planes | CRUD en `/api/planes/` |
| Perfil | `GET` y `PUT /api/perfil/` |
| Rutina | `GET /api/mi-rutina/`, `POST /api/mi-rutina/completar-ejercicio/` |
| Alimentación | `GET /api/mi-plan-alimenticio/`, `POST /api/mi-plan-alimenticio/completar-comida/` |

Las solicitudes protegidas incorporan `Authorization: Token <token>`. La configuración de credenciales y variables del servidor queda en el entorno de despliegue.
