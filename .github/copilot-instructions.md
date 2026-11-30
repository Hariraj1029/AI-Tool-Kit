# Repository Instructions — AI-Tool-Kit

<!--
  Repo-wide instructions for GitHub Copilot.
  Keep this file concise and high-signal; put file-type or path-specific rules
  in `.github/instructions/*.instructions.md`.
-->

## Project Overview

**AI-Tool-Kit** is a collection of reusable AI customization artifacts — Copilot
instructions, custom agents, reusable prompts, and Agent Skills — designed to
standardize LLM workflows, prompt engineering, and platform-specific tooling.

<!-- TODO: Expand with your primary target platforms (e.g., Kore.ai Artemis / XO
     Platform, AI for Service, OpenAI, Gemini, Claude) and intended audience. -->

## Repository Structure

Place new or updated assets in the appropriate `.github/` directory:

- `.github/copilot-instructions.md` — Repository-wide baseline context and rules (this file).
- `.github/instructions/` — Path-scoped rules (`*.instructions.md` with `applyTo` frontmatter).
- `.github/prompts/` — Reusable task prompts (`*.prompt.md`) for common workflows.
- `.github/agents/` — Custom Copilot agent definitions (`*.agent.md`).
- `.github/skills/` — Modular Agent Skills (`<skill-name>/SKILL.md`), optionally accompanied by:
  - `examples/` — Concrete input/output or prompt templates.
  - `references/` — Supporting guides, schemas, or guardrails referenced by `SKILL.md`.
  - `resources/` — Static assets or data templates used by the skill.

## Authoring Conventions

### Naming & Formatting

- Use `kebab-case` for skill directories, prompt files, instruction files, and agent files.
- Keep `SKILL.md` focused on workflow logic and core rules; move lengthy examples or lookup tables into `examples/` and `references/` and link to them with relative paths.
- Use clear Markdown headings, tables for structured comparisons, and fenced code blocks with explicit language tags (`text`, `yaml`, `json`, `markdown`).

### Frontmatter Requirements

- **Skills (`SKILL.md`)**: Include YAML frontmatter with `name` (matching the folder name) and a clear `description` stating both what the skill does and when to trigger it.
- **Scoped Instructions (`*.instructions.md`)**: Include `applyTo` glob patterns so rules only load for relevant files.
- **Prompts / Agents**: Include descriptive metadata (`description`, and `tools` / `model` where applicable) in YAML frontmatter.

### Prompt & Template Standards

- Separate **System Prompt** (role, task, rules, output format, fallback, guardrails) from **User Prompt** (dynamic runtime inputs).
- Prefer concrete, testable constraints over vague directives (e.g., specify exact fallback behavior and output schemas).
- Keep placeholder syntax consistent per target platform (e.g., `{{context.*}}` for Kore.ai, `{variable}` for generic APIs) and avoid mixing conventions within a single template.

## Behavioral Rules

### Do

- Inspect existing skills and references in `.github/skills/` before creating new ones so tone, structure, and conventions stay consistent.
- Ask clarifying questions or clearly state assumptions when requirements (target platform, channel, output schema, or fallback behavior) are ambiguous.
- Verify all relative links inside Markdown files resolve to real files in the repository.

### Don't

- Do not duplicate long instruction blocks across multiple files; link to a shared reference instead.
- Do not hardcode secrets, API keys, tokens, or real customer/PII data in examples or prompts.
- Do not invent undocumented platform variables, API endpoints, or schemas — verify or mark them clearly as placeholders.

## Commands & Validation

<!-- TODO: Add linting, markdown validation, or test commands once tooling is configured (e.g., markdownlint, YAML frontmatter checks, custom scripts). -->

## Review Checklist

Before finishing changes to any toolkit artifact, verify:

- [ ] File is placed in the right `.github/` subdirectory with `kebab-case` naming.
- [ ] YAML frontmatter is valid and accurately describes scope/triggers.
- [ ] Instructions are specific, non-contradictory, and define explicit edge-case/fallback handling.
- [ ] Relative links to `examples/`, `references/`, or `resources/` are valid.
- [ ] No sensitive data or hardcoded credentials are present.
