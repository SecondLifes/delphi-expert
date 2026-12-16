# Changelog

All notable changes to the Delphi AI Spec-Kit are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) ·
Versioning: [SemVer](https://semver.org/) via annotated git tags.

## Mandatory: record every file that was added, removed or renamed

**Any commit that adds, deletes or renames a file under `.agents/rules/`,
`.agents/commands/`, `.agents/skills/`, `tools/`, or any root-level document
must name that file here, in the same commit.** Not "updated the rules" —
the actual path, and one clause saying what it is for.

Three things in this kit read the file inventory and go wrong silently when
it drifts: `docs/proje-haritasi.md` states what exists and how many, and the
count gate in `tools/verify-kit.ps1` compares those claims against disk;
`tools/generate-ai-configs.ps1` produces one copy or link per source file, so
a file nobody recorded is a file nobody notices going stale; and anyone
auditing this kit later reconstructs what happened from this file plus
`git log`.

A change that only edits the *contents* of an existing file needs no
inventory line — describe the behavior that changed instead. The rule is
about files appearing, disappearing or moving, because those are the changes
that break something else in the kit.

## [Unreleased]

- **Removed `tools/register.bat`.** Kits are no longer registered: a folder under the hub's `kits_root` with
  `AGENTS.md` and `settings.json` is a kit. `local-machine-registry.md` updated to match.

- Added Antigravity CLI support: every `.agents/rules/*.md` now declares a `trigger` (replacing `alwaysApply`; `globs` is a comma-separated string).

<!-- 2026-11-21, AGENTS.md under Codex's 32 KiB limit -->

### Changed

- **`AGENTS.md` cut from 33 615 to 26 055 bytes.** Codex reads `AGENTS.md` (plus the user's global
  `~/.codex/AGENTS.md`) only up to `project_doc_max_bytes`, 32 KiB by default, so the end of the file was never
  loaded. No rule was dropped: the Firebird, PostgreSQL and MySQL sections became one table of non-negotiables
  pointing at `.agents/rules/{firebird,postgresql,mysql}-patterns.md` (the two points those rules lacked, PostgreSQL
  full-text search and Horse's kebab-case plural routes, stay in the table); the REST framework sections became one
  table pointing at the `dext`/`horse`/`dmvc` rules; the VCL, DevExpress and IntraWeb component prefix tables moved
  to `.agents/rules/delphi-conventions.md` ("Component Name Prefixes"). The DevExpress heading no longer says
  "DEXT", which the `devexpress-components` skill reserves for the Dext Framework.

<!-- 2026-11-20, Claude Code and Codex only -->

### Removed

Owner decision (2026-11-20): only Claude Code and Codex are supported; every other AI tool's files are gone.

- `.cursor/rules/*.mdc` (19 files: `acbr-patterns`, `analysis-output`, `delphi-conventions`, `design-patterns`,
  `dext-patterns`, `dmvc-patterns`, `firebird-patterns`, `horse-patterns`, `intraweb-patterns`, `kit-settings`,
  `local-machine-registry`, `memory-exceptions`, `mysql-patterns`, `postgresql-patterns`, `refactoring`,
  `solid-patterns`, `sync-workflow`, `tdd-patterns`, `threading-patterns`) — generated Cursor rule copies.
- `.cursorignore` — Cursor indexing exclusions; protected nothing for Codex or Claude Code.
- `GEMINI.md`, `.gemini/rules/project-rules.md` — Gemini/Antigravity entry point and summary.
- `.github/copilot-instructions.md` — Copilot pre-prompt.
- `.kiro/steering/frameworks.md`, `product.md`, `structure.md`, `tech.md` — Kiro steering docs.

### Changed

- `tools/generate-ai-configs.ps1` no longer writes `.cursor/rules`; its only targets are `.claude/rules`,
  `.claude/commands` and the `.claude/skills` links. `tools/verify-kit.ps1` lost its Cursor rule-extension check.
- `sync-workflow.md`, `analysis-output.md`, `AGENTS.md` (header and "AI Context Policy" table), `.claude/CLAUDE.md`,
  both READMEs, both `CONTRIBUTING` files, `docs/ai-ignore-strategy.md`, `docs/proje-haritasi.md`, the
  `rad-prompt-studio` analysis prompt and the `rad-repo-scaffold` skill (`SKILL.md` description,
  `references/structure-catalog.md`) now describe exactly two tools. Where Codex reads was checked against the
  official docs (learn.chatgpt.com, openai/codex rust-v0.165.0): `AGENTS.md` from the Git root down to the working
  directory, skills from `.agents/skills/`; there is no repo-level ignore file (`deny_read` lives only in user/admin
  config). `structure-catalog.md` also no longer claims Claude Code reads `.agents/skills/` natively.
- `devexpress-components` skill pointed at the deleted `.kiro/steering/frameworks.md` for the Dext disambiguation;
  it now points at `AGENTS.md`'s "REST Frameworks (Horse, DMVC, Dext)" section. `intraweb-framework` no longer
  mentions Copilot.

### Added

- `.agents/skills/rad-code-fix/` — bundled copy of the workspace's own
  `rad-code-fix` skill: `SKILL.md`, `agents/openai.yaml`,
  `references/finding-taxonomy.md`, `references/probe-patterns.md`,
  `references/toolchain-map.md`. Language- and toolchain-agnostic whole-file
  code auditing — it measures a baseline before changing anything, reports
  findings with evidence, applies approved repairs leaf-first from a dependency
  DAG, implements requested enhancements against acceptance criteria, and
  applies a findings report written elsewhere by re-verifying every entry
  against the code as it stands now rather than trusting it. Now part of the workspace's default skill
  bundle.

### Fixed

- `tools/verify-kit.ps1`: the placeholder check no longer reads `CHANGELOG.md` and `docs/*-analysis.md`.
- Unfilled repo links in `CONTRIBUTING` and `SECURITY`, and a map reference to the removed `Prompts/system/`.
- **Claude Code could not discover any of this kit's skills.** It looks only
  under `.claude/skills/`; `.agents/skills/` is not one of its discovery
  locations, so every skill here was unreachable by trigger matching and only
  worked if the user typed the generated `/<skill-name>` wrapper by hand.
  `tools/generate-ai-configs.ps1` now creates one junction (Windows, no
  elevation needed) / symlink per skill under `.claude/skills/`, pointing back
  at `.agents/skills/`. The links are gitignored and regenerated after a clone,
  so the "symlink degrades on clone" hazard that keeps rules as copies does not
  apply. Verified against `code.claude.com/docs/en/skills`.
- **Cursor ignored every rule in this kit.** `.cursor/rules/` held `.md` files;
  Cursor recognizes only `.mdc` there and silently skips anything else. The
  frontmatter was already correct — only the extension was wrong. The generator
  now writes `.mdc` and sweeps the old `.md` copies instead of leaving both.
  Verified against `cursor.com/docs/rules`.
- **Gemini CLI read nothing.** The AI-tool table pointed it at
  `.gemini/rules/project-rules.md`, but Gemini CLI builds context from the
  `GEMINI.md` hierarchy. Added a root `GEMINI.md` that imports that file rather
  than duplicating it. Verified against `geminicli.com/docs/cli/gemini-md`.
- **`.claude/settings.json` used invented keys.** `allowCommands`/`denyPaths`
  are not Claude Code settings, so the advertised `.env`/`.key` protection and
  the pre-approved generator command never existed. Rewritten to the real
  `permissions.allow`/`permissions.deny` schema.
- Corrected the false claim, repeated across this kit's rules, `AGENTS.md`,
  `docs/ai-ignore-strategy.md`, the READMEs and the generator itself, that
  `.agents/skills/` "is read as a fallback location natively by every supported
  tool." It is not, and that assumption is what left the skills unreachable.
- Fixed the mutually broken links between `prompt-engineer-analyst.md` and
  `design/prompt-patterns.md` in the bundled `rad-prompt-studio`.

### Added

- `.agents/rules/analysis-output.md` — the input-resolution and output-naming
  rule the three bundled `rad-prompt-studio` master prompts reference but which
  was not present in this kit, leaving them unable to resolve a report path.
- `tools/verify-kit.ps1` and `.github/workflows/verify.yml` — a mechanical
  consistency gate (generator drift, Cursor extension, skill-link presence,
  `SKILL.md` frontmatter, `[FILL IN` residue, README image links, `LICENSE`),
  runnable locally as `pwsh tools/verify-kit.ps1` and in CI from one script.


### Added

- `delphi-http-client` skill — consuming HTTP/REST APIs
  (THTTPClient/TNetHTTPClient/TRESTClient decision table, timeout/memory/
  status discipline, JSON, async, retry patterns). Closes the verified
  server-only gap found by the system analysis (#18)

## [1.1.0] - 2026-07-21

Result of a three-way independent system analysis (Claude, Codex, Gemini)
run through the kit's own five-lens discipline — every fix below links to
its GitHub issue.

### Fixed

- Memory leak in `delphi-patterns` `CreateCustomer` example — `LExisting`
  freed before raising, success-path ownership contract stated (#1)
- Memory leak in `dmvc-framework` Create/Update examples — `BodyAs`
  result now freed on every path via `try..finally` (#2)
- `dunitx-testing` fake repository now owns inserted objects
  (`Create(True)`); TearDown releases the interface explicitly (#3)
- Incomplete bulk-`Update` examples in `dext-framework` skill and
  `dext-patterns.md` — added the missing `.Set(...)` step (#4)
- "bank" mistranslations ("banco de dados" leftovers) in
  `horse-patterns.md` and `intraweb-patterns.md` (#5)
- Double negative inverting the SRP rule in `intraweb-patterns.md` (#6)
- Broken `frameworks.md` reference in `devexpress-components` (#7)
- `devexpress-components` filter advice scoped to server-limited
  datasets (#8)
- Generic-catch prohibition scoped to business/domain code with
  explicit top-level-boundary allowance (#9)
- `clean-code` dependent-edit rule scoped to actually-broken
  dependents (#10)
- `intraweb-framework` async events: exception-surfacing guidance
  added (#11)
- `threading`: captured-object lifetime warning for `TThread.Queue` (#12)
- Boss package manager added to `AGENTS.md` stack list (#13)
- Intended `AGENTS.md` vs `.claude/CLAUDE.md` delta documented (#14)
- `rad-repo-scaffold` Python 3 prerequisite declared with manual
  fallback (#15)

### Changed

- `acbr-components` skill merged into `.agents/rules/acbr-patterns.md`
  (SSL-lib abstraction, TEF handler, NFCe/SAT prefixes preserved) —
  one source per topic (#16)

### Removed

- `flexcel-net` skill — C#/.NET content out of a Delphi-only kit;
  `flexcel-vcl` covers the Delphi side (#17)

## [1.0.0] - 2026-07-20

Initial public release as an independent repository.
