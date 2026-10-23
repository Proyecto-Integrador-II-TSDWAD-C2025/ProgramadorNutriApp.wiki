# Accesibilidad

[Testing](Testing) · [Automatización](Automatización) · [Resultados y evidencias](Resultados-y-evidencias)

La revisión de accesibilidad de NutriApp combina chequeos automáticos y evaluación de las pantallas. Los casos se registran en la [planilla actualizada del proyecto](https://docs.google.com/spreadsheets/d/1jROUIgWU2UAcb8CTxx8KyAFsOnX4D8tRz8Q8vH4-0To/edit).

## Criterios de revisión

- Etiquetas comprensibles y orden de lectura con TalkBack.
- Áreas táctiles, contraste y mensajes de error accesibles.
- Uso con fuente ampliada y cambios de orientación.
- Encabezados, foco y anuncios de cambios de estado.

## Resultados y seguimiento

| Revisión | Estado documentado |
|---|---|
| Accessibility Test Framework | Chequeos ejecutados en el flujo instrumentado de Perfil; [reporte del 14/10/2026](Resultados-y-evidencias). |
| Accessibility Scanner | Hay resultados declarados para Plan Alimenticio y Guía en video en el Plan y la planilla; falta consolidar capturas y vincular los hallazgos con Issues. |
| Guía en video | Se conserva el FAIL de `TC-MM-ACC-01`; el Plan registra dos hallazgos de severidad baja. |
| TalkBack, fuente ampliada y revisión global | Evidencias de cierre pendientes de vincular. |

Cada hallazgo identifica pantalla, control, pauta, severidad y evidencia. Se registra en [Issues](https://github.com/Proyecto-Integrador-II-TSDWAD-C2025/ProgramadorNutriApp/issues) y se verifica después de la corrección. El chequeo de un flujo no acredita la revisión completa de la aplicación.
