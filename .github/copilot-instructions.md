# Copilot Instructions for copilot-skills-lib

This repository is a library of reusable GitHub Copilot skills for consistent, expert-level code generation across Java/Spring Boot and Oracle SQL/PL/SQL development.

## Repository Purpose

- Maintain and extend Copilot skill definitions under `.github/skills/`
- Each skill has a `SKILL.md` (with YAML frontmatter) and `references/` markdown files
- Skills are loaded automatically by Copilot when context matches their `description`

## Skills

| Skill | Folder | Trigger |
|-------|--------|---------|
| `java-spring` | `.github/skills/java-spring/` | Java, Spring Boot, REST APIs, JUnit/Mockito, Gradle |
| `oracle-sql` | `.github/skills/oracle-sql/` | Oracle SQL, PL/SQL, schema design, performance tuning |

## Conventions

### Adding or Editing Skills
- Each skill lives in `.github/skills/<skill-name>/`
- `SKILL.md` must have YAML frontmatter with `name`, `description`, and optionally `argument-hint`
- The `name` in frontmatter must exactly match the folder name
- Reference files go under `references/` and are linked from the skill's `SKILL.md`

### Reference Files
- Written in Markdown with concise, actionable patterns and examples
- Cover a single domain (e.g., testing, REST API design, PL/SQL)
- Code examples must be correct and follow best practices for the target technology

### Style
- Keep skill descriptions precise — they are used by Copilot for automatic skill selection
- Reference files should be scannable: use headers, tables, and code blocks
- Do not add unnecessary prose; favor examples over explanations
