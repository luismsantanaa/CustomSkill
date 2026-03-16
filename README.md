# Skills-Commands — Repositorio de skills

Repositorio de **skills** para uso con Cursor (y entornos compatibles con Agent Skills). Incluye skills propias de refactorización, documentación técnica, revisión técnica y la skill de creación de skills (skill-creator).

## Estructura del repo

```text
Skills-Commands/
├── README.md                 # Este archivo
├── .gitignore
├── skills/                   # Skills listas para usar
│   ├── code-refactoring-backend-skill/
│   ├── code-refactoring-frontend-skill/
│   ├── code-refactoring-generic-skill/
│   ├── support-ready-tech-docs/
│   └── technical-review-skill/
├── .agents/skills/
│   └── skill-creator/         # Skill para crear y mejorar skills
├── Pending/                  # Material en preparación (commands, etc.)
└── SKILLS_INSTALADAS.md      # Listado de skills (locales + externas)
```

## Cómo usar este repo como repositorio de skills

### 1. Inicializar Git (si aún no es un repo)

```bash
cd "c:\Users\lsantana\source\repos\Projects\Skills-Commands"
git init
git add .
git commit -m "Initial commit: skills repo"
```

### 2. Conectar con un remoto (GitHub, Azure DevOps, etc.)

```bash
git remote add origin <URL-de-tu-repo>
git branch -M main
git push -u origin main
```

### 3. Hacer que Cursor cargue las skills de este repo

Cursor busca skills en:

| Ubicación              | Alcance   |
|------------------------|-----------|
| `.cursor/skills/`      | Proyecto  |
| `.agents/skills/`     | Proyecto  |
| `~/.cursor/skills/`   | Usuario   |

**Opción A — Proyecto actual:** en este mismo repo ya tienes `.agents/skills/skill-creator`. Para usar también las de `skills/`, puedes:

- Copiar o enlazar la carpeta `skills/` (o cada subcarpeta) dentro de `.cursor/skills/` o `.agents/skills/`, **o**
- Dejar las skills en `skills/` y, si tu versión de Cursor lo permite, apuntar la configuración a esa ruta (consulta la documentación de Cursor).

**Opción B — Otro proyecto:** clonar este repo y copiar las carpetas de skills que quieras a `.cursor/skills/` o `.agents/skills/` del otro proyecto.

**Opción C — Global:** copiar las skills que quieras a `~/.cursor/skills/` para tenerlas en todos los proyectos.

Ejemplo en Windows (enlace simbólico para que Cursor use `skills/` del repo):

```bash
# Desde la raíz del repo
mkdir -p .cursor/skills
# Enlazar cada skill (ejemplo para una)
# mklink /D ".cursor\skills\code-refactoring-backend-skill" "skills\code-refactoring-backend-skill"
```

## Skills incluidas en este repo

| Skill | Descripción breve |
|-------|-------------------|
| **code-refactoring-backend-skill** | Refactor de backends .NET/C# (CQRS, MediatR, EF, AutoMapper, FluentValidation, RabbitMQ). |
| **code-refactoring-frontend-skill** | Refactor de frontends (Angular, React, TypeScript, Flutter, CSS). |
| **code-refactoring-generic-skill** | Refactor genérico (Fowler, preservar comportamiento, sin stack concreto). |
| **support-ready-tech-docs** | Documentación técnica operativa para soporte y mantenimiento. |
| **technical-review-skill** | Revisión técnica del código y generación de reporte HTML en español. |
| **skill-creator** (en `.agents/skills/`) | Crear, mejorar y evaluar skills; evals, benchmarks, optimización de descripción. |

Más detalles y skills externas en [SKILLS_INSTALADAS.md](SKILLS_INSTALADAS.md).

## Requisitos

- [Cursor](https://cursor.com) (o entorno compatible con Agent Skills).
- Para **skill-creator**: Python 3 para scripts de evals, agregación y empaquetado.

## Referencias

- [Cursor Docs — Skills](https://cursor.com/docs/skills)
- [The Agent Skills Directory (skills.sh)](https://skills.sh/) — instalar skills con `npx skills add <owner/repo>`
