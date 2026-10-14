# NutriApp - Proyecto Integrador II

NutriApp es una plataforma para la gestión de información nutricional y de
entrenamiento. Su aplicación Android reúne el perfil personal, los planes
alimenticios y las rutinas de ejercicios, con acceso al backend mediante
una API REST.

Proyecto desarrollado por el equipo TERACODE para el Instituto Superior
Politécnico Córdoba (ISPC), en la Tecnicatura Superior en Desarrollo Web y
Aplicaciones Digitales.

## Objetivos

- Organizar nutrición y entrenamiento en una interfaz móvil.
- Integrar Android con el backend y la base de datos remota.
- Gestionar usuarios, planes y accesos según el rol.
- Incorporar validaciones, accesibilidad y protección de datos.
- Documentar requisitos, desarrollo, pruebas y distribución.

## Alcance funcional

Registro y acceso, panel principal, perfil, gestión de usuarios y planes,
alimentación, rutinas, registro de actividades completadas, contacto y multimedia.

La aplicación funcional se integra en `develop`, con login, sesión, logout y
registro incorporados. La documentación distingue las funciones implementadas
de las pruebas y evidencias pendientes; esta descripción no certifica la
aprobación de todos los recorridos del producto.

## Arquitectura

```text
Android (Java / XML) -> API REST por HTTPS -> Django REST Framework -> MySQL
```

El ecosistema incorpora también un cliente web Angular.
La API utiliza Token Authentication de Django REST Framework.
Los permisos se comprueban en el servidor, además de reflejarse en la interfaz.

## Documentación por sprint

| Sección | Sprint 1 · Evidencia 2 | Sprint 2 · Evidencia 3 |
|---|---|---|
| Objetivo y documentos | [Sprint 1](Sprint-1) | [Sprint 2](Sprint-2-‐Conexión-Backend,-CRUDs-y-Calidad) |
| Testing | [Plan inicial, casos y evidencias](Testing-Sprint-1) | [Automatización, casos y reportes](Testing-Sprint-2) |
| Ciberseguridad | [Plan y diagnóstico inicial](Ciberseguridad-Sprint-1) | [Controles, pruebas y evidencias](Ciberseguridad-Sprint-2) |
| Ceremonias Scrum | [Bitácora Sprint 1](Bitácora-de-documentación) | [Bitácora Sprint 2](Bitácora-de-Sprint-2) |
| Entregables | [Antecedentes del Sprint 1](Sprint-1#entregables-y-antecedentes) | [Entrega, APK y videos](Documentación-y-entrega) |

El menú lateral mantiene esta misma separación. **PENDIENTE** identifica
documentación por completar o evidencias aún no vinculadas, no un resultado aprobado.

## Documentación general

- [IEEE 830, identidad visual y consigna](Documentación-general).
- [API y endpoints](Documentación-de-API-y-Endpoints-Principales).
- [Despliegue y configuración](Despliegue-y-configuración).
- [Índice de Testing por sprint](Testing).
- [Índice de Ciberseguridad por sprint](Ciberseguridad).
- [Checklist de entrega](Documentación-y-entrega).

## Repositorios

- [Android e instrucciones de instalación](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp)
- [Backend y cliente web](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/Programador-Web-TSDWAD-C2025)

## Equipo TERACODE

Ariel Fernandez, Fernando Andreoli, Johana Vanessa Acosta,
Ma. Catalina Rodas, Tomás Nieto y Pablo Romero.

Última organización documental: 14/10/2026.
