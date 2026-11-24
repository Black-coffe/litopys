# litopys

Long-term project memory for Claude Code, shipped as a plugin (this repository is its own marketplace).
`memory/` and `docs/defects/` are an archive from the old VULYK: the maps in `memory/map/` are no longer
updated, verify them against the code.

## Profile

A reviewer demands nothing beyond *Configurations that exist today*.

| Field | Value |
|---|---|
| Stack | Claude Code plugin: bash (Git Bash on Windows, sh on Linux/macOS) + markdown skills/agents + `hooks/hooks.json`; no compiler |
| Package manager / runner | none; loaded with `claude --plugin-dir <path-to-litopys>` |
| Where source lives | `bin/` (CLI), `hooks/` (event scripts + hooks.json), `skills/<name>/SKILL.md`, `agents/*.md`, `.claude-plugin/plugin.json` |
| Test framework | `tests/*.test.sh` (plain bash, exit 0 = green), same style as VULYK |
| Commit convention | conventional commits (`feat:`, `fix:`, `chore:`, `docs:`) |
| **Configurations that exist today** | single machine, one project dir at a time, no database; Windows Git Bash is the primary target, Linux/macOS sh must not break; no model calls inside hooks (deferred to skills/agents) |
| Client path | `claude --plugin-dir . ` then `/litopys:recall <question>`; CLI: `bin/litopys append ...`, `bin/litopys bench` |
| Browser MCP | none |
| Release / deploy | default branch `main`; version in `.claude-plugin/plugin.json`; publish = tag + push to GitHub (Black-coffe/litopys, the repo is its own marketplace); the owner presses |

`scripts/redact.sh` is part of the plugin, not a framework leftover: `bin/litopys` falls back to it
(`${CLAUDE_PLUGIN_ROOT}/scripts/redact.sh`) when the host project has none, and `tests/append.test.sh` and
`tests/distill.test.sh` copy it.

## Commands

Quiet variants only: output is resent each turn.

| Purpose | Command |
|---|---|
| Single test file | `bash tests/<name>.test.sh` |
| Append test | `bash tests/append.test.sh` |
| Bench test | `bash tests/bench.test.sh` |
| Hooks test | `bash tests/hooks.test.sh` |
| Distill test | `bash tests/distill.test.sh` |
| Full suite / build | `for t in tests/*.test.sh; do bash "$t" \|\| exit 1; done` |
| Lint | `git ls-files '*.sh' bin/* \| xargs -n1 bash -n && git ls-files '*.json' \| xargs -n1 jq -e . > /dev/null` |
| Build / typecheck | `claude plugin validate .` |

`claude plugin validate .` is deliberately non-strict: `--strict` exits 1 here for good (root CLAUDE.md warning, story 01 of litopys-phase-0-1). Verify each command actually runs before writing it
down, and write "none" where this project genuinely lacks one - a verification that
always exits 0 is worse than an admitted gap.

## Secrets

Name a secret by its env var (`STRIPE_KEY`), never by value. A secret that reaches git is rotated, not deleted.

## Where things live

Specs: `docs/specs/<slug>/` · decisions: `docs/adr/` · domain notes: `docs/wiki/` · grills: `docs/grill/`
· path rules: `.claude/rules/` · module maps (archive, verify against code): `memory/map/`.

## Compact instructions

Keep: the deliverable and goal, the spec slug and each story's state, decisions with reasons and rejected
options, walls hit, open questions to the owner. Drop file contents, diffs, command output: they are on disk.

<!-- vulyk:begin -->
## VULYK
- Work goes through `/vulyk:go`: brief with the owner's words, plan, one approval, build, review by
  another model family, local merge. Small obvious fixes skip it.
- Specs: `docs/specs` (each spec in `<folder>/<slug>/`; `brief.md` keeps the owner's words verbatim and is
  the contract). A project that keeps specs elsewhere writes its folder here.
- Publishing (push, tag, release, deploy) only on the owner's explicit word, each step named.
- Never discard uncommitted work: no `git reset --hard`, `git checkout -- .`, `git clean -f` or
  `git stash drop` on changes that are not committed elsewhere. Ask.
- When the owner corrects your work and says why, record the lesson as a rule: a line in
  `.claude/rules/lessons.md` (at most 60 lines; merge or drop old lines to stay under), or a
  `.claude/rules/<topic>.md` with `paths:` when it applies to certain files. No new hooks or scripts for it:
  a check the project wants goes into its own tests.
<!-- vulyk:end -->
