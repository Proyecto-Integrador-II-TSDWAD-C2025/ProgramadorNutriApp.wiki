# Accesibilidad · Sprint 2

[Testing Sprint 2](Testing-Sprint-2) · [Sprint 2](Sprint-2-‐Conexión-Backend,-CRUDs-y-Calidad)

## Primer alcance de la aclaración de mínimos

- **ACC-01:** activar `AccessibilityChecks.enable()` en el flujo de Espresso.
- **ACC-02:** revisar 3 pantallas principales con Accessibility Scanner y
  registrar al menos 2 hallazgos como Issues con etiqueta accesibilidad y captura.

El resultado y las pantallas revisadas deben registrarse en la
[planilla del Sprint 2](https://docs.google.com/spreadsheets/d/16tmCbjcoSpipI8RmOmbiR8WhEJBT160I/edit).
No inventar hallazgos para alcanzar un número: si no se detectan, documentar
la revisión y consultar con la cátedra el criterio aplicable.

## Revisión ampliada

La consigna general también contempla TalkBack, etiquetas comprensibles,
orden de foco, áreas táctiles, contraste, fuente ampliada, anuncios de errores
y orientación. El PDF de mínimos posterga la auditoría manual completa;
registrar lo ya revisado sin afirmar una auditoría total.

Los localizadores de pruebas no deben perjudicar las etiquetas que escucha
una persona: evitar nombres técnicos como única descripción accesible.

## Evidencias y estado

| Registro | Estado |
|---|---|
| Reporte del chequeo automatizado | PENDIENTE publicar enlace |
| Capturas de Accessibility Scanner por pantalla | PENDIENTE vincular a casos e Issues |
| Issues y correcciones verificadas | [Issues del proyecto](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/issues); PENDIENTE identificar referencias |
| Informe consolidado | PENDIENTE publicar resultados, limitaciones y mejoras |

Cada hallazgo debe indicar pantalla y vista, pauta incumplida, severidad,
pasos, dispositivo/API, versión y evidencia. Una captura estática no
demuestra qué anuncia TalkBack; complementar con observación o grabación.
