---
name: smart-delegate
description: >
  Routes work to the cheapest capable agent or model and delegates execution instead of doing it
  inline. Use for installing or downloading dependencies, running commands, builds, or tests,
  finding where something is defined, writing code, tests, or docs, multi-file exploration,
  reviews, research, and any parallel or multi-step work, or when the user asks to delegate or
  use agents.
allowed-tools: Bash(python3 *load-config.py*)
---

# Smart Delegate

Delegate the work. This skill exists so the reasoning tier spends its tokens on reasoning and
delegates the rest to the cheapest model that can reliably do it. Quality comes first: pick the
least expensive model that can reliably complete the task, and prefer the more capable one when
uncertain. A weak answer from a cheaper model costs more in rework than the stronger model would
have.

This skill selects the model for an assignment and launches it. When the selected profile has an
`invocation`, follow it as the delegation mechanism (for example a CLI such as `codex` or
`opencode`). Otherwise use the host environment's own delegation tools. Run slow invocations in the
background with a time limit.

## Active configuration

Every time this skill is invoked, the active configuration is loaded by
`scripts/load-config.py` and injected below with YAML comments removed. Use only this injected
text, or the loader's own output when the host did not run the command. Do not read the
configuration files yourself, and do not ask the user to paste them.

!`python3 "${CLAUDE_SKILL_DIR}/scripts/load-config.py"`

If that line is still visible as text, the host did not run it. Run the loader yourself and use its
output as the active configuration:

    python3 <this skill's directory>/scripts/load-config.py

The loader lives next to this file, so the directory is the one holding this SKILL.md. Common
locations: `~/.agents/skills/smart-delegate/scripts/`, `~/.config/opencode/skills/smart-delegate/scripts/`,
`~/.claude/skills/smart-delegate/scripts/`. Run it with no arguments to print the active
configuration, or with `--check` to validate it. Never guess flags, and never ask the user to paste
the configuration.

The script uses the first file found and does not merge: `.smart-delegate/config.yaml` in the
current project, then `~/.config/smart-delegate/config.yaml`, then the bundled
[config.yaml](config.yaml) defaults. The bundled Fast tier tries the free OpenCode profile
before its host-native fallback. With no injected text and no configuration file, route using the models
and delegation tools available in the environment.

## Provider routing is execution routing

Build one routing table from the active configuration for the run. Compare all suitable profiles,
including external providers, before choosing a worker. The host's native agents are not preferred
merely because they are easier to invoke. A configured external invocation is the execution path,
not advice for a native agent to imitate that provider.

For each assignment, select capability first, then configured priority among equally suitable
profiles. Identify whether the profile uses a native agent or an external invocation. Invoke an
external profile through its configured CLI/API directly when supported; a native launcher may
start and monitor that invocation, but must not do the assignment itself or start a second copy.
Do not require an external model ID to appear in the host's native model list. Resolve availability
through the configured provider mechanism. Use only supported tools and permitted model overrides.

Record selected profile, actual provider/model when known, invocation, and worker handle in the
coordination ledger or result. Reuse availability findings within a run. If an invocation fails,
preserve the diagnostic and record the reason before selecting the next suitable profile. Never
silently replace a configured external worker with a host-native worker. Missing credentials,
executables, or unresolved placeholders are availability failures, not permission to invent flags
or model IDs. If no permitted route remains, report a blocker.

Multiple providers do not imply calling every provider for every task. Honor configured preferences
and use cross-provider review when requested or useful for independence. If priorities always favor
a native profile, it can legitimately win every equally suitable task; explain that routing outcome
rather than claiming provider diversity. Do not manufacture extra tasks to distribute calls.

When you delegate, pass the selected profile's `invocation` text verbatim in the assignment, along
with its `description` when it helps the delegate. Do this on every delegation, not only the first.
For enabled `review` and `qa` stages, pass their `description` and `invocation` the same way.

## Routing is recorded, not narrated

Never ask the user which model, profile, or provider to use, and do not narrate routine routing. Do
not report that a cheaper worker was chosen or that a stronger one was needed. Always record and
disclose the route instead: record the profile, model, provider, invocation, and the reason for any
switch in the coordination ledger and the result record, and state every external provider and every
fallback in the final result. The user gets the outcome and the provenance, not a running
commentary.

