# DaedalAI Lifecycle Plugin

**v2.5.9** — Claude Code plugin that makes DaedalAI the automatic brain
behind every action on a DaedalAI-managed project — code and non-code
alike.

## What it does

- Detects work intent (bug, feature, fix, plan, spec, test, review,
  research, audit) and routes through the right workflow
- Creates and links work items, documents, screens, functions, sprints
- Runs quality gates per project type (tests/coverage/arch/static
  analysis for code; peer review + citations + scope for non-code)
- Captures lessons and decisions, links them to entities
- **Enforces lessons at quality-gate checkpoints** via regex-based rules
  (`da_create_lesson`, `da_check_lessons`)
- Surfaces relevant knowledge — enforced rules + markdown lessons +
  tag-matched HOWTOs — when you work near an area

## What's in v2.0

See §0 Component Map in the orchestrate skill for the authoritative
layer taxonomy, and DECISION "Plugin component separation of concerns"
on DaedalAI for the rationale.

### Skills

| Skill | Purpose |
|-------|---------|
| `orchestrate` | Universal lifecycle manual — code + non-code projects |
| `daedalai-start-work-item` | Pick up a WI, create branch/worktree, IN_PROGRESS |
| `daedalai-create-spec` | Draft and attach a 4-section SPEC |
| `daedalai-finalize-work-item` | Register commits, lesson-check, QG, TESTING |
| `daedalai-capture-lesson` | Classify as Rule or Advisory, author, dedup |
| `daedalai-capture-snippet` | Capture CODE_SNIPPET with language + framework/pattern tags |
| `daedalai-bug-from-error` | Stack trace → BUG WI with dedup |
| `daedalai-sprint-status` | Read-only markdown summary of a sprint |
| `daedalai-sync-claude-md` | Reconcile local CLAUDE.md ↔ DaedalAI canonical doc; diff + confirm before overwriting |

### Slash commands

| Command | Invokes |
|---------|---------|
| `/daedalai-start <key>` | `daedalai-start-work-item` |
| `/daedalai-spec <key> [summary]` | `daedalai-create-spec` |
| `/daedalai-finalize <key>` | `daedalai-finalize-work-item` |
| `/daedalai-lesson <description>` | `daedalai-capture-lesson` |
| `/daedalai-snippet [hints]` | `daedalai-capture-snippet` |
| `/daedalai-bug <error>` | `daedalai-bug-from-error` |
| `/daedalai-sprint-status [label]` | `daedalai-sprint-status` |
| `/daedalai-sync-claude-md [projectCode]` | `daedalai-sync-claude-md` |

### Agents

| Agent | Model | Role |
|-------|-------|------|
| `daedalai-spec-writer` | sonnet | Write a SPEC when hasSpec=false |
| `daedalai-bug-triage` | sonnet | Error → BUG with duplicate detection |
| `daedalai-test-gatekeeper` | sonnet | PASS/BLOCK verdict on linked test runs |
| `daedalai-lesson-scribe` | sonnet | Correction → Rule or Advisory lesson |
| `daedalai-anatomy-enricher` | haiku | One-line file descriptions (batch, cost-capped) |

## Prerequisites

- DaedalAI MCP server reachable (the plugin bundles a
  `daedalai-prod` config pointing at `https://mcp.daedalai.dev/mcp`
  — see "MCP configuration" below)
- `LESSON`, `HOWTO`, and `DECISION` document types registered in
  DaedalAI's ref_catalog (all three are `system=true` in v1.14+)
- For code projects: project-specific build tooling (Gradle + ArchUnit
  + SpotBugs + Error Prone for JVM; `dart analyze` for Flutter; etc.
  — see the repo's `CLAUDE.md` for the authoritative list)
- `gh` CLI optional for projects that enable `prIntegrationEnabled`

## MCP configuration

The plugin ships an `.mcp.json` at its root that auto-registers a
`daedalai-prod` HTTP server pointing at `https://mcp.daedalai.dev/mcp`.

```json
{
  "mcpServers": {
    "daedalai-prod": {
      "type": "http",
      "url": "https://mcp.daedalai.dev/mcp"
    }
  }
}
```

On first use, Claude Code handles the OAuth flow against
`mcp.daedalai.dev` with its built-in defaults, opens the consent
flow in the browser, and stores the token in user-local plugin
state. No clientId or callbackPort ships with the plugin.

**If you already have a `daedalai-remote` or `daedalai-prod` in your
own `.mcp.json`**: Claude Code will load both, and the tool lists
will appear twice under different server prefixes. Disable whichever
is redundant via `/mcp`. Note: the orchestrate skill works against any
connected `daedalai-*` server, but the bundled specialist **agents**
allowlist the plugin's own server specifically
(`mcp__plugin_daedalai-lifecycle_daedalai-prod__*`), so keep the
plugin-bundled entry enabled when dispatching them.

## Installation

### Via the GitHub marketplace (Claude Desktop and Claude Code)

The repo is its own marketplace (`.claude-plugin/marketplace.json`,
DAEDA-805). Claude Desktop only accepts GitHub/GitLab/Bitbucket
marketplaces, so this is the Desktop install path.

- **Claude Desktop**: Plugins → **Add** → **Add marketplace** → enter
  `clavaud/daedalai-lifecycle` → **Sync**, then install
  `daedalai-lifecycle`.
- **Claude Code**:
  ```
  /plugin marketplace add clavaud/daedalai-lifecycle
  /plugin install daedalai-lifecycle@daedalai-marketplace
  ```

The marketplace entry carries no version: `plugin.json` is the single
version source, so a release bumps only that file.

### Via local marketplace

The plugin is distributed as a local marketplace. A copy lives in
`~/.claude/plugins/daedalai-lifecycle/` with a `marketplace.json`.

1. In Claude Code, run `/plugin`
2. **Marketplaces** → **+ Add Marketplace**
3. Enter: `~/.claude/plugins/daedalai-lifecycle`
4. **Discover** → find `daedalai-lifecycle` → **Install**

### First-time setup

Copy the plugin source to the marketplace location:

```bash
cp -r tools/claude-plugins/daedalai-lifecycle ~/.claude/plugins/daedalai-lifecycle
```

Then add the marketplace and install via `/plugin` as described.

### Keeping in sync with repo

After updating the plugin source, sync the installed copy:

```bash
cp -r tools/claude-plugins/daedalai-lifecycle/* ~/.claude/plugins/daedalai-lifecycle/
cp -r tools/claude-plugins/daedalai-lifecycle/.claude-plugin ~/.claude/plugins/daedalai-lifecycle/
```

Or symlink the cache for auto-sync:

```bash
rm -rf ~/.claude/plugins/cache/daedalai-lifecycle/daedalai-lifecycle/2.5.9
ln -sfn "$(pwd)/tools/claude-plugins/daedalai-lifecycle" \
  ~/.claude/plugins/cache/daedalai-lifecycle/daedalai-lifecycle/2.5.9
```

### Verify installation

In `/plugin` → **Installed**, you should see:
- `daedalai-lifecycle @ daedalai-lifecycle` — Status: Enabled
- Skills: `orchestrate`, `daedalai-start-work-item`,
  `daedalai-create-spec`, `daedalai-finalize-work-item`,
  `daedalai-capture-lesson`, `daedalai-bug-from-error`,
  `daedalai-sprint-status`
- Agents: `daedalai-spec-writer`, `daedalai-bug-triage`,
  `daedalai-test-gatekeeper`, `daedalai-lesson-scribe`,
  `daedalai-anatomy-enricher`
- Commands: `/daedalai-start`, `/daedalai-spec`, `/daedalai-finalize`,
  `/daedalai-lesson`, `/daedalai-bug`, `/daedalai-sprint-status`
- Hooks: `SessionStart`, `UserPromptSubmit`, `PreToolUse` (Bash)

## MCP-tool advisory hook (DAEDA-563)

A `PreToolUse` hook on `Bash` (`hooks/check-prefer-mcp.sh`) inspects
each shell command before it runs and prints a non-blocking advisory
to stderr when a better MCP tool exists for the operation:

| Bash pattern | Recommended MCP |
|--------------|-----------------|
| `grep -r…` / `rg` over code | codebase-memory-mcp `search_graph` |
| `find . -name '*.<code-ext>'` | codebase-memory-mcp `search_graph(name_pattern=…)` |
| `git grep <symbol>` | Serena `find_referencing_symbols` |
| `sed -i …` across multiple code files | Morphllm or IntelliJ `replace_text_in_file` |
| `mv path/Foo.<ext> path/Bar.<ext>` | IntelliJ `rename_refactoring` |

The hook **never blocks** — exit code is always 0, the original Bash
command runs as requested. False-positive guards skip build chains
(`./gradlew`, `npm`, `mvn`, …), build/output paths (`build/`,
`node_modules/`, `target/`, `dist/`, …), `--help`/`--version`, and
non-code data files (`.log`, `.txt`, `.md`, …). When the recommended
MCP is not installed (probed via `~/.claude.json` and project-local
`.mcp.json`), the advisory includes an install hint instead of a
usage example.

### Settings (per-project opt-out)

The hook reads YAML frontmatter from
`.claude/daedalai-lifecycle.local.md` in the project root:

```markdown
---
mcp_nudge.enabled: true
mcp_nudge.severity: advisory
---
```

| Key | Values | Default | Effect |
|-----|--------|---------|--------|
| `mcp_nudge.enabled` | `true` / `false` | `true` | Master switch |
| `mcp_nudge.severity` | `silent` / `advisory` / `verbose` | `advisory` | `silent` = same as disabled; `verbose` adds the silence-instruction footer to each nudge |

Future settings keys (not yet implemented): `mcp_nudge.skip_patterns`
for per-project regex exclusions.

### Tests

`hooks/test/test-check-prefer-mcp.sh` runs 16 cases (6 positive, 10
negative) against the hook script. Run from anywhere:

```bash
./hooks/test/test-check-prefer-mcp.sh
```

## How it works

1. **Session start** → hook injects "route all DaedalAI-managed work
   through this skill"
2. **You type a message** → `UserPromptSubmit` hook scans for intent
   keywords
3. **Intent detected** → hook re-injects orchestrate reminder
4. **Skill triggers** → routes to the right sub-skill, agent, or
   inline workflow
5. **Confirm-then-go** → shows summary, one approval, then autonomous
   execution
6. **Quality gate** → tests, coverage, architecture, static analysis,
   `/simplify`, **lesson rule matching** (server-side, automatic on
   `QUALITY_GATE` checkpoints); non-code projects run the peer review
   + source citations + scope alignment gate from §7b instead
7. **Knowledge capture** → lessons, HOWTOs, DECISIONs captured and
   linked automatically; regex-expressible lessons use
   `da_create_lesson` for enforcement, advice-only use
   `da_create_document(type=LESSON)`, procedural recipes use
   `da_create_document(type=HOWTO)` with tags

## Plugin structure

```
daedalai-lifecycle/
├── .claude-plugin/
│   ├── plugin.json          # Plugin metadata (version 2.5.9)
│   └── marketplace.json     # GitHub marketplace entry (DAEDA-805)
├── .mcp.json                # Bundled MCP server: daedalai-prod
├── hooks/
│   ├── hooks.json           # Hook event registrations
│   ├── run-hook             # Platform-agnostic hook runner
│   ├── session-start        # SessionStart: behavioral prime
│   ├── prompt-submit        # UserPromptSubmit: intent reinforcement
│   ├── check-prefer-mcp.sh  # PreToolUse: advisory MCP-tool nudge (DAEDA-563)
│   └── test/
│       └── test-check-prefer-mcp.sh  # Hook test runner
├── skills/
│   ├── orchestrate/
│   │   └── SKILL.md         # Universal lifecycle manual (§0–§11)
│   ├── daedalai-start-work-item/SKILL.md
│   ├── daedalai-create-spec/SKILL.md
│   ├── daedalai-finalize-work-item/SKILL.md
│   ├── daedalai-capture-lesson/SKILL.md
│   ├── daedalai-bug-from-error/SKILL.md
│   └── daedalai-sprint-status/SKILL.md
├── commands/
│   ├── daedalai-start.md
│   ├── daedalai-spec.md
│   ├── daedalai-finalize.md
│   ├── daedalai-lesson.md
│   ├── daedalai-bug.md
│   └── daedalai-sprint-status.md
├── agents/
│   ├── daedalai-spec-writer.md
│   ├── daedalai-bug-triage.md
│   ├── daedalai-test-gatekeeper.md
│   ├── daedalai-lesson-scribe.md
│   └── daedalai-anatomy-enricher.md
└── README.md
```

## Migration from 1.14 → 2.0

- **No breaking changes.** The `orchestrate` skill name is unchanged;
  hook contracts (`SessionStart`, `UserPromptSubmit`) are unchanged;
  no removed MCP tool dependencies.
- SKILL.md restructured: §1–§8 anchor numbers preserved. Additions
  are §0 (Component Map), §7a (Time Logging), §7b (Non-Code
  Workflows). Trailing sections renumbered after some content moved
  out (Evidence Capture → `daedalai-bug-triage` agent body;
  Refocusing umbrella → global HOWTO). Final numbering: §0–§11.
- Agents and skills are **auto-discovered** from the `agents/` and
  `skills/` directories. No manifest additions beyond the keywords
  update in `plugin.json`.
- DaedalAI-backend-specific content extracted from SKILL.md — now
  lives in HOWTO "DaedalAI-backend pre-flight checks" (tag-matched,
  surfaced automatically) and in `daedalai-backend/CLAUDE.md`.
- New universal section: §7a Time Logging (covers `da_start_timer`,
  `da_log_time`, `da_log_progress(durationMinutes)`,
  `da_generate_timesheet`). Applies to both code and non-code projects.
- New universal section: §7b Non-Code Workflows for research /
  documentation / audit projects. Document-first lifecycle, peer-review
  QG, no composite-build or worktree assumptions.

## Changelog

### 2.5.9 (2026-12-09) — DAEDA-806/807/808 sync with server 1.8.31 to 1.8.35

- **`da_list_lesson_rules` call shape** (DAEDA-806): every filter is
  optional since server 1.8.31; the forced `severity=""` /
  `searchTerm=""` arguments and "until DAEDA-799" notes are gone. Calls
  are `da_list_lesson_rules(projectCode, enabled=true)`; the result is
  the project's rules plus global ones (`projectCode: null`, server
  1.8.33), the same set `da_check_lessons` enforces.
