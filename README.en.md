# Harness Audit

English | [简体中文](./README.md)

> Audit your agent rules: which constraints guard real boundaries, and which are just patches for yesterday's models.

A read-only Agent Skill that audits harness instructions (`AGENTS.md`, `CLAUDE.md`, project rules and skills) for over-constraint, duplication, conflict and stale rules. It backs each finding with file-and-line evidence, protects real boundaries, and proposes a controlled test before anything is deleted.

## Why you need it

Agent rule files tend to blend two very different kinds of rules. Some are patches for model weaknesses: if the model can't plan, a rule mandates an outline before drafting; if it forgets to check, another demands three self-reviews after every edit. After a model upgrade, such rules may no longer be necessary, yet they still consume context and attention on every turn. The other kind consists of boundaries that must hold: permissions, approvals, secrets and privacy, production data, irreversible actions, auditing, rollback, and hard cost caps.

**Harness Audit separates the two before deciding what to trim.** It is a read-only Agent Skill: it only produces evidence-backed candidates, and you decide whether to change or remove anything. Whether a rule is truly obsolete is settled by a controlled test, not a guess.

## Install

You need a host that supports Agent Skills (`SKILL.md`) and Git. For example, install it into Claude Code's personal skills directory:

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/lifangjin/harness-audit.git ~/.claude/skills/my-harness-audit
```

> The skill's `name` in `SKILL.md` is `my-harness-audit`, which differs from the repository name `harness-audit`. If your host validates directory names against the skill name, name the directory `my-harness-audit`.

For other hosts, place the repository in the skills directory they load. Common locations:

| Host | Typical install location (name the directory `my-harness-audit`) |
| --- | --- |
| Claude Code | `~/.claude/skills/` (personal) or `.claude/skills/` (project) |
| opencode | `~/.config/opencode/skills/` (global) or `.opencode/skills/` (project) |
| DeepSeek Harness | `~/.dsh/skills/` |

Locations may vary by host version; check your host's documentation. To update:

```bash
git -C ~/.claude/skills/my-harness-audit pull
```

## Usage

Once installed, just ask in natural language—no commands to memorize:

- "Audit this project's AGENTS.md and CLAUDE.md."
- "Review the instructions under .opencode/skills for over-constraint."
- "Should this rule stay or go?"
- "Trim .claude/CLAUDE.md—give me a report first, don't edit anything."
- "We upgraded our model. Re-audit the project rules and tell me what might be removable."

On hosts that support explicit skill invocation, mention `my-harness-audit` by name. Naming the target model, your everyday tasks, or specific files will make the audit more relevant.

## Audit scope

By default, it audits only the instruction surface—not the entire repository:

| Surface | What is covered |
| --- | --- |
| `AGENTS.md` | The effective `AGENTS.md` starting from the workspace root, plus rule files it explicitly references |
| `CLAUDE.md` family | Root `CLAUDE.md`, `.claude/CLAUDE.md`, nested `CLAUDE.md` files along the target path, `CLAUDE.local.md` (local overrides), and files imported via `@path` |
| Skill instructions | Task-relevant `SKILL.md` files, e.g. `.opencode/skills/<name>/SKILL.md` |
| Other files you name | Any other prompts, rules, or config files you point to |

When both `AGENTS.md` and `CLAUDE.md` exist, both are audited: evidence is gathered separately, then checked for cross-file duplication, contradictions, or rules updated on only one side. If the current host does not load a file, the report notes that its content was reviewed but is not guaranteed to take effect at runtime.

System prompts, runtime-injected reminders, and subagent instructions that do not live in visible files are outside the default scope. The report marks them as "not covered" instead of guessing. Conclusions are limited to the files reviewed. Anything not found is reported as "not found within the reviewed scope", not as proof that it does not exist.

## How the audit works

1. **Inventory the rules**: use file search and read tools (such as `glob` and `grep`) to find every file in scope, recording its path, line count, and character count. Extract each binding sentence and note its location, quote, strength (must / must not / default / suggestion), scope, and verifiability.
2. **Boundaries first, then practice**: rules that constrain external consequences are **boundaries** and are kept by default. Rules that constrain project facts or delivery standards are **facts or acceptance criteria**, and are changed only when stale, duplicated, or conflicting. Tone and style preferences with no external consequence are **preferences**. Only what remains—**practice rules**—enters the capability-patch candidate pool.
3. **Check the nine signals**: systematically look for fixed workflows, repeated verification, overly narrow tool restrictions, and the other signals in the table below.
4. **Assign a status and a reason**: every candidate must explain why it is suspect; labels alone are not enough.
5. **Deliver a report**: by default it returns a report, not a fully rewritten `AGENTS.md`. When the user asks for edits, only confirmed items are changed.
6. **Decide by experiment**: for the top 1–3 deletion or rewrite candidates, provide a single-variable comparison plan. Anything not yet run is marked "pending test".

Reports include the audit date: after a model upgrade or a change in tasks, conclusions may need to be revisited.

## Nine signals of over-constraint

| # | Signal | Typical sign |
| --- | --- | --- |
| 1 | Fixed workflow and steps | Prescribing what comes first and what follows, even the order of thought |
| 2 | Repeated verification and layered review | Checking the same thing many times, or requiring review at every step |
| 3 | Thinking scaffolds and forced reasoning | Mandatory step-by-step thinking, restating the task first, or fixed tags for reasoning output |
| 4 | Overly narrow tool restrictions | Allowing only one tool, or hard-coding a choice that could be configured |
| 5 | Mandatory division of labor and fixed subagents | Assigning a fixed role regardless of task size, or predefining roles |
| 6 | Shouted reminders | Replacing clear boundaries or reasons with MUST, IMPORTANT, "always", or "under no circumstances" |
| 7 | Unscoped absolutes | "Always", "all", "never", "under no circumstances"—with no applicable conditions |
| 8 | Deciding situational judgment for the model | Hard-coding what the task could decide for itself, e.g. "no comments by default" |
| 9 | Length, duplication, staleness, and budgets | Duplicated or conflicting rules, references to missing paths or versions, tiny budgets, global files stuffed with single-task workflows |

Signals are leads, not hard rules. First rule out external boundaries, project facts and preferences, acceptance criteria, and background, and only then ask whether something belongs in the candidate pool. See [`references/signals.md`](references/signals.md) for the complete checklist and false-positive notes.

## What the report contains

The report always has six parts:

1. **Scope and limits**: which files were audited, whether the current model is known, and which layers were not covered.
2. **Overview**: file counts, line counts, and word counts for `AGENTS.md`, `CLAUDE.md`, and skill instructions separately, plus counts of kept items, candidates, and issues.
3. **Top candidates**: the first few candidates in priority order, each with location, quote, type, why it is suspect, recommended action, and status.
4. **Boundary keep-list**: boundary rules that must not be removed, so trimming does not hit them by mistake.
5. **Test plan**: baseline, variant, tasks, metrics, and decision rule for each candidate.
6. **Next step**: a single recommended action, which the user decides whether to execute.

Each finding has one of five statuses: keep, rewrite, deletion candidate, conflict or stale, or needs more information. Severity indicates priority only: first the cost of deleting something wrongly, then the attention or tokens it consumes, then how broadly it applies. The audit does not pad the list by presenting things that should be kept as candidates.

Example (format illustration only):

```markdown
### C1 | Deletion candidate | Medium
- Location: AGENTS.md:L18-L22
- Quote: "After every edit, review your own changes before moving on."
- Type: repeated verification
- Why suspect: final acceptance is already covered by tests and type checks; if they catch regressions, the intermediate self-review may just be a patch for an old model weakness.
- Suggestion: drop the intermediate self-review; keep one final acceptance check.
- Verification: pending test
```

## Test, don't guess

Static analysis can only surface candidates; it cannot prove that a rule is truly redundant for the current model. For the top 1–3 deletion or rewrite candidates:

- **One variable at a time**: delete or rewrite exactly one rule; keep every other rule, the model, the tools, and the tasks unchanged.
- **Everyday tasks**: choose 3–5 common tasks, including at least one long task; don't draw conclusions from toy problems.
- **Metrics**: externally verifiable completion (tests, acceptance criteria, deliverables), plus tokens, cost, turns, elapsed time, and boundary-violation events.
- **Decision**: consider deletion only if the variant's completion does not drop and cost or turns are lower; if completion drops, keep the rule; if it was never run, write "pending test".
- **Boundaries do not take part in deletion experiments**: permissions, approvals, irreversible actions, auditing, and hard budgets can have their parameters tuned, but are never "delete it and see".

## When to use it—and when not to

Good fit:

- Before or after a model upgrade, to revisit whether rule files are still needed
- Rule files keep growing; `AGENTS.md` and `CLAUDE.md` duplicate, drift, or contradict each other
- You want to trim `AGENTS.md`, `CLAUDE.md`, or skill instructions without accidentally removing safety boundaries
- You are not sure whether a rule is a project requirement, a user preference, or a model-weakness patch

Not a good fit:

- Ordinary code review, code-quality or security-vulnerability scanning
- Automatically rewriting your rule files
- Claiming a rule is definitely harmful—that takes a test
- Auditing invisible system prompts, runtime-injected reminders, or subagent-private instructions

## Repository layout

```
.
├── SKILL.md              # Skill entry: core principles, audit workflow, report template
├── references/
│   └── signals.md        # Nine signals, false positives, common structural issues
├── README.md             # 简体中文
└── README.en.md          # English
```
