Objetivo del Sprint: Convertir la maqueta estática del Sprint 1 en una aplicación funcional integrada con Django REST y MySQL remota, incorporando autenticación segura con tokens, manejo exhaustivo de estados en UI, testing automatizado con Appium y pautas de accesibilidad y seguridad.
## Responsabilidades del Equipo (TERACODE)
* Pablo Romero: Infraestructura común, módulo de Perfil, integración general y endpoints GET/PUT /api/perfil/ y GET /api/me/.  
* Fernando Andreoli: Autenticación (Login, sesión persistente con Android Keystore, Logout real) y endpoints POST /api/login/, GET /api/me/ y POST /api/logout/.   
* Johana Acosta: Registro de usuarios y CRUD completo de usuarios (POST /api/register/ y gestión en /api/usuarios/) con validación de roles y campos.   
* Catalina Rodas: Dashboard dinámico según roles y CRUD completo de planes (GET /api/me/ y /api/planes/) con gestión de estados visuales.   
* Tomás Nieto: Módulo de Rutina (GET /api/mi-rutina/, completar ejercicios) y automatización inicial de pruebas End-to-End con Appium (AUT-E2E-01).
* Ariel Fernández: Módulo de Plan Alimenticio (GET /api/mi-plan-alimenticio/, completar comidas) y Activity multimedia optimizada.

## Corte técnico — 12/10/2026

- Perfil y corrección de compilación integrados en develop: PR #62 y #61.
- Backend: configuración segura y guardado atómico integrados por PR #42 del
  repositorio web; verificar producción/MySQL por separado.
- Planes, Rutina y Alimentación tienen implementación; falta regresión integrada
  y evidencia de cada responsable. No se dan por aprobados por estar mergeados.
- Login/sesión/logout y registro/CRUD usuarios continúan con Fernando y Johana.
- Pendientes transversales: accesibilidad manual, Appium, documentación/IEEE830,
  deploy, APK firmado, release y video final. Ver [Testing](Testing).
- Cierre acordado: 13/10/2026, 23:59. La versión aprobada debe llegar a main.

Los registros y resultados anteriores de Sprint 1 se conservan como históricos;
no se reutilizan automáticamente para certificar Sprint 2.