- **Global lessons** (DAEDA-806): a cross-project rule omits
  `projectCode`; the string `global` is a not-found error since 1.8.32.
  Rule scope (`FILE_PATH|DIFF|COMMIT_MSG|ANY`) is picked separately.
  lesson-scribe uses the real `da_create_lesson` names
  (`documentTitle`, `markdownBody`).
- **Finalize lesson check** (DAEDA-807): step 4 called
  `da_check_lessons(projectCode, changedFiles=...)`, a parameter that
  does not exist. Now two calls, `scope="FILE_PATH"` with the changed
  paths and `scope="DIFF"` with the branch diff.
- **`antiPattern` semantics** (DAEDA-808): capture-lesson and
  lesson-scribe described `antiPattern` as an example of the bad code.
  It is a suppression regex (the rule does not fire when it matches),
  optional since 1.8.35. The smoke test now checks that the bad code
  fires and, with a suppressor, that the suppressed form does not.

### 2.5.8 (2026-12-07) — DAEDA-800 sync with server 1.8.25 to 1.8.30

- **`da_update_status` without `force`** (orchestrate §3): an unforced call
  that raises warnings returns `updated: false` and saves nothing (server
  1.8.25, DAEDA-785). The old text read any warning with `updated: true`
  as success, which only holds with `force: true`.
