---
name: agents-gen
description: "MUST invoke on EVERY task that creates, edits, renames, or deletes project files, whenever the user states a durable project rule, convention, style constraint, or standing correction (e.g. 'from now on', 'apply globally', 'always/never')—even without mentioning AGENTS.md or editing files—and on direct requests to create, update, organize, or audit AGENTS.md. Maintains minimal root/subproject AGENTS.md and .agent-guides, or reports unchanged when no durable instruction impact exists. Skip pure read-only tasks that introduce no durable rules."
metadata:
  short-description: Create and maintain scoped AGENTS.md files
---

# Agents Gen

Treat `AGENTS.md` as scarce, persistent instruction context. Curate it from current project evidence and explicit user-stated durable project rules; do not turn it into a project encyclopedia or a filesystem map.

## Apply the lifecycle gate

Run this Skill in any of these situations:

1. The user directly asks to create, update, organize, audit, or fix `AGENTS.md`.
2. The user states a durable rule, convention, style/wording constraint, or standing correction for future tasks (e.g., "from now on...", "apply globally / 对全局生效", "always/never..."), even if they did not mention `AGENTS.md` and no other project files changed.
3. The current task changes any project file. Run the gate after the implementation is complete and before final handoff, even when the user did not mention `AGENTS.md`.

Skip the maintenance gate for pure discussion, research, planning, status, or review work that neither changes project files nor states a durable rule. A direct audit request remains read-only unless the user also asks for changes.

**Fast path:** If the root `AGENTS.md` already exists, the user stated no durable rule or standing correction in this turn, and the task only modified ordinary source or test files under existing scopes (without adding, removing, or renaming manifests, lockfiles, workspaces, task files, CI workflows, instruction files, linked docs, or `.agent-guides`), report `AGENTS.md: unchanged` directly without running the full inventory or loading references.

## Protect scope and ownership

1. Use the runtime-provided workspace/current directory as the project root. Resolve it to an absolute path. Do not substitute an ancestor repository or a guessed subdirectory.
2. Read every applicable parent, root, and nested `AGENTS.md` before deciding. Detect `AGENTS.override.md`, `CLAUDE.md`, symlinks, and other instruction files, but do not modify non-`AGENTS.md` files in v1. If a repository already maintains `CLAUDE.md` (or an `AGENTS.md` symlink targeting another file) and has no independent `AGENTS.md`, do not silently create a parallel `AGENTS.md` during an implicit gate; report `AGENTS.md: blocked` and ask how ownership should be unified.
3. Treat existing text and dirty worktree changes as user-owned. Make minimal edits and preserve the file's useful voice and organization.
4. If ownership is unclear, applicable instructions genuinely conflict, or a proposed edit would invent a team policy the user did not state, stop the write and report the decision needed. When the user explicitly states a durable rule inside a project workspace (including phrasing like "add this to AGENTS.md", "apply globally" / "对全局生效"), treat it as authorized intent to persist the rule in the most appropriate project instruction layer (root `AGENTS.md`, nested `AGENTS.md`, or sibling `.agent-guides/`) rather than a literal demand to append everything to the root `AGENTS.md`—unless the user explicitly insists on keeping it in one specific file. Stop and clarify scope only if it is genuinely ambiguous whether the rule targets this project or personal cross-repository preferences.

## Inspect fresh evidence

When the fast path does not apply, run the bundled read-only inventory when available:

```bash
python3 <skill-root>/scripts/inspect_agents_context.py <absolute-project-path>
```

Also inspect the relevant manifests, workspace configuration, lockfiles, task definitions, CI, tests, docs, the files changed in the current task, and any durable rules or corrections stated by the user in this turn. Discover the current independent apps, packages, services, and plugins afresh; never rely on a persisted directory map. Do not ask the user for facts the repository answers. Never assume a conclusion from a previous run is still current.

Read [the maintenance policy](references/maintenance.md) for post-change and user-stated rule decisions, and read [the rule admission and placement policy](references/rule-policy.md) whenever creating, adding, or changing instructions.

Read [the progressive-disclosure policy](references/progressive-disclosure.md) when any `.agent-guides` directory exists, a candidate rule is conditional (needed only for a named workflow or domain), an instruction file triggers size review, or the user asks to organize, shorten, split, or progressively disclose instructions. Do not load it for an ordinary unchanged maintenance gate.

