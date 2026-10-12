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

El cierre de la integración y la validación final están pendientes.
Esta descripción presenta el alcance; no certifica la aprobación de
todos los recorridos del producto.

## Arquitectura

```text
Android (Java / XML) -> API REST por HTTPS -> Django REST Framework -> MySQL
```

El ecosistema incorpora también un cliente web Angular.
La API utiliza Token Authentication de Django REST Framework.
Los permisos se comprueban en el servidor, además de reflejarse en la interfaz.

## Documentación

- [Sprint 2: alcance y criterios de entrega](Sprint-2-‐Conexión-Backend,-CRUDs-y-Calidad)
- [Testing: estrategia y registros](Testing)
- [Documentación y entrega: enlaces y pendientes](Documentación-y-entrega)
- [Bitácora del proyecto](Bitácora-de-documentación)

## Repositorios

- [Android e instrucciones de instalación](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp)
- [Backend y cliente web](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/Programador-Web-TSDWAD-C2025)

## Equipo TERACODE

Ariel Fernandez, Fernando Andreoli, Johana Vanessa Acosta,
Ma. Catalina Rodas, Tomás Nieto y Pablo Romero.

Última actualización documental: 12/10/2026.
