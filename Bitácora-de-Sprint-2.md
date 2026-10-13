
# Bitácora de Documentación de Trabajo

## 🔄 3. Registro de Ceremonias Scrum

### 🎯 3.1. Sprint Planning

**Fecha de inicio:** 28/09/2026

**Integrantes:**
- Johana Acosta
- Fernando Andreoli
- Ariel Fernandez
- Tomas Nieto
- Catalina Rodas
- Pablo Romero

**Plataforma empleada:** Discord

**Objetivo:**

Definir la arquitectura de red con Retrofit, distribuir los módulos de autenticación y las operaciones CRUD entre los integrantes del equipo, y establecer los criterios de validación de seguridad (IDOR, HTTP 401 y HTTP 403).

---

### 💬 3.2. Daily Scrum (Resumen de Seguimiento)

#### Semana 1: Del 28/09/2026 al 04/10/2026

**Integrantes:** Johana Acosta, Fernando Andreoli, Ariel Fernandez, Tomas Nieto, Catalina Rodas y Pablo Romero.

**Plataforma empleada:** No especificada.

**Actividades realizadas:**
- Integración de la infraestructura base mediante Pull Requests (PR) en la rama `develop`.
- Primeras pruebas de conexión con Django REST.
- Estructuración de modelos de datos compartidos.

#### Semana 2: Del 05/10/2026 al 09/10/2026

**Integrantes:** Johana Acosta, Fernando Andreoli, Ariel Fernandez, Tomas Nieto, Catalina Rodas y Pablo Romero.

**Plataforma empleada:** Discord

**Actividades realizadas:**
- Desarrollo de pantallas de autenticación.
- Consumo de endpoints para planes, usuarios y rutinas.
- Validación cruzada de roles y permisos.

#### Semana 3: Del 10/10/2026 al 13/10/2026

**Integrantes:** Johana Acosta, Fernando Andreoli, Ariel Fernandez, Tomas Nieto, Catalina Rodas y Pablo Romero.

**Plataforma empleada:** Discord

**Actividades realizadas:**
- Ejecución de pruebas funcionales.
- Automatización de pruebas mediante Appium.
- Resolución de incidencias de accesibilidad.
- Generación y empaquetado del APK Release.

---

### 🔍 3.3. Sprint Review

**Fecha:** 12/10/2026

#### Demostración del Incremento

Durante la revisión del Sprint se presentaron las siguientes funcionalidades:

1. **Autenticación y seguridad**
   - Login seguro con persistencia de token.
   - Redirección de usuarios según sus roles.

2. **Gestión de usuarios y planes**
   - Consumo en vivo de las operaciones CRUD de usuarios y planes.
   - Implementación de los estados de interfaz (UI): carga, éxito, vacío y error.

3. **Módulos funcionales**
   - Integración del módulo de rutinas.
   - Integración del módulo de planes alimenticios.
   - Prevención de solicitudes duplicadas.

4. **Pruebas automatizadas**
   - Ejecución exitosa del *smoke test* automatizado mediante Appium.

---

### 🔄 3.4. Sprint Retrospective (Idea Board)