## Choose the outcome

### Create

When the root `AGENTS.md` is missing, no conflicting `CLAUDE.md`/symlink ownership blocks it, and repository evidence (or an explicit user-stated durable rule) is sufficient, create the smallest useful version. On a direct creation request, also create a minimal nested `AGENTS.md` for every evidenced independent subproject that does not already have its own usable local instructions. During an implicit post-change gate in an unconfigured repository, keep the diff narrow: create nested `AGENTS.md` only for independent subprojects added or modified by the current task rather than sprawling across untouched packages. Create `.agent-guides` only for supported durable rules that are conditional inside an established instruction scope; never create empty guide structures.

Match the language of the project's maintained documentation. If the repository gives no language signal, use concise English. Render only sections with real content; use the [root skeleton](assets/root-minimal.md) and [nested skeleton](assets/nested-minimal.md) as pruning aids, not forms to fill. A multi-project root may say that each independent subproject has local guidance, but must not enumerate volatile implementation paths.

If the project is empty and the user provided no durable rule, do not fabricate purpose or commands. Report `AGENTS.md: blocked` and ask only for the missing durable project decision.

### Maintain

Compare the final project state and any user-stated durable rules from this turn against the applicable instruction hierarchy. Update whenever the task introduces, removes, or alters durable guidance—including explicit project rules, style/wording constraints, or standing corrections stated by the user. Ordinary feature implementation with no new user rules usually produces `AGENTS.md: unchanged`.

Create and maintain a nested `AGENTS.md` for each evidenced independent subproject touched or introduced by the task (and for all evidenced independent subprojects on direct creation/organization requests). Its stable purpose and technology boundary are sufficient local context even before it accumulates additional conventions. For an ordinary directory that is not an independent subproject, create a nested file only when distinct, stable instructions apply to nearly every task in that subtree.

Keep each `AGENTS.md` small and non-overlapping. Before writing to root `AGENTS.md`, check whether the rule belongs in an existing or newly evidenced child scope (such as a specific app or package) and do not repeat inherited root rules inside nested `AGENTS.md` files. Rules needed by nearly every task in their scope stay in that scope's `AGENTS.md`; conditional language, UI/component, testing, API, release, security, migration, or Git guidance goes directly into the matching scope's `.agent-guides`—even when `AGENTS.md` is still short or `.agent-guides` does not exist yet—with the root carrying the one project-wide discovery protocol. Reuse existing authoritative documents instead of copying their policy. During an explicit reorganization, move supported existing policy into guides without changing its meaning. Never invent a convention to fill a guide.

Safe, evidence-backed maintenance—including persisting explicit durable project rules stated by the user in the current turn—may be written automatically within the authorized project task. Ask before semantic deletion or rewriting of user policy, resolving a real conflict, changing ownership, or inventing a new team convention the user did not state.

### Audit

For a read-only audit, classify each existing instruction as keep, rewrite, move, automate elsewhere, ask, or remove. Include missing independent-subproject coverage, missing guide discovery, invalid guide metadata, empty guide directories, broken progressive-disclosure links, guide path indexes in `AGENTS.md`, brittle implementation paths, and directory maps. Report evidence and destination without writing files.

## Verify the accepted artifact

After a write:

1. Re-read every changed `AGENTS.md`.
2. Re-run the inventory and confirm relative links and the focused-document tree resolve.
3. Trace commands to current project evidence. State whether a command was merely verified as declared or actually executed.
4. Check the effective hierarchy for duplicate or contradictory root and nested rules.
5. When guides exist, confirm the root discovery protocol, entry descriptions, scope pairing, one-level reference structure, and all guide links are valid.
6. Confirm unrequested personal preferences, one-off task notes, volatile implementation paths, brittle directory maps, and copied reference material did not enter persistent context.
7. Run the gate a second time conceptually: without new evidence, the result must be `unchanged`.

Do not report completion from a file write alone. End with exactly one lifecycle result and a short evidence-based reason:

- `AGENTS.md: created`
- `AGENTS.md: updated`
- `AGENTS.md: unchanged`
- `AGENTS.md: blocked`
