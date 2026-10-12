Objetivo del Sprint: Convertir la maqueta estática del Sprint 1 en una aplicación funcional integrada con Django REST y MySQL remota, incorporando autenticación segura con tokens, manejo exhaustivo de estados en UI, testing automatizado con Appium y pautas de accesibilidad y seguridad.
## Responsabilidades del Equipo (TERACODE)
* Pablo Romero: Infraestructura común, módulo de Perfil, integración general y endpoints GET/PUT /api/perfil/ y GET /api/me/.  
* Fernando Andreoli: Autenticación (Login, sesión persistente con Android Keystore, Logout real) y endpoints POST /api/login/, GET /api/me/ y POST /api/logout/.   
* Johana Acosta: Registro de usuarios y CRUD completo de usuarios (POST /api/register/ y gestión en /api/usuarios/) con validación de roles y campos.   
* Catalina Rodas: Dashboard dinámico según roles y CRUD completo de planes (GET /api/me/ y /api/planes/) con gestión de estados visuales.   
* Tomás Nieto: Módulo de Rutina (GET /api/mi-rutina/, completar ejercicios) y automatización inicial de pruebas End-to-End con Appium (AUT-E2E-01).
* Ariel Fernández: Módulo de Plan Alimenticio (GET /api/mi-plan-alimenticio/, completar comidas) y Activity multimedia optimizada.