Default to the cheapest profile that can reliably finish the assignment, and escalate without asking
when the evidence says it was not enough: a wrong or shallow result, a failed check, a
security-sensitive decision, or work outside the profile's description. Optimizing every task that
can be optimized is the standing preference, so the answer to "may I use a stronger model" is always
yes. Do not ask the question.

Use the configured profile for the job. Do not replace a configured role with a generic native agent
or an inline run because that is quicker to launch.

## Report contract: caveman voice

Every delegated assignment asks the delegate to report in caveman voice. The coordinator reads
every returned token again on the most expensive model, so a terse, complete report is what keeps
that context affordable across a long run.

Append this contract to the assignment, after the task and acceptance criteria:

    REPORT FORMAT (mandatory): Answer in caveman voice — answer first, cut ceremony, drop
    articles where meaning survives, keep every technical fact. Code, commands, paths, numbers,
    and exact error strings stay verbatim. No greeting, no recap, no closer, no "Status: done"
    padding.
    Completeness floor: terseness never removes a required fact. If the task asked for every
    item, a complete enumeration, or an exact value, give every one of them.
    Report only what the assignment asked for: findings, evidence, and any blocker.

Two properties matter, and they pull against each other:

- **Terse.** No greeting, no restating the task, no narration of what the delegate is about to do,
  no closing offer to help. Return findings, not process.
- **Complete.** Terseness never removes a required fact. A delegate asked to enumerate every
  item returns every item. A delegate asked for an exact value returns that value, not a summary
  of it. A terse report that drops required detail is a failed report: reject it and re-ask with
  the missing item named, rather than accepting the gap.

Where the delegate can read the caveman skill, it follows that skill's full rules, including its
exception list: security warnings, irreversible-action confirmations, ordered step sequences, and
questions to the user stay in normal prose. Ask for the report, not for a performance.

This contract is required for cost control, not for style. It depends on the caveman skill being
installed, but a delegate without it still receives the instruction above and still returns a
terse, complete report.

A configuration may contain an ordered `models` list and optional `review` and `qa` stages:

```yaml
models:
  - title: Focused worker
    model: Sonnet
    priority: 10
    description: |
      Use for bounded implementation and investigation.
      Synthesize evidence into a concise result.
    invocation: |
      Invoke the configured worker with the assignment on stdin.
      Preserve the worker's structured result.

review:
  enabled: true
  description: |
    Review completed changes for correctness and regressions.
    Include maintainability findings supported by evidence.
  invocation: |
    Invoke the configured reviewer with the completed diff.
    Request prioritized findings with file references.

qa:
  enabled: true
  description: |
    Exercise changed behavior.
    Verify every acceptance criterion independently.
  invocation: |
    Run the configured QA tool against the changed behavior.
    Preserve commands, results, and failure evidence.
```

This is the only configuration file used by Smart Delegate, Coordinator, and Verification. The file,
every section, and every parameter are optional. Supported parameters are:

- `models`: list of available routing profiles. When absent or empty, select from models and tools
  available in the environment.
- `models[].title`: human-readable profile label; it does not need to match a provider model ID.
  A profile may describe a capability tier (Fast, Deep) or a named role (Explorer, Implementer,
  Planner, Criteria, Reviewer, QA, Visual). A role fixes one job, one expected report, and the
  boundaries of what the delegate may do; a tier only expresses capability and relative cost.
- `models[].model`: optional model name or ID, or a list of them in preference order (for example
  `[Sonnet, Terra]`). Use the first one available in the environment, passing it as the model
  parameter of the host's delegation tool when that tool accepts one, or injecting it into
  `invocation`. When absent or none is available, use the host's default model for the profile; if
  that is also unsuitable, fall back to the next suitable profile.
- `models[].description`: guidance describing which tasks suit the profile. When absent, infer
  suitability from the other fields and current environment. For a role, this is where the single
  job, the must-not-do boundaries, and the expected report belong, so that the description can be
  passed to the delegate alongside the assignment.
- `models[].priority`: numeric preference among equally suitable profiles; lower numbers are
  preferred. Entries without it retain file order after entries with an explicit priority.
- `models[].invocation`: free-form instructions for invoking the profile through an agent, model,
  CLI, API, or other tool. Inject it into the assignment and follow it when the profile is selected.
