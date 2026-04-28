# copilot-skills-lib

A library of reusable GitHub Copilot skills for consistent, expert-level code generation across Java/Spring Boot and Oracle SQL/PL/SQL development.

## Skills

| Skill | Trigger | Coverage |
|-------|---------|----------|
| [`java-spring`](.github/skills/java-spring/) | Java, Spring Boot, REST, tests, Gradle | Spring Boot best practices, Java coding standards, JUnit/Mockito testing, Gradle builds, REST API design, exception handling & logging |
| [`oracle-sql`](.github/skills/oracle-sql/) | Oracle SQL, PL/SQL, schema, performance | SQL queries, PL/SQL packages/procedures, Oracle functions, index & performance tuning, DDL conventions, transactions |

## Structure

```
.github/
└── skills/
    ├── java-spring/
    │   ├── SKILL.md
    │   └── references/
    │       ├── spring-boot.md
    │       ├── coding-standards.md
    │       ├── testing.md
    │       ├── gradle.md
    │       ├── rest-api.md
    │       └── error-handling.md
    └── oracle-sql/
        ├── SKILL.md
        └── references/
            ├── sql-queries.md
            ├── plsql.md
            ├── oracle-functions.md
            ├── performance.md
            ├── schema-design.md
            └── transactions.md
```

## Usage

Skills are automatically discovered and loaded by GitHub Copilot when the context matches their `description`. You can also invoke them explicitly:

- Type `/java-spring` in Copilot Chat to activate the Java & Spring Boot skill
- Type `/oracle-sql` in Copilot Chat to activate the Oracle SQL & PL/SQL skill

To use these skills in another project, copy the `.github/skills/` directory into that project's root, or reference this repository as a submodule.

## Adding Skills

1. Create a new folder under `.github/skills/<skill-name>/`
2. Add `SKILL.md` with YAML frontmatter (`name`, `description`)
3. Add reference files under `references/` (linked from `SKILL.md`)
4. Ensure `name` in frontmatter matches the folder name exactly
