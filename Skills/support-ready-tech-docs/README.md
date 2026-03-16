# support-ready-tech-docs

Skill para generar documentación técnica operativa de proyectos de software, orientada a soporte, corrección de bugs, mantenimiento y mejoras.

## Objetivo

Esta skill está diseñada para producir documentación útil para que un técnico de soporte o desarrollador que no conoce el sistema pueda:

- entender qué hace el proyecto,
- identificar su arquitectura y dependencias,
- localizar puntos de intervención,
- diagnosticar fallos,
- realizar correcciones o mejoras con menor riesgo.

## Qué genera

La skill genera documentación técnica en Markdown con secciones como:

- propósito
- audiencia
- resumen técnico
- rol dentro de la solución
- dependencias internas y externas
- paquetes y versiones
- estructura de carpetas
- configuración y variables de entorno
- flujo operativo principal
- puntos clave para soporte y mantenimiento
- troubleshooting
- riesgos técnicos
- guía rápida para corregir bugs o hacer mejoras
- vacíos de información
- resumen ejecutivo técnico

Si la solución tiene múltiples proyectos, genera además un resumen general de la solución y un documento por proyecto.

## Estructura sugerida

```text
support-ready-tech-docs/
├── SKILL.md
├── README.md
├── templates/
│   └── support-tech-doc-template.md
└── commands/
    ├── generate-support-docs.md
    └── generate-support-docs-cursor.md
```