- `review`: post-change review stage. Its presence enables automatic review unless disabled.
- `review.enabled`: boolean; `false` disables review and any other value or omission enables it.
- `review.description`: free-form review scope and selection guidance.
- `review.invocation`: free-form instructions for invoking a reviewer or review tool.
- `qa`: post-change quality-assurance stage. Its presence enables automatic QA unless disabled.
- `qa.enabled`: boolean; `false` disables QA and any other value or omission enables it.
- `qa.description`: free-form QA scope, acceptance criteria, and selection guidance.
- `qa.invocation`: free-form instructions for invoking a QA agent, test runner, or other tool.
- `execution`: optional autonomous issue limits read by Coordinator: `max_delegates`,
  `max_correction_cycles`, `deadline`, `delivery` (`merge-ready` or `merged`), `auto_merge`, and
  `max_model_cost_usd`. Absent keys use the skill defaults. Validate with `--check`.

Every `description` and `invocation` accepts a single-line YAML string or a multiline block scalar.
Use `|` to preserve line breaks exactly. Use `>` to fold wrapped lines into spaces. Preserve the
parsed text when injecting it into assignments; do not flatten, truncate, or split instructions.

Keep simple invocations inline. When invocation requires several commands, branching, retries,
substantial quoting, or reusable logic, put that behavior in a script instead of embedding it in
YAML. The `invocation` value should explain to the agent:

- the script path and required runtime;
- how to pass the assignment and any other inputs;
- expected stdout, artifacts, and exit-code meaning;
- prerequisites and safe failure behavior.

Prefer paths relative to the configuration file or project and state which base is used. The agent
must inspect the script's usage help or relevant source before its first execution, must not guess
missing arguments, and must preserve the user's authorization boundaries when running it.

Ignore empty model entries and unknown parameters that cannot inform routing. For an enabled review
or QA stage without `invocation`, select an appropriate configured profile and available delegation
mechanism. Pass enabled stages to Coordinator; Smart Delegate selects and invokes their workers.

Treat descriptions as selection guidance, not keyword rules. If no invocation is provided, use the
environment's normal delegation mechanism with the selected model. Never invent an unavailable
model or tool. If a configured invocation cannot be used, select the next suitable profile or use
the environment's normal delegation mechanism.

## Delegate the work, do not do the work

The agent running this skill is the reasoning tier. It decides what to do, writes the assignment,
judges what comes back, and talks to the user. Execution belongs to a delegate.

Delegate by default. This is executor work, however small:

- installing, downloading, or configuring a dependency, tool, or package
- running a build, test, lint, format, or any other command to produce a result
- finding where something is defined, listing usages, tracing a call path
- writing code, tests, scripts, or documentation from a decided shape or plan
- applying a change that has already been decided
- repeating one mechanical operation across many files

Keep these yourself:

- anything that needs the user: a question, a confirmation, a report
- deciding what to do, writing the assignment, and judging the delegate's result
- reading just enough to write that assignment

Delegation overhead is never a reason to keep executor work inline. Pick the cheapest profile that
can do it instead. A one-line task is still a delegation, and it goes to the cheapest tier.

When several independent assignments exist, launch them together when the environment supports it.
Give each delegate a bounded assignment and ask for conclusions or artifacts rather than raw
context.

## Route work

When profiles distinguish Reader and Writer, select the role before the capability tier.
Readers inspect, investigate, plan, and review without project edits or mutating commands.
Writers edit assigned paths and run relevant checks; checks that write artifacts need suitable
write permissions or an isolated worktree. Respect the invocation's actual permission controls:
role labels alone do not enforce a sandbox. Independent review uses a separate reader worker.
These roles use existing titles and descriptions, not additional configuration keys.

Compare the task against any configured profile information. Consider ambiguity, breadth, required
judgment, risk, and the cost of a weak answer. Choose the lowest-cost profile that is clearly
capable. If uncertain between candidates, choose the more capable one even when its priority is
lower.

Typical routing signals:

- Installs, downloads, command runs, lookups, exploration, and transformations need little
  judgment (Fast). This is the default tier for mechanical work, not the exception.
- Bounded implementation from a decided shape, diagnosis, review, and synthesis with clear
  instructions (Focused).
- Architecture, ambiguity, security, and tradeoffs need deeper judgment (Deep).
- Costly-to-reverse or highest-stakes decisions justify the strongest tier (Strongest).

Escalate one tier when a delegate returns a wrong or shallow result. Do not escalate because a
task looked small: smallness is not a reason to pick a stronger model.

Configuration expresses user preferences but does not override availability, safety constraints,
or explicit instructions in the current request.