**Tablero de retrospectiva:** [Ver IdeaBoardz de Nutriapp](https://ideaboardz.com/for/Nutriapp/5836314)

#### Conclusiones principales

**🟢 Lo positivo**
- La base común integrada en la rama `develop` permitió evitar conflictos importantes durante la conexión de los servicios mediante Retrofit.

**🟡 Aspectos a mejorar**
- Sincronizar de manera más temprana los contratos JSON con el backend para facilitar y acelerar el desarrollo en paralelo.

**🔵 Acciones de mejora**
- Mantener Pull Requests pequeños y frecuentes para agilizar la revisión de código.

---

## 🌐 4. Documentación de API y Endpoints Principales

La aplicación utiliza una API REST desarrollada con Django para gestionar la comunicación entre el frontend y el backend.

### 4.1. Autenticación

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `POST` | `/api/login/` | Autenticación de usuarios. |
| `POST` | `/api/logout/` | Cierre de sesión. |
| `GET` | `/api/me/` | Obtención de información del usuario autenticado. |

### 4.2. Usuarios

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `POST` | `/api/register/` | Registro de nuevos usuarios. |
| `CRUD` | `/api/usuarios/` | Creación, consulta, actualización y eliminación de usuarios. |

### 4.3. Planes

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `CRUD` | `/api/planes/` | Creación, consulta, actualización y eliminación de planes. |

### 4.4. Rutinas y Alimentación

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET` | `/api/mi-rutina/` | Consulta de la rutina asignada al usuario. |
| `POST` | `/api/mi-rutina/completar-ejercicio/` | Registro de ejercicios completados. |
| `GET` | `/api/mi-plan-alimenticio/` | Consulta del plan alimenticio asignado. |
| `POST` | `/api/mi-plan-alimenticio/completar-comida/` | Registro de comidas completadas. |

### 4.5. Seguridad de Red

Se establecieron los siguientes requisitos de seguridad para la comunicación entre la aplicación y el servidor:

- Uso obligatorio de **HTTPS** en el entorno de producción.
- Incorporación del token de autorización en las cabeceras de las solicitudes HTTP.
- Prohibición de implementar lógica de red directamente en las `Activities`.
- Centralización de las comunicaciones mediante Retrofit.

---

## 🧪 5. Testing y Automatización (Testing.md)

### 📋 5.1. Estrategia de Pruebas

Se validaron los siguientes escenarios para cada funcionalidad implementada:

#### 5.1.1. Caso Feliz

- Verificación del comportamiento estándar de las funcionalidades utilizando datos válidos.
- Comprobación de que las operaciones se completan correctamente.

#### 5.1.2. Validación de Campos

- Verificación de campos obligatorios.
- Comprobación de mensajes de error claros y asociados al componente correspondiente.

#### 5.1.3. Errores de Red y Excepciones HTTP

- Manejo del código HTTP `401 Unauthorized` (No autorizado).
- Manejo del código HTTP `403 Forbidden` (Prohibido), incluyendo escenarios de acceso indebido a recursos (IDOR).
- Gestión de caídas de conexión y errores de comunicación con el servidor.

#### 5.1.4. Estados de Interfaz (UI)

Verificación visual de los siguientes estados en cada pantalla:

- **Carga:** visualización del indicador de progreso.
- **Vacío:** presentación de mensajes cuando no existen datos disponibles.
- **Error:** visualización de mensajes ante fallas.
- **Éxito:** confirmación de operaciones realizadas correctamente.

---

### 🤖 5.2. Automatización E2E con Appium (AUT-E2E-01)

**Alcance:**

Ejecución de un script automatizado sobre un entorno de pruebas para validar los flujos críticos de la aplicación.

**Flujos probados:**

1. Inicio de sesión con credenciales válidas.
2. Intento de inicio de sesión con credenciales inválidas.
3. Navegación por el dashboard principal.
4. Visualización de listados de información.
5. Cierre de sesión seguro (*Logout*).
6. Verificación de que el botón **Atrás** no permite regresar a pantallas protegidas después del cierre de sesión.

---

## 🔒 6. Seguridad y Accesibilidad

### 6.1. Seguridad

Se implementaron y verificaron los siguientes controles de seguridad:

- Validación de controles de acceso en Django para prevenir vulnerabilidades **IDOR (Insecure Direct Object Reference)** entre usuarios.
- Supresión estricta de credenciales, tokens y datos sensibles en los registros de **Logcat**.
- Prohibición de almacenar información sensible en el sistema de control de versiones.
- Configuración del entorno de producción con `DEBUG=False`.
- Utilización de un certificado HTTPS válido para proteger las comunicaciones.

### 6.2. Accesibilidad

Se contemplaron los siguientes criterios de accesibilidad:

- Inclusión de etiquetas descriptivas mediante `contentDescription` en iconos y controles táctiles.
- Verificación del contraste cromático de los elementos de interfaz.
- Comprobación de compatibilidad con el lector de pantalla **TalkBack**.
- Validación de la visualización y usabilidad de la aplicación con tamaños de fuente ampliados.

---

## 📦 7. Release y Despliegue

### 7.1. Infraestructura

- Backend desplegado en un servidor.
- Base de datos MySQL remota.
- Comunicación entre la aplicación Android y el backend mediante API REST.

### 7.2. Artefacto de Release

- Generación del **APK Release**.
- Ejecución de pruebas funcionales sobre el artefacto generado.
- Validación de la conexión con el entorno de producción.

### 7.3. Control de Versiones

Se estableció el siguiente flujo de integración y publicación:

1. Integración final de los cambios en la rama `develop`.
2. Integración de `develop` hacia la rama `release`.
3. Integración de la versión validada hacia la rama `main`.
4. Creación del correspondiente **Tag** de versión.
5. Publicación del **GitHub Release**.

### 7.4. Entregables de la Versión

La publicación del GitHub Release debe incluir:

- **Changelog:** registro de cambios y funcionalidades incorporadas.
- **APK Release:** archivo instalable de la aplicación Android.
- **Video demostrativo:** presentación de las funcionalidades principales con una duración máxima de 3 minutos.

---
