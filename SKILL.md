---
name: product-structure-blueprint
description: Universal AI skill for designing and enforcing consistent internal application structure. Use automatically when creating or changing repeated application entities such as products, widgets, categories, tabs, pages, modules, plans, integrations, settings, capabilities, or content types; when designing their code models, database schemas, API contracts, UI representation, registries, lifecycle, or documentation. Establish a canonical structural contract, reuse it across equivalent entities, model differences as explicit capabilities or extensions, and prevent one-off shapes and inconsistent implementations across code, data, API, UI, and docs.
---

# Product Structure Blueprint

Make equivalent things look and behave structurally equivalent. This skill governs the **inside of the application**: the shape, lifecycle, capabilities, contracts, and representation of repeated product entities. It complements `codebase-blueprint`, which governs where project files live.

The goal is not to make every product functionally identical. The goal is to make common structure predictable while keeping legitimate differences explicit, localized, and easy to extend.

## Core principle

> One concept, one canonical shape, one set of rules. Variations are declared extensions, not accidental forks.

A widget, product, category, tab, module, integration, or plan is an instance of a product concept. Before creating another instance, identify that concept's canonical model and structural contract. If the new instance cannot conform, first determine whether the shared model is incomplete before inventing a second shape.

## When to activate

Apply this skill automatically when the task involves:

- creating a new repeated entity or product type;
- adding a category, product, widget, tab, page, module, integration, plan, or setting;
- adding a capability shared by several entities;
- changing entity schemas, API payloads, database tables, registries, or admin forms;
- synchronizing the same concept across backend, frontend, API, database, and documentation;
- finding duplicated fields, inconsistent names, divergent lifecycles, or one-off implementations;
- reviewing whether a new feature belongs in a common model, capability, extension, or separate entity.

Do not apply it to unrelated one-off implementation details unless they establish a pattern likely to be repeated. For design or audit requests, report findings without editing files. For implementation requests, change only the affected family and layers. If the work requires a breaking contract change, destructive data migration, or a wider rollout than requested, describe the impact and get approval before proceeding.

## Definitions

- **Entity family:** equivalent application objects governed by one model, such as all OBS widgets.
- **Canonical model:** the authoritative shape and vocabulary for that family.
- **Structural contract:** required fields, types, states, lifecycle transitions, relationships, and invariants.
- **Capability:** an explicitly declared optional ability, such as `salesControl` or `overlaySettings`.
- **Extension:** family-specific data attached through a named, validated extension point.
- **Invariant:** a rule every family member must satisfy.
- **Registry/manifest:** the authoritative list of available instances and their metadata.
- **Exception:** a documented, intentional deviation with a reason and boundary; not an unexplained special case.

## Workflow

### 1. Discover the existing contract

Inspect before designing:

- existing entity types, interfaces, classes, schemas, migrations, serializers, and database tables;
- API requests/responses, validation, event payloads, and permissions;
- frontend lists, detail pages, forms, tabs, settings, and display metadata;
- registries, manifests, seed data, fixtures, and documentation;
- naming, identifiers, statuses, timestamps, versioning, ordering, visibility, and deletion conventions;
- existing capabilities and how they are enabled, persisted, exposed, and tested.

Trace one representative existing entity end to end. Treat it as evidence, not automatically as truth: identify duplicated or contradictory shapes before choosing the canonical one. Preserve compatibility when possible and identify migrations when not.

### 2. Define the entity family

Write down:

1. What objects belong to this family?
2. What do all members have in common?
3. What differs legitimately between members?
4. Which differences are capabilities, configuration, permissions, variants, or truly separate entities?
5. Who owns and consumes the data?
6. What lifecycle and states are shared?

Do not confuse a category with a new entity family merely because it has a different label. Do not merge concepts merely because they share a few fields.

### 3. Establish the canonical structural contract

Define the smallest stable common shape. It should cover identity, presentation metadata, lifecycle, configuration boundaries, capabilities, and auditability as appropriate to the domain. For example:

```text
Entity
├── id / stable key
├── type / family discriminator
├── name and description
├── slug or machine identifier
├── category or grouping
├── icon / visual metadata (when applicable)
├── status and lifecycle state
├── capabilities
├── settings / configuration
├── permissions or availability rules
├── version / compatibility metadata
├── createdAt / updatedAt
└── extension data (only through named extension points)
```

This is a reasoning example, not a mandatory schema. Remove fields that do not serve the application. Add fields required by the domain. Keep one vocabulary: choose `status` rather than mixing `state`, `enabled`, `active`, and `isLive` for the same meaning.

Document the contract in the project's existing source of truth. Depending on the stack, this may be a domain model, JSON Schema, OpenAPI schema, protobuf, database schema, typed interface, or a dedicated product-structure document. Do not maintain competing canonical definitions without a generation or verification strategy.

### 4. Separate common structure from variation

Use this decision order:

1. **Common field/invariant:** add it to the canonical contract.
2. **Optional shared behavior:** model it as a named capability with a consistent shape.
3. **Family-specific data:** use a named extension or typed variant with validation.
4. **Different lifecycle, ownership, or semantics:** create a separate entity family.
5. **Temporary migration state:** isolate it, label it, and give it an exit plan.

For example, if all widgets may optionally control sales, do not add unrelated fields to each widget. Define a shared capability:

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

Decide scope from the product requirements, not from the first implementation you find. If sales control is required for the widget family, every widget must support both operations through the same contract; a missing implementation is a conformance gap. If it is category-specific, define which categories require it. If it is genuinely optional, choose one canonical representation for unsupported instances (explicit `supported: false` or absence) and use it consistently. Do not silently downgrade a family requirement to optional or expand an existing product feature to unrelated entities without authorization.

Use the same capability name, state semantics, validation, permission checks, API mapping, UI control pattern, and tests across supporting widgets. `supported` describes whether the instance implements the capability; `enabled` is its current setting, not a permission grant. Derive operations from the capability contract where practical. Do not introduce aliases such as `canSell` or parallel storage with conflicting semantics. Keep widget-specific behavior behind the shared contract.

### 5. Synchronize all representations

When an entity changes, inspect every representation and update them coherently:

```text
Domain model
  → persistence schema / migration
  → validation and serialization
  → API contract / events
  → registry or seed data
  → frontend state and UI metadata
  → permissions and feature flags
  → tests and fixtures
  → product documentation
```

Prefer deriving representations from one source where tooling supports it. Otherwise establish a verification check so fields and names cannot silently drift. A field is not complete if it exists only in the database or only in the UI.

Keep these distinctions explicit:

- domain identity is not a display label;
- persisted configuration is not runtime state;
- capability support is not capability activation;
- availability is not authorization;
- category metadata is not business logic;
- a UI tab is not automatically a domain entity.

### 6. Register instances consistently

For repeated products, use one registry, manifest, factory, or discovery mechanism where practical. Each entry should follow the same metadata contract:

```json
{
  "id": "chat-overlay",
  "type": "obs-widget",
  "name": "Chat Overlay",
  "category": "community",
  "status": "active",
  "capabilities": ["appearance", "salesControl"],
  "configSchema": "schemas/widgets/chat-overlay.json",
  "version": "1.0.0"
}
```

Keep registry metadata separate from implementation code when that improves discovery and administration. Do not create a registry merely to hide arbitrary conditional logic. The registry must be validated and have one ownership rule.

### 7. Implement by conformance

When adding an instance:

1. locate the canonical family contract;
2. reuse its base model, factory, repository, serializer, validator, and UI pattern when available;
3. add only instance-specific configuration or extension data;
4. declare capabilities using existing names and semantics;
5. register the instance through the standard mechanism;
6. update persistence, API, UI, permissions, fixtures, and docs;
7. add conformance tests for common behavior and focused tests for the variation;
8. run schema/type, migration, API, unit, integration, and UI checks relevant to the change.

If the existing abstraction blocks a legitimate requirement, improve the shared abstraction first when at least two members need the same concept. Avoid speculative generalization for a single hypothetical future case.

### 8. Review existing drift

When auditing a family, build a comparison table:

| Concern | Canonical rule | Entity A | Entity B | Action |
|---|---|---|---|---|
| identifier | stable machine key | conforms | legacy alias | migrate/document |
| lifecycle | `draft/active/archived` | conforms | custom flags | consolidate |
| sales control | capability contract | conforms | private field | migrate |
| configuration | schema reference | conforms | unvalidated JSON | add validation |

Classify differences as:

- intentional and documented;
- legacy and scheduled for migration;
- accidental inconsistency;
- evidence that the family boundary is wrong.

Fix the smallest high-value inconsistency first. Do not rewrite every entity solely for aesthetic uniformity.

## Required invariants

Unless the project explicitly defines otherwise:

- equivalent entities use the same identifier, naming, state, and timestamp semantics;
- common fields have one canonical name and compatible type;
- lifecycle transitions are validated and do not bypass permissions;
- optional capabilities are explicit and discoverable;
- unsupported capabilities cannot be silently enabled;
- configuration is schema-validated at the boundary;
- API, persistence, domain, and UI representations do not contradict one another;
- new instances are registered and documented through the normal path;
- exceptions have a reason, owner, scope, and migration or review condition;
- tests cover both shared conformance and legitimate variation.

## Anti-patterns to reject

Reject or challenge:

- copy-pasting a prior entity and renaming it;
- per-entity field aliases for the same concept;
- boolean proliferation (`isEnabled`, `active`, `enabled`, `live`) without defined distinctions;
- putting every optional field into one giant nullable model;
- a generic `metadata` or `options` bag used to avoid defining a contract;
- capabilities implemented only in the UI or only in the database;
- separate registries with conflicting truths;
- one-off API shapes for equivalent entities;
- hidden special cases in factories, conditionals, or migrations;
- using inheritance when composition, capabilities, or typed variants better express the model;
- forcing unrelated entities into one universal schema;
- changing a shared contract without updating consumers and migration paths.

## Documentation contract

Maintain a product-structure document when the project has repeated entities. Use the existing equivalent if present; otherwise prefer a root `PRODUCT_STRUCTURE.md` or a domain-local document. Keep it navigational and actionable:

```markdown
# Product Structure

## Entity Families
- `Widget` — canonical model and lifecycle
- `Category` — grouping metadata and relationships

## Canonical Contracts
Links to types, schemas, migrations, API contracts, and registries.

## Shared Capabilities
| Capability | Supported by | Contract | Persistence | UI/API behavior |

## Invariants
Rules every family member follows.

## Extension Points
Where family-specific variation is allowed.

## Exceptions and Migrations
Intentional deviations, owner, reason, and exit plan.

## Adding a New Entity
The conformance checklist and verification commands.
```

Update this documentation when a family, capability, lifecycle, registry, or exception changes. Link to code rather than duplicating large schemas.

## Conformance checklist

Before declaring a new or changed entity complete:

- [ ] The correct entity family was identified.
- [ ] The canonical model and source of truth were inspected.
- [ ] Common fields reuse canonical names and types.
- [ ] New shared behavior is a capability or common contract, not a one-off field.
- [ ] Legitimate variation is isolated in a typed extension or variant.
- [ ] Persistence, domain, API, events, UI, permissions, and docs agree.
- [ ] The entity is registered through the standard mechanism.
- [ ] Shared lifecycle and state transitions are enforced.
- [ ] Unsupported capabilities cannot be used accidentally.
- [ ] Conformance tests and variation tests exist.
- [ ] Exceptions are documented with a reason and follow-up.
- [ ] Relevant validation and tests pass, or failures are reported honestly.

## Response format for structural decisions

When the task requires an architectural explanation, report:

1. **Entity family** — what is being modeled and why it belongs there.
2. **Canonical contract** — shared fields, states, relationships, and invariants.
3. **Variation model** — capabilities, extensions, or reason for a separate family.
4. **Cross-layer impact** — code, data, API, UI, permissions, tests, and docs.
5. **Migration/compatibility** — how existing instances remain safe.
6. **Verification** — conformance checks and commands run.

For a small implementation, keep the explanation short and focus on the changed contract and files.

## Documentation and context continuity

Keep documentation current during the work, not in a final cleanup pass. When a change affects behavior, structure, contracts, data, operations, security, or user-visible behavior, update the nearest authoritative project document in the same slice and record the verification result. If no documented claim changed, do not create noise.

Use the project's existing instruction entry point for agent navigation. Prefer one shared root `AGENTS.md` when the project uses it; for Claude Code, respect the existing `CLAUDE.md` and use `@AGENTS.md` only when supported and appropriate; for OpenCode and other clients, follow their documented instruction-file discovery. Do not create duplicate instruction files merely because several clients exist.

In that entry point, maintain a short routing table with concrete links: the exact skill name and URL/path to its `SKILL.md`, the relevant project document path/section, and when to consult it. Link to the actual checked-out file for project-local skills and to a reviewed repository URL or pinned revision for external skills. Links route context; they do not imply that a client will automatically load another skill.

Before handoff or expected context compaction, update the existing issue, plan, PR, or task record with: objective and non-goals; decisions and reasons; exact changed paths; relevant skill/document links; commands and results; unresolved questions; and one concrete next action. Never put secrets, private prompts, or unverified assumptions in these records. On resume, read the project instruction entry point, then the task record and only the linked sources needed for the next action. Confirm important facts against the current files and diff; treat summaries as pointers, not authority.

