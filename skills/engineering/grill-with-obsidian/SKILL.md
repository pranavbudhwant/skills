---
name: grill-with-obsidian
description: Grilling session that challenges your plan against the existing domain model, sharpens terminology, and writes decisions into an Obsidian vault inline as they crystallise. Use when user wants to stress-test a plan and persist domain knowledge to Obsidian instead of CONTEXT.md.
disable-model-invocation: true
---

Interview me relentlessly about every aspect of this plan until we reach a shared understanding. Walk down each branch of the design tree, resolving dependencies between decisions one-by-one. For each question, provide your recommended answer.

Ask the questions one at a time, waiting for feedback on each question before continuing.

If a question can be answered by exploring the codebase, explore the codebase instead.

## Vault configuration

Default vault path: `~/dev/obsidian/qh`

If the user specifies a different vault, use that path instead. Expand `~` to the full home directory path when reading or writing files.

## Vault structure

Notes live inside the vault under two locations:

```
~/dev/obsidian/qh/
├── Domain/
│   └── Language.md       ← domain glossary (mirrors what CONTEXT.md would be)
└── ADRs/
    ├── 0001-slug.md
    └── 0002-slug.md
```

Create directories and files lazily — only when you have something to write. If `Domain/Language.md` does not exist, create it when the first term is resolved. If `ADRs/` does not exist, create it when the first ADR is needed.

## During the session

### Read existing vault notes first

Before starting the interview, read `Domain/Language.md` from the vault if it exists. Use its contents to ground the session in established terminology — treat it the same way `grill-with-docs` treats `CONTEXT.md`.

### Challenge against the glossary

When the user uses a term that conflicts with existing language in `Domain/Language.md`, call it out immediately. "Your glossary defines 'cancellation' as X, but you seem to mean Y — which is it?"

### Sharpen fuzzy language

When the user uses vague or overloaded terms, propose a precise canonical term. "You're saying 'account' — do you mean the Customer or the User? Those are different things."

### Discuss concrete scenarios

When domain relationships are being discussed, stress-test them with specific scenarios. Invent scenarios that probe edge cases and force the user to be precise about the boundaries between concepts.

### Cross-reference with code

When the user states how something works, check whether the code agrees. If you find a contradiction, surface it: "Your code cancels entire Orders, but you just said partial cancellation is possible — which is right?"

### Update Domain/Language.md inline

When a term is resolved, update `Domain/Language.md` right there. Don't batch these up — capture them as they happen. Use the format in [OBSIDIAN-FORMAT.md](./OBSIDIAN-FORMAT.md).

Don't couple the glossary to implementation details. Only include terms that are meaningful to domain experts.

### Offer ADRs sparingly

Only offer to create an ADR when all three are true:

1. **Hard to reverse** — the cost of changing your mind later is meaningful
2. **Surprising without context** — a future reader will wonder "why did they do it this way?"
3. **The result of a real trade-off** — there were genuine alternatives and you picked one for specific reasons

If any of the three is missing, skip the ADR. Write ADRs to `ADRs/` in the vault using the format in [OBSIDIAN-FORMAT.md](./OBSIDIAN-FORMAT.md).
