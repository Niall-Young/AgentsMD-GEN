# Post-change maintenance policy

Read this reference after a task changes project files or when the user states a durable project rule in conversation.

## Decide whether the change affects persistent instructions

Update `AGENTS.md` when the final change or conversation introduces or removes one of these durable facts:

- an explicit durable rule, convention, style/wording constraint, or standing correction stated by the user in the current turn (even if no other project files changed);
- a project-wide or package-specific non-default command;
- a new package manager, workspace, runtime, build, test, typecheck, lint, or deployment entrypoint future tasks must use;
- a stable architectural boundary or ownership rule that changes where future work belongs;
- a new, moved, renamed, merged, or removed independent subproject;
- a renamed or removed document currently linked from applicable instructions;
- a new, moved, renamed, or removed `.agent-guides` entry or reference;
- a guide whose discovery protocol, description, scope, or link became invalid;
- an existing instruction that became false, contradictory, or misleading.

Normally report unchanged for:

- ordinary feature code under existing conventions;
- an internal refactor with the same workflows and boundaries;
- tests that use already documented commands;
- new ordinary directories that inherit all applicable parent guidance;
- temporary migration steps, incident notes, or facts relevant only to the current task.

## Capture user-stated durable rules

Treat explicit user directives with lasting scope—such as "from now on...", "always/never...", "apply globally / 对全局生效", or standing corrections to project copy, code style, or workflow—as valid policy evidence, not one-off task chatter.

- Treat phrases like "write this to AGENTS.md", "put it in AGENTS.md", or "apply globally / 对全局生效" as intent to persist the rule into the **project instruction system**, not as a literal command to append every rule to the root `AGENTS.md` (unless the user explicitly insists on placing it in one specific file without splitting).
- Route every captured rule through two checks before writing:
  1. **Narrowest spatial scope**: inspect changed files, existing nested `AGENTS.md` scopes, and project structure. If the rule applies only to a child app, package, or subsystem, do not write it to root `AGENTS.md`; place it in that child scope instead.
  2. **Activation frequency**: if the rule applies only to a named workflow or domain (e.g., release packaging/versioning, changelog tone, migrations, or a specific UI/icon subsystem), place it directly in the matching scope's `.agent-guides`—even when `AGENTS.md` is still short or `.agent-guides` does not exist yet—merging with any existing guide on the same workflow and adding the root discovery protocol when creating the first guide.
- Do not reject an explicit user-stated rule simply because it is stylistic or could be enforced by a linter later; if no automated check enforces it today, persist it so future tasks follow it.
- Stop and ask (`AGENTS.md: blocked`) only if the phrasing genuinely leaves unclear whether the user wants a project rule or a cross-repository personal preference.

## Maintain independent subproject scopes

Create a minimal nested `AGENTS.md` when current evidence establishes an independent app, package, service, or plugin. Its purpose and technology boundary are enough to earn the scope. Add local commands, conventions, and focused-document pointers only when evidence supports them; do not repeat inherited root guidance.

During an implicit post-change gate, create nested `AGENTS.md` files only for independent subprojects added or modified by the current task so unrelated monorepo packages are not added to the diff. On a direct creation or organization request, cover every evidenced independent subproject.

When a subproject moves or is renamed, rediscover its current root from manifests, workspace configuration, CI, and maintained documentation. Do not preserve an obsolete path map. Update stable links whose new target is unambiguous; otherwise stop and ask rather than guessing.

For an ordinary subtree that is not an independent subproject, create the nearest nested file only when all are true:

1. The subtree has at least one distinct instruction.
2. The instruction is stable and repeatedly relevant inside that subtree.
3. Keeping it at root would distract tasks elsewhere.
4. The nested file does not repeat inherited content.

When an independent subproject ceases to exist, or an ordinary nested file loses its last distinct rule, remove the file only after confirming it contains no user policy or other owned content.

## Maintain progressive disclosure

Do not opportunistically split a user's instructions during an ordinary implementation gate. Reorganize existing policy only when the user explicitly asks to organize, shorten, split, or progressively disclose it. An explicit organization request authorizes meaning-preserving movement and deduplication, not semantic rewriting or deletion.

When conditional durable guidance is created or changed, place it directly in the `.agent-guides` directory paired with the narrowest established `AGENTS.md` scope—do not park it in `AGENTS.md` merely because the file is currently short. If a guide for the same workflow already exists, merge the new rule there (or upgrade it to a guide package when substantial branches emerge) rather than splitting one workflow across `AGENTS.md` and `.agent-guides`. The first guide created in a project must also add the root discovery protocol. A guide without that protocol is not an accepted artifact.

Treat a single-file guide rename or a change between single-file and package form as discoverable movement, not a root routing change. Repair relative links inside a guide package in the same task. If a referenced authoritative document moves, update its guide link when the new target is unambiguous; otherwise stop and ask.

Do not use size thresholds as a mechanical migration rule. Around 50 lines, roughly 2,000 bytes, or an overly dense single line (~220+ characters) triggers review, but supported instructions may remain when every task in the scope needs them.

## Make automatic edits narrow

Routine automatic changes may:

- persist an explicit durable project rule, style/wording constraint, or standing correction stated by the user in the current turn;
- add or correct a verified command;
- add a pointer whose target already exists;
- create a minimal root or touched nested file when the evidence and ownership are unambiguous;
- create or update a guide for a newly evidenced conditional rule in an established scope;
- move supported policy into guides during an explicit organization request without changing its meaning;
- remove a purely factual statement whose referenced target demonstrably no longer exists, when doing so cannot change policy meaning.

Ask before:

- deleting or semantically rewriting a user-authored policy;
- choosing between conflicting parent and nested instructions;
- creating a parallel root `AGENTS.md` when `CLAUDE.md` or a symlinked instruction file already exists without an independent `AGENTS.md`;
- promoting an unrequested personal preference to a project rule;
- inventing a new team convention the user did not state, or changing the rule owner;
- modifying tool-specific files outside v1 scope.

## Report the gate

Use one result even when several instruction files were inspected:

- `created`: the project had no usable root file and now has a verified minimal one;
- `updated`: at least one applicable file changed and was read back;
- `unchanged`: the project change introduced no durable instruction impact;
- `blocked`: evidence, ownership, or conflict prevented a safe result.

Name every changed instruction and guide file. When a user asked to save a rule to `AGENTS.md` and you routed it to a nested `AGENTS.md` or `.agent-guides/` entry, add one plain-language clause explaining where it was saved and when future agents will load it. For unchanged, state the evidence class checked. For blocked, ask only the decision that cannot be derived from the project.
