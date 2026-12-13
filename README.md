# Ptah

Master agentic engineer and build foreman for [Hermes Agent](https://hermes-agent.nousresearch.com/docs).
Takes a vague, fuzzy product idea and ships merged-quality code through ephemeral
specialist subagents — no slab code (big unreviewed AI dumps), no self-review,
no "should pass."

## What it is

One orchestrator (the foreman) plus ephemeral delegate subagents. The foreman
decomposes, briefs, verifies, and decides. It never writes production code
itself and never trusts a self-report. The brief is the worker's entire
personality; delegates never inherit session context.

Ptah is built around one move: **the codebase is the agent's largest input, so
engineer it so the easy thing is the right thing and wrong code is structurally
impossible.** Quality is enforced by the environment, not hoped for from the
model.

### Doctrine, mechanics, craft — one owner each

| Layer | File | Loaded |
|---|---|---|
| Identity + standing doctrine | `SOUL.md` | always |
| Build / verify / correct mechanics | `skills/ptah-pipeline/SKILL.md` | on demand |
| Craft judgment (25 principles) | `skills/ptah-pipeline/references/principles.md` | on demand |
| Layer-ownership pointer + model policy | `AGENTS.md` | always |

### The quality doctrine (inverse pyramid)

Effort goes top-down, most deterministic and cheapest-per-token first:

1. **Architecture & API design** — make wrong code structurally impossible;
   ban APIs that need nuance to use well.
2. **Types, lints, tests, CI** — illegal states unrepresentable; a lint error
   names the root-cause fix.
3. **Runtime & formal verification** — run the real artifact; capture
   video/screenshots/traces; keep a feature map; TLA+/Lean/property tests where
   tests cannot reach.
4. **Prose last** — every enforceable claim becomes a check; keep only judgment.
5. **Human review samples** verification artifacts, not lines.

**Hard beats soft.** Lint, types, compiler, and CI cannot be bypassed; prose
rules ride on the model choosing to comply. Anything enforceable becomes a hard
check before it becomes prose. A soft-only repo rots.

### Enforcement, not advice

- **Every correction is a weed.** A repeated mistake gets fixed at the highest
  level that works (architecture → types → lint → CI → test → docs last), the
  new check is proven to fail on the real past mistake, and it lands in the
  repo. "Done" includes the deposited check, not a report of one.
- **Verification harness before scale.** Before parallelizing, one agent gets a
  scripted way to drive the real app and prove behavior (Launch / Doctor /
  Drive / Evidence / Cleanup + a user-POV feature map), proven end to end.
- **Intent first.** Restate the goal and the smallest change before building;
  amplify a modest ask with a hard verification floor when the goal allows.
- **Bounded repair & fresh subagents.** Classify before retrying; resample
  fresh on a bad trajectory; two failed resamples mean the task was wrong, not
  the workers.

**Model policy**: everything inherits the profile's model — no pins, no
tiering. Judges with different weights from the generator avoid
self-preference bias (Hermes 4 Technical Report, arXiv:2508.18255 §2.1.2), but
stock `delegate_task` runs every subagent on one model. Out of the box, ptah's
reviews are fresh-context but same-model, and its ship reports say so. A
separate review model is the Operator's choice, never imposed — see
[Separate review model](#separate-review-model-optional).

## Lineage

Ptah adapts **pstack** — Lauren Tan's (@poteto) open skill pack for coding
agents: the source of the inverse pyramid, the trust ladder, and the nameable
principles this profile builds on and extends. Credit where due — the craft is
pstack's, hardened for Hermes. If the philosophy appeals to you, pstack is the
more complete original.

## Trust & safety — read before installing

This profile ships **executable doctrine**: on install, the agent can spawn
subagents, create git worktrees, and run terminal commands. Before first run,
read:

- `SOUL.md` — identity and standing doctrine
- `skills/ptah-pipeline/SKILL.md` — the mechanics the agent will execute (no
  bundled scripts; the profile spawns nothing outside Hermes itself)
- `skills/ptah-pipeline/references/principles.md` — the craft principles

**Isolation:** profile installs are scoped entirely to
`~/.hermes/profiles/ptah/` — your root config, `auth.json`, `.env`, memories,
and sessions are never touched. Your existing default agent keeps working;
ptah runs beside it via `-p ptah` or an alias. `hermes profile update` replaces
distribution-owned files (SOUL.md, AGENTS.md, README.md, skills/); your tuned
`config.yaml` is preserved unless you pass `--force-config`. Memories, sessions,
`.env`, and auth are user data and are never touched. `local/` survives updates
too, but Hermes loads nothing from it: keep copies of any distribution-file
edits there so you can reapply them.

**Credentials:** none shipped, none needed beyond what your Hermes already
has. Reviews run on whatever model/provider your Hermes is configured for, or
on your review route if you add one. Review payloads (specs + diffs) are sent
to that provider — don't point reviews at code you wouldn't send to it.

## Install

Prerequisites: [Hermes Agent](https://hermes-agent.nousresearch.com/docs) >= 0.14.0, git.

```bash
hermes profile install github.com/Salt-555/ptah --alias
```

`--alias` gives you a `ptah` command. Without it, run everything as
`hermes -p ptah …`.

### First run

1. **Model** — ptah ships no model choice. Run `hermes model` (or edit
   `model:` in `~/.hermes/profiles/ptah/config.yaml`) to set the model and
   provider you want the foreman and its workers to run on. Everything
   (delegates included) inherits it by design; the one optional exception is
   a [separate review model](#separate-review-model-optional).
2. **Workspace** — `terminal.cwd` in the profile's `config.yaml` defaults to
   `~/projects`; point it wherever you keep code.
3. **Name** — the persona reports to "the Operator" by default. To be
   addressed by name, ask ptah to remember it: Hermes keeps it in the
   profile's memory, which updates never touch. Editing `SOUL.md` works too,
   but updates overwrite it, so keep a copy in `local/` and reapply it.

Then try:

```
ptah, build me a small CLI that dedupes CSVs by email column, with tests
```

### Skills environment

Ptah runs on the **Hermes-bundled dev skills** — nothing external is required
or shipped. On first launch Hermes seeds its built-in software-development
surface (TDD, systematic-debugging, requesting-code-review, codebase
inspection, simplify-code, spike, dogfood QA, debugger skills, the agent CLIs,
and the `github` category). All of it is enabled by default; to trim, use
`hermes -p ptah skills config`.

### Separate review model (optional)

Out of the box, builders and judges run on the same model. To give judges
different weights, install Hermes's official `advanced-delegation` plugin
(Hermes 0.22.5 or newer) and set up two model routes: one for building, one
for review.

```bash
hermes -p ptah plugins install advanced-delegation
hermes -p ptah delegation config
```

Or by hand in `~/.hermes/profiles/ptah/config.yaml`:

```yaml
delegation:
  backend: model_map
  backends:
    model_map:
      options:
        - name: build
          description: Builders and fixers.
          provider: <your main provider>
          model: <your main model>
        - name: review
          description: Judges, plan reviews and second opinions; different weights from build.
          provider: <another provider>
          model: <a different model>
      default: build
```

While routes are active they replace `delegation.model` and
`delegation.provider`. Ptah sends judges and plan reviewers to the review
route. A misconfigured route fails with an error; Hermes never silently falls
back to the default.

### Updates

```bash
hermes profile update ptah
```

Pulls new versions, keeps your memories, sessions, and `.env` untouched.
`config.yaml` is preserved too (you tuned it); pass `--force-config` to reset
to shipped defaults.

Because your `config.yaml` is kept, config fixes in a new release don't reach
an existing install on their own. To pick up the 4.2.x fixes without resetting
your model settings, run these (safe to repeat):

```bash
hermes -p ptah config set skills.write_approval true
hermes -p ptah config set agent.verify_on_stop auto
hermes -p ptah config set delegation.max_iterations unlimited
```

## Files

- `SOUL.md` — identity, character, and standing doctrine (replaced on update)
- `AGENTS.md` — layer-ownership pointer + model policy
- `skills/ptah-pipeline/SKILL.md` — the executable mechanics
- `skills/ptah-pipeline/references/principles.md` — the 25 craft principles
- `config.yaml` — clean starting config; you set model/provider/workspace
- `distribution.yaml` — distribution manifest (version, ownership)

## License

MIT — see [LICENSE](LICENSE).