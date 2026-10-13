# Ciberseguridad · Sprint 1

[Índice de Ciberseguridad](Ciberseguridad) · [Sprint 1](Sprint-1)

## Documento del sprint

[Evidencia N°2 · Plan de seguridad de NutriApp](https://docs.google.com/document/d/1G9ADx2zFCfAqvY7ie4OxKDWtXbEQtu4D/edit).

El documento registra los datos sensibles, su protección, la revisión del
backend, hallazgos asociados a OWASP y el plan de correcciones. Su alcance
es histórico: no certifica el estado actual de Railway ni del cliente móvil.

## Riesgos que se trasladan al Sprint 2

| Hallazgo o decisión del plan original | Seguimiento necesario |
|---|---|
| Valores de respaldo inseguros y credenciales administrativas fijas | Retirar secretos del código, revisar cuentas existentes y configurar variables de entorno |
| Configuración de desarrollo y CORS | Comprobar `DEBUG=False`, errores genéricos y orígenes permitidos en el entorno real |
| Acceso a datos personales y de salud | Verificar propiedad del recurso y permisos con dos cuentas distintas |
| Token sin caducidad automática | Documentar revocación, riesgo residual y decisión sobre expiración; no atribuirle un vencimiento inexistente |
| Complejidad de contraseña | Comprobar que los validadores cumplen la política acordada, no solo que exista una longitud mínima |
| Dependencias y auditoría | Identificar librerías y revisar sus riesgos antes de la entrega |

## Autenticación elegida

La sección de autenticación del plan describe **Token Authentication de Django
REST Framework**, con un token opaco y cabecera `Authorization: Token <token>`.
No es JWT. El mismo documento contiene propuestas de JWT/OAuth2, SQLCipher y
pinning: deben distinguirse de controles efectivamente implementados.

## Documentación por completar

- PDF final del plan original y referencia de entrega: **PENDIENTE vincular**.
- Constancias del curso Cisco, si corresponden: **PENDIENTE vincular**, sin declarar aprobaciones no verificadas.
- Las correcciones y sus evidencias se registran en [Ciberseguridad Sprint 2](Ciberseguridad-Sprint-2), no sobrescribiendo el diagnóstico histórico.
