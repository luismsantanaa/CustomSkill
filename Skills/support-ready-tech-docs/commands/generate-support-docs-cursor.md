Analiza el workspace actual y genera documentación técnica operativa completa usando la skill `support-ready-tech-docs`.

Objetivo:
Crear documentación útil para soporte técnico y mantenimiento del proyecto, de forma que un técnico pueda entender rápidamente el sistema y tenga base suficiente para corregir bugs o implementar mejoras.

Reglas:

- Analiza el código fuente, estructura de carpetas, archivos de configuración, dependencias, variables de entorno, scripts, CI/CD y documentación existente si aplica.
- Si la solución contiene varios proyectos, genera primero un resumen general de la solución y luego un documento por cada proyecto.
- No inventes información.
- Si un dato no puede determinarse, usa "No identificado".
- Si una conclusión es inferida, marca "Inferencia".
- Nunca expongas secretos reales en la documentación.
- Si detectas secretos hardcodeados o configuraciones inseguras, repórtalos como riesgo técnico.

Salida requerida:
Genera documentación en Markdown con esta estructura por proyecto:

1. Propósito
2. Audiencia
3. Resumen técnico
4. Rol dentro de la solución
5. Dependencias internas y externas
6. Paquetes referenciados y versiones
7. Estructura de carpetas
8. Configuración y variables de entorno
9. Flujo operativo principal
10. Puntos clave para soporte y mantenimiento
11. Troubleshooting
12. Riesgos y observaciones técnicas
13. Guía rápida para corregir bugs o hacer mejoras
14. Vacíos de información
15. Resumen ejecutivo técnico

Además:

- Incluye tablas cuando aporten valor.
- Incluye diagrama Mermaid para el flujo principal cuando sea posible inferirlo.
- Enfócate en utilidad práctica, no en texto genérico.
- Prioriza módulos críticos, puntos de entrada, configuraciones sensibles, dependencias y troubleshooting.