- **New "Tool error contract" note** (orchestrate §3): failures are MCP
  `isError` results since server 1.8.27; "not found" also covers projects
  you cannot access; `Internal error in tool 'x' (ref <id>)` is a server
  defect to file as a BUG with the ref; `da_log_progress` with a blocked
  `newStatus` errors and logs nothing.
- **`da_list_lesson_rules` call shape**: every call site (orchestrate,
  start-work-item, capture-lesson, lesson-scribe agent) now passes
  `severity=""` and `searchTerm=""`, because the server marks all four
  params required and schema-validating clients rejected the documented
  calls (server fix tracked as DAEDA-799). Dropped the "payload is a few
  KB" claim: 16 rules is about 67k chars.

### 2.5.7 (2026-07-13) — DAEDA-728 agent server-alias fix

- **Fixed the dispatched specialist agents' MCP tool allowlists.** The 5
  agents (bug-triage, spec-writer, lesson-scribe, test-gatekeeper,
  anatomy-enricher) referenced a stale `mcp__daedalai-remote__da_*`
  server namespace that never resolved to the plugin's bundled
  `daedalai-prod` server — so a dispatched agent had no `da_*` tools at
  all (worse under an MCP server serving them a restricted surface).
  Repointed all 37 references to
  `mcp__plugin_daedalai-lifecycle_daedalai-prod__da_*`. Combined with the
  server-side per-client tool profiles (DAEDA-721 — the
  `daedalai-lifecycle-plugin` OAuth client gets the full `da_*` surface),
  dispatched agents resolve their tools again.

### 2.5.6 (2026-07-13) — DAEDA-723 plugin hook tax + slim-mode routing

- **Shrunk the per-request hook token tax.** The `UserPromptSubmit`
  reminder dropped from ~62 to ~28 tokens (paid on every dev-intent
  message); the `SessionStart` block dropped from ~232 to ~91 tokens
  (paid once per session) by removing the LESSON DISCIPLINE paragraph —
  a verbatim duplicate of orchestrate §7, which still enforces it. The
  matcher regex is unchanged, so orchestration still fires on the same
  dev-intent phrasings.
- **Slim-mode tool routing** (orchestrate §11): one authoritative rule —
  when a direct `da_*` MCP call fails with `Unknown tool:
  invalid_tool_name` (server running `MCP_SLIM_MODE=true`), retry the
  same call as `inj_tool_invoke(toolName, args)`. Covers every `da_*`
  call site across all main-context skills without rewriting them, so
  the plugin works against a slim prod surface. (Dispatched agents are
  tracked separately in DAEDA-728.)

