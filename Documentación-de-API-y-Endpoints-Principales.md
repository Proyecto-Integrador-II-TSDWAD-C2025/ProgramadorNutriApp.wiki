# API y endpoints principales

[Inicio](Home) · [Documentación general](Documentación-general) · [Sprint 2](Sprint-2-‐Conexión-Backend,-CRUDs-y-Calidad)

Referencia transversal de la integración. Los resultados de pruebas se
registran en [Testing Sprint 2](Testing-Sprint-2), no en esta página.

## Backend desplegado

URL base: `https://nutriapp-appmovil.up.railway.app/api/`.
Mantener HTTPS y la barra final en la configuración de Retrofit.

| Recurso | Operaciones y rutas |
|---|---|
| Autenticación | `POST /api/login/`, `POST /api/logout/`, `GET /api/me/` |
| Registro y usuarios | `POST /api/register/`; CRUD en `/api/usuarios/` |
| Planes | CRUD en `/api/planes/` |
| Perfil | `GET /api/perfil/`, `PUT /api/perfil/` |
| Rutina | `GET /api/mi-rutina/`, `POST /api/mi-rutina/completar-ejercicio/` |
| Alimentación | `GET /api/mi-plan-alimenticio/`, `POST /api/mi-plan-alimenticio/completar-comida/` |

## Autenticación y seguridad de red

Login recibe `email` y `contrasena`. Tras autenticar, la app utiliza la
credencial devuelta mediante `Authorization: Token <token>` en las solicitudes
protegidas. No es JWT. Los permisos por rol y propiedad se validan en el backend.

La configuración y los contratos HTTP se centralizan en los servicios de red;
no duplicar URLs o clientes dentro de cada Activity. Documentar la gestión de
sesión y sus limitaciones en [Ciberseguridad Sprint 2](Ciberseguridad-Sprint-2).
No publicar tokens, credenciales ni respuestas con datos sensibles.
