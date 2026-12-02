# Product Structure Blueprint

Universal, agent-agnostic AI skill for designing consistent internal application structure.

> **Same concept, same contract. Variations are explicit.**

Product Structure Blueprint helps AI coding agents model repeated application entities—widgets, products, categories, tabs, pages, modules, integrations, plans, settings, and capabilities—with one predictable structure across domain code, database, API, UI, permissions, tests, registries, and documentation.

## What it does

- discovers the existing canonical model before creating another entity;
- distinguishes shared structure from legitimate product variation;
- models optional behavior as consistent capabilities;
- keeps code, persistence, API, UI, permissions, and docs synchronized;
- uses registries/manifests and conformance checks for repeated entities;
- documents invariants, extension points, exceptions, and migrations;
- prevents one-off fields and inconsistent lifecycle/state implementations.

This skill does not force every entity to have the same functionality. It ensures that equivalent entities have the same structural contract, while differences are explicit and validated.

## Example: OBS widgets

All widgets can share identity, metadata, lifecycle, settings, version, and capability declarations. A widget supporting sales control declares the standard capability:

```json
{
  "capabilities": {
    "salesControl": {
      "supported": true,
      "enabled": false,
      "operations": ["enable", "disable"]
    }
  }
}
```

The implementation must not invent unrelated names such as `canSell` or `salesEnabled` for the same concept.

## Universal Agent Skills format

The skill is distributed as a plain `SKILL.md` with standard YAML frontmatter, so it can be consumed by agents supporting the Agent Skills convention, including Claude Code, Codex, OpenCode, Cursor, Gemini CLI, and other compatible clients.

## Installation

### Using `npx skills`

```bash
npx skills add happycloudwtf/product-structure-blueprint
```

### Manual installation

Copy `SKILL.md` into the skills directory supported by your agent. Common locations include:

```text
.claude/skills/product-structure-blueprint/SKILL.md
.agents/skills/product-structure-blueprint/SKILL.md
.github/skills/product-structure-blueprint/SKILL.md
```

## Activation

The skill is intended for automatic activation when an agent creates or changes repeated application entities, product modules, categories, widgets, tabs, capabilities, API/database models, or registries.

You can also explicitly request it:

```text
Use Product Structure Blueprint to add this widget using the canonical structure of the existing widgets.
```

## Relationship to Codebase Blueprint

- [`codebase-blueprint`](https://github.com/happycloudwtf/codebase-blueprint) defines **where project code and resources live**.
- `product-structure-blueprint` defines **how repeated application concepts are modeled consistently**.

Use both for substantial new projects or cross-layer features. See the [Blueprint Skills catalog](https://github.com/happycloudwtf/codebase-blueprint/blob/main/BLUEPRINTS.md) for specialists in API contracts, storage, workflows, and other concerns.

## Design principles

1. Discover before designing.
2. One concept, one canonical shape.
3. Shared behavior belongs in shared contracts.
4. Variations belong in capabilities or typed extensions.
5. Different semantics deserve different entity families.
6. One source of truth, or automated synchronization.
7. Exceptions must be explicit and documented.
8. Verify conformance across every application layer.

## Repository

[github.com/happycloudwtf/product-structure-blueprint](https://github.com/happycloudwtf/product-structure-blueprint)

## License

MIT