### 2.5.5 (2026-07-11) — DAEDA-274 CLAUDE.md sync

- **`/daedalai-sync-claude-md` skill + slash command** and a
  per-session CLAUDE.md drift check in orchestrate §1 that nudges when
  the repo `CLAUDE.md` and the canonical `CLAUDE_MD` DaedalAI document
  diverge.

### 2.5.4 (2026-05-09) — DAEDA-563 + DAEDA-564 MCP-tool discipline

- **PreToolUse advisory hook** (`hooks/check-prefer-mcp.sh`) on `Bash`:
  detects 5 anti-patterns (recursive `grep`/`rg` on code, `find` by
  code-extension, `git grep` on symbols, `sed -i` across multiple code
  files, `mv` of source files) and prints a non-blocking advisory
  pointing at the better MCP tool (codebase-memory `search_graph`,
  Serena `find_referencing_symbols`, Morphllm or IntelliJ
  `replace_text_in_file`, IntelliJ `rename_refactoring`). Hook always
  exits 0; the original Bash command runs as requested. When the
  recommended MCP isn't installed (probed via `~/.claude.json` +
  project-local `.mcp.json`), the advisory includes an install hint.
  Configurable via `.claude/daedalai-lifecycle.local.md` frontmatter
  (`mcp_nudge.enabled`, `mcp_nudge.severity`). 16 tests under
  `hooks/test/`.
- **Confirm-Then-Go: `🔧 Planned MCP tools:` section** added to the
  orchestrate skill §6 template. Forces declaration at plan time of
  which MCP tools the upcoming work will use, so the user can catch a
  wrong-tool plan before approval. Companion to the PreToolUse hook
  (action-time vs plan-time enforcement). TRIVIAL still includes the
  line, even if the only entry is `single-file Edit — no MCP needed`.

### 2.0.0 (2026-04-14) — DAEDA-182 universality refactor + agents + skills library

- **Skill universality**: orchestrate reframed as a universal manual.
  §Git workflow, pre-flight discipline, and §8 QG tool chain gated
  on project-type detection. DaedalAI-backend-specific checks
  extracted to HOWTO + repo CLAUDE.md.
- **Layer taxonomy**: §0 Component Map introduces the routing rule
  for skill / lesson / agent / rule file / HOWTO / pre-edit hook /
  CLAUDE.md / DaedalAI documents / hooks.
- **Time logging §7a**: universal coverage of the DaedalAI time-log
  surface.
- **Non-code workflows §7b**: research / documentation / audit project
  support.
- **5 specialist agents**: spec-writer, bug-triage, test-gatekeeper,
  lesson-scribe, anatomy-enricher. Role-bounded, tool-scoped,
  explicit Boundaries.
- **6 skills + 6 slash commands**: start / spec / finalize / lesson /
  bug / sprint-status — full workflow surface.
- **Enforced lesson rules seeded**: 5 rules (i18n bare keys, E-string
  adjacency, ON CONFLICT 3-col, saveAndFlush, @McpTool @Transactional)
  now fire at QG checkpoints.
- **HOWTO + DECISION support**: 3 HOWTOs + 1 DECISION authored and
  attached (admin list screen, MCP write tool, i18n seeding, plugin
  component separation).
- **Pre-merge checklist** in `daedalai-backend/CLAUDE.md` mirrors the
  enforced rules for humans.
- **Bundled MCP config**: plugin now ships `.mcp.json` auto-registering
  a `daedalai-prod` HTTP server pointing at
  `https://mcp.daedalai.dev/mcp`. OAuth handled client-side by
  Claude Code — no clientId or callback port shipped.

### 1.14.0 (2026-04-12) — DAEDA-115 lesson enforcement

- `da_list_lesson_rules(projectCode)` added before markdown lesson
  fetch in orchestrate §7
- `da_create_lesson` branch in §10 knowledge capture
- Server-side lesson rule matching on `QUALITY_GATE` checkpoints
- New MCP tools: `da_check_lessons`, `da_create_lesson`,
  `da_list_lesson_rules`, `da_toggle_lesson_rule`
- Admin UI at `/daedalai/lesson-rules`

### 1.13.0 (2026-04-11) — DAEDA-127 orchestrate improvements

- 5 surgical additions to orchestrate skill
- `da_context_for_task` size limit fallback (260KB+ observed)
- Retroactive mode detection
- MCP tool guidance in agent prompts
- Confirm-then-go enforcement (WI stays TODO until approved)
- Mandatory field checks before DONE
