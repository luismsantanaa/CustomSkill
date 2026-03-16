# Skills instaladas en el proyecto

Listado de las skills configuradas en este repositorio (`.cursor/skills/`) y, cuando aplica, el **comando de instalación** según [skills.sh](https://skills.sh/) (The Agent Skills Directory).

---

## Comando genérico en skills.sh

```bash
npx skills add <owner/repo>
```

Para instalar **una skill concreta** de un repo que tiene varias:

```bash
npx skills add <owner/repo> --skill <nombre-skill>
```

---

## Listado de skills

| # | Skill (id) | Descripción breve | Comando instalación (skills.sh) |
|---|------------|-------------------|----------------------------------|
| 1 | **api-design-principles** | Principios de diseño para APIs REST y GraphQL. | `npx skills add wshobson/agents --skill api-design-principles` |
| 2 | **architecture-patterns** | Patrones de arquitectura backend (Clean, Hexagonal, DDD). | `npx skills add wshobson/agents --skill architecture-patterns` |
| 3 | **code-refactoring-backend-skill** | Refactor de backends .NET/C# (CQRS, MediatR, EF, etc.). | Solo en este proyecto (no listada en skills.sh). |
| 4 | **code-refactoring-frontend-skill** | Refactor de frontends (Angular, React, TS, Flutter). | Solo en este proyecto (no listada en skills.sh). |
| 5 | **database-schema-design** | Diseño de esquemas PostgreSQL/MySQL, normalización, restricciones. | `npx skills add supercent-io/skills-template --skill database-schema-design` |
| 6 | **dotnet-backend-patterns** | Patrones C#/.NET para APIs, EF Core, Dapper, xUnit. | Solo en este proyecto (no listada en skills.sh). |
| 7 | **executing-plans** | Ejecutar un plan de implementación con puntos de revisión. | `npx skills add obra/superpowers --skill executing-plans` |
| 8 | **security-best-practices** | Buenas prácticas de seguridad (HTTPS, CORS, OWASP Top 10, etc.). | `npx skills add supercent-io/skills-template --skill security-best-practices` |
| 9 | **skill-orchestrator** | Guía para elegir la skill adecuada según la tarea. | Solo en este proyecto (no listada en skills.sh). |
| 10 | **support-ready-tech-docs** | Documentación técnica operativa para soporte y mantenimiento. | Solo en este proyecto (no listada en skills.sh). |
| 11 | **systematic-debugging** | Depuración sistemática: causa raíz antes de proponer fixes. | `npx skills add obra/superpowers --skill systematic-debugging` |
| 12 | **test-driven-development** | TDD al implementar features o bugfixes. | `npx skills add obra/superpowers --skill test-driven-development` |
| 13 | **verification-before-completion** | Verificar con evidencia antes de afirmar que algo está completo. | `npx skills add obra/superpowers --skill verification-before-completion` |
| 14 | **writing-plans** | Escribir planes cuando hay spec o requisitos multi-paso. | `npx skills add obra/superpowers --skill writing-plans` |

---

## Repositorios de skills.sh usados en este listado

| Repo | Skills relacionadas |
|------|----------------------|
| [obra/superpowers](https://github.com/obra/superpowers) | systematic-debugging, writing-plans, test-driven-development, executing-plans, verification-before-completion |
| [wshobson/agents](https://github.com/wshobson/agents) | api-design-principles, architecture-patterns |
| [supercent-io/skills-template](https://github.com/supercent-io/skills-template) | database-schema-design, security-best-practices |

---

## Instalar todas las skills disponibles en skills.sh

Para instalar en bloque las que sí están publicadas (por repo):

```bash
npx skills add obra/superpowers
npx skills add wshobson/agents
npx skills add supercent-io/skills-template
```

Las skills **solo locales** (code-refactoring-backend, code-refactoring-frontend, dotnet-backend-patterns, skill-orchestrator, support-ready-tech-docs) están únicamente en `.cursor/skills/` de este proyecto y no tienen comando en skills.sh.

---

*Referencia: [The Agent Skills Directory](https://skills.sh/), [CLI docs](https://skills.sh/docs/cli).*
