---
name: guardrail
description: "Universal code Guardrail for any codebase: turns a project's rules into checks that run every time. Run structural drift scans, dead-code / entropy checks, architecture boundary audits, i18n consistency, garbage collection, and pre-commit gates. Adapts to any language or stack by detecting the project and reading an optional .guardrail.json. Use this skill whenever the user says /guardrail, 'scan for drift', 'check code health', 'entropy scan', 'audit architecture boundaries', 'find dead code', 'audit i18n', 'pre-commit check', or wants to set up automated quality gates: even if they don't name the skill explicitly."
---

# Guardrail: Universal Code Sensor

Turn a project's **implicit rules** (architecture boundaries, naming conventions, hard-won lessons) into **explicit checks that run every time**. A given mistake is allowed to happen once; the second time, a machine or an AI catches it on the spot.

Three core beliefs:

1. **Shift errors left**: the same bug gets cheaper the earlier you catch it: edit time (seconds) < commit time (half a minute) < CI (minutes) < production (an incident). Every check exists to push errors as far left as possible.
2. **Ratchet knowledge**: each new pitfall becomes a check. The guardrail only grows; it accumulates with the project.
3. **Determinism over diligence**: don't rely on a human (or an AI) *remembering* to check. Make the check an automatic action the machine runs every time.

> This skill **depends on no project-specific script**. It runs by hand with Grep / Glob / Read, so it works on any project in any language. When a project wants to harden it into automation, see "Codify into automated checks" at the end.

---

## The core problem: every project differs

The hardest part of a universal guardrail is that rules can't be one-size-fits-all. Project A is a Fastify monorepo whose boundaries are `routes/` and `services/`; project B is Django; project C has no localization at all.

The answer is a **three-layer model**. Every check is tagged with the layer it belongs to:

| Layer | Meaning | What it needs | Examples |
|---|---|---|---|
| **L1 Universal** | Holds for any codebase | Runs out of the box, zero config | Dead code, oversized files, hardcoded secrets, dead doc links |
| **L2 Detected** | Rule is universal, but its **form** varies by stack | Skill detects the project and adapts automatically | Debug residue (JS `console.log` / Py `print` / Go `fmt.Println`), layer-directory recognition |
| **L3 Declared** | Belongs only to this project | Read `.guardrail.json` from the project root | Layer direction, forbidden terms, sensitive dirs, locale list |

**How to use it**: entering a new project, run `detect` first (let the skill get to know the project), and if needed generate a `.guardrail.json` to declare the L3 rules. After that, L1 runs directly, L2 adapts automatically, and L3 runs per your declaration. Append project-specific pitfalls to `.guardrail.json` as you find them.

---

## Mode overview

One entry point, multiple modes. `/guardrail <mode>`.

| Mode | What it does |
|------|-------------|
| `detect` | Profile the project: language, stack, directory layout, whether it has i18n, layering conventions; optionally generate a `.guardrail.json` template |
| `scan` | Entropy scan: dead code, unused imports, oversized files, debug residue, stale docs, duplicated code |
| `gc` | Garbage collection (**mutates files**): delete debug residue + stale temp docs; report dead links / duplicates / TODOs |
| `i18n` | Localization consistency: key parity + placeholder parity + forbidden terms (needs L3 `locales`) |
| `modules` | Architecture boundaries: layer direction, peer-module imports, circular dependencies, wiring completeness |
| `health` | Overall health report: every dimension rolled up into a score + priorities |
| `pre-commit` | Combined pre-commit check: run every error-level rule |
| (no arg) | Show this help |

---

## Mode: detect

The first step into an unfamiliar project. Let the skill get to know it so later checks know how to run.

### Steps

1. **Identify language / stack**: Read the manifest files at the project root:
   - `package.json` (JS/TS; read dependencies to spot the framework: next/react/fastify/express/vue…)
   - `requirements.txt` / `pyproject.toml` (Python), `go.mod` (Go), `Cargo.toml` (Rust), `pom.xml` / `build.gradle` (JVM), `Gemfile` (Ruby), `composer.json` (PHP)
2. **Identify structure**: Glob the top-level directories and infer the layout: monorepo (`apps/*`, `packages/*`), MVC (`models/`, `views/`, `controllers/`), layered (`routes/` → `services/` → `lib/`), or flat.
3. **Identify localization**: Glob for `**/{messages,locales,i18n,lang}/*.{json,yaml,po}`; if found, record the locale list.
4. **Identify existing conventions**: Read `README` / `CONTRIBUTING` / `CLAUDE.md` / `.editorconfig` / lint configs, and pull out rules already written down (line limits, forbidden terms, directory boundaries).
5. **Output**: a "project profile", and a proposal: `Identified as <stack>, layout <X>, locales <Y>. Want me to generate a .guardrail.json to pin down the L3 rules?`

### Output example

```
Project Detect
==============
Language ......... TypeScript (Node)
Frameworks ....... Next.js (web) + Fastify (api)
Layout ........... monorepo: apps/{web,api}, packages/{shared}
Layers (guessed) . routes → services → lib   [confirm direction]
i18n ............. yes: en, zh, ja (web/i18n)
File-size limit .. not declared [default 500 lines]

Suggestion: generate .guardrail.json to pin layer direction + locale list + sensitive dirs.
```

---

## The .guardrail.json convention

Place it at the **target project's root**. It declares the L3 rules the skill can't detect: the ones that belong only to this project. Every field is optional; when absent, L1 defaults + L2 detected values are used.

```json
{
  "layers": ["routes", "services", "lib"],
  "_comment_layers": "Dependencies may only point left→right. routes may import services; services may not import routes.",

  "peerIsolation": ["routes", "modules/*"],
  "_comment_peer": "Files within these directories may not import one another (no peer imports).",

  "forbiddenTerms": [
    { "pattern": "TODO-SHIP", "where": "src/**", "why": "placeholder that must be cleared before release" },
    { "pattern": "InternalCodenameX", "where": "**/i18n/**", "why": "internal codenames must not appear in user-facing copy" }
  ],

  "sensitiveDirs": ["public/uploads", "static/files"],
  "_comment_sensitive": "These public directories must not contain sensitive files (.env/.pem/.key/.sql/.epub, etc.).",

  "i18nLocales": ["en", "zh", "ja"],
  "i18nDir": "web/i18n/messages",

  "fileSizeLimit": 500,
  "functionSizeLimit": 60,

  "exemptPaths": ["**/*.test.*", "**/__tests__/**", "**/*.generated.*", "**/migrations/**"],

  "debugMarkers": ["console.log", "console.debug", "debugger"],
  "_comment_debug": "If omitted, defaults follow the detected language (JS=console.log / Py=print / Go=fmt.Println).",

  "escapeHatch": "guardrail-ok"
}
```

**Escape hatch**: any check is exempted on a line that carries the `escapeHatch` comment (default `guardrail-ok`). This forces the author to *explicitly* declare "I know this is an exception" rather than quietly bypassing the rule.

---

## The full check list

Each check uses the same four parts: **What** / **How to check** / **Violation** / **Fix**. It is tagged with its layer (L1/L2/L3) and default level (error blocks / warn advises / info notes).

> When running by hand, always use Grep / Glob / Read: **do not shell out to search commands**. Read `.guardrail.json` first to get L3 params and `exemptPaths`; every scan skips the exempt paths.

### A. Entropy & Hygiene

#### unused-import · L1 · warn
- **What**: a symbol imported but never used.
- **How to check**: for each source file, Grep the `import` lines to extract the imported names, then search the rest of the file for each name (zero occurrences = unused).
- **Violation**: `import { useState } from 'react'` with no further `useState` in the file.
- **Fix**: remove that import.

#### dead-code · L1 · warn
- **What**: a function / constant / component that is defined and exported but referenced nowhere.
- **How to check**: Grep for `export (function|const|class) <Name>`, then search the whole project for references to `<Name>`; if it only appears at the definition, it's dead. Watch for public entry points (`index`, API handlers, routes) that a framework may invoke implicitly: exclude those first.
- **Violation**: `export function formatLegacyDate()` with no importer anywhere.
- **Fix**: after confirming no implicit caller, delete it; if it's a reserved API, add a note or an escape hatch.

#### oversized-file · L2 · warn
- **What**: a file over the threshold (default 500 lines; override with L3 `fileSizeLimit`).
- **How to check**: Glob source files, Read line counts, flag those over the threshold. Skip `exemptPaths` (tests and generated files are often legitimately long).
- **Violation**: a 900-line `utils.ts`.
- **Fix**: split by responsibility into smaller modules.

#### oversized-function · L2 · warn
- **What**: a giant function over the threshold (default 60 lines; L3 `functionSizeLimit`).
- **How to check**: Read the file, locate function boundaries, count body lines.
- **Violation**: a 200-line handler doing eight things.
- **Fix**: extract sub-functions; one function, one job.

#### debug-residual · L2 · warn
- **What**: debug output left behind. Its **form varies by language** (L2).
- **How to check**: take the markers for the detected language (override with L3 `debugMarkers`): JS/TS `console.log(` / `debugger`; Python `print(` / `breakpoint(`; Go `fmt.Println(`; Ruby `puts ` / `binding.pry`. Grep these, skipping tests, seeds, scripts, and logging wrappers.
- **Violation**: `console.log(user)` left in a handler.
- **Fix**: remove it, or replace with the project's structured logger.
- **Auto-fixable by gc** (only standalone lines).

#### todo-debt · L1 · info
- **What**: accumulated `TODO` / `FIXME` / `HACK` / `XXX` comments.
- **How to check**: Grep `(TODO|FIXME|HACK|XXX)` in source directories.
- **Violation**: `// FIXME: this isn't concurrency-safe`.
- **Fix**: do it now, or open an issue and link it: don't leave it drifting ownerless.

#### duplicate-helper · L1 · warn
- **What**: identically named / nearly identical utility functions scattered across files (copy-paste).
- **How to check**: Grep `(function|const) <name>` to collect local function names; flag any name implemented in ≥3 places.
- **Violation**: `formatPrice()` rewritten in four different files.
- **Fix**: extract to a shared `lib/` / `utils/` and reference one copy everywhere.

#### commented-out-code · L1 · info
- **What**: whole blocks of code commented out (not explanatory comments).
- **How to check**: Grep for consecutive comment-prefixed lines whose content looks like code (contains `=`, `(`, `;`, `{`).
- **Violation**: an old implementation commented out three months ago.
- **Fix**: delete it: history lives in version control, not in comments.

### B. Architecture boundaries

#### layer-direction · L3 · error
- **What**: an inverted dependency. The direction declared in L3 `layers` only points left→right.
- **How to check**: for each layer directory, Grep its imports and look for references to a layer "further left (higher up)". Example: `services/` containing `from '.../routes/...'` = inversion.
- **Violation**: `services/user.ts` with `import { router } from '../routes/auth'`.
- **Fix**: push shared logic down to a lower layer (one both can depend on), or invert the dependency.

#### peer-module-import · L3 · error
- **What**: sibling modules that should stay isolated importing each other directly (L3 `peerIsolation`).
- **How to check**: within the directories listed in `peerIsolation`, Grep for a module file importing **another module in the same directory**.
- **Violation**: `routes/books.ts` with `import { castVote } from './votes'`.
- **Fix**: lift the shared logic into a lower `services/` / `lib/` that both modules pull from.

#### circular-dependency · L1 · error
- **What**: A imports B, and B (directly or indirectly) imports A back.
- **How to check**: for a suspect file, Read its imports and follow one or two hops to see if it loops. Two files importing each other is the most common case: check that first.
- **Violation**: `a.ts → b.ts → a.ts`.
- **Fix**: extract the shared part into a third module to break the cycle.

#### defined-but-unwired · L2 · warn
- **What**: an entry point built but not wired in: a route file not registered, a handler not mounted, a component never used.
- **How to check**: Glob all route / entry files, and at the central assembly point (`server`, `app`, `router`, `index`) Grep whether each is registered / imported.
- **Violation**: `routes/glossary.ts` exists, but `server.ts` has no mention of it.
- **Fix**: register it at the assembly point; if abandoned, delete the file.

### C. Consistency

#### i18n-key-parity · L3 · error
- **What**: keys out of alignment across locale files (needs L3 `i18nLocales` + `i18nDir`).
- **How to check**: Read each locale file, flatten recursively into a key set, take the union; report keys missing from any locale (naming which one).
- **Violation**: `en.json` has `checkout.title`, `zh.json` doesn't.
- **Fix**: add the missing key to the locale that lacks it.

#### i18n-placeholder-parity · L3 · warn
- **What**: placeholders inconsistent across locales for the same key.
- **How to check**: for each key, extract the `{var}` / `%s` / `{{x}}` placeholders from each locale's value and compare the sets.
- **Violation**: `en` is `Hello {name}`, `fr` is `Bonjour` (dropped `{name}`).
- **Fix**: restore the placeholder so all locales match.

#### magic-literal · L3 · warn
- **What**: bare literals scattered where an enum / constant belongs (L3 may declare the managed enum set).
- **How to check**: Grep for bare string literals of known enum values (e.g. status values `'pending'` / `'active'`) appearing outside the shared enum.
- **Violation**: `if (status === 'piad')`: and misspelled, too.
- **Fix**: reference the shared enum / constant so the type system catches typos.

#### config-single-source · L3 · warn
- **What**: the same config / magic number written separately in many places.
- **How to check**: Grep for repeated base URLs, timeout values, limits, etc. that should converge to one config.
- **Violation**: a `30000` timeout written independently in five files.
- **Fix**: converge to a single config source and reference it everywhere.

### D. Security

#### hardcoded-secret · L1 · error
- **What**: a secret / token / password / connection string hardcoded in source.
- **How to check**: Grep high-risk patterns: `(api[_-]?key|secret|token|password)\s*[:=]\s*['"]`, `sk_live_`, `AKIA` (AWS), `-----BEGIN .* PRIVATE KEY-----`. Exclude test placeholders and `.env.example`.
- **Violation**: `const KEY = 'sk_live_abc123'`.
- **Fix**: move to environment variables / a secrets manager, **and rotate the leaked secret** (anything in git history counts as leaked).

#### sensitive-file-in-public · L3 · error
- **What**: a sensitive file landed in a publicly served static directory (L3 `sensitiveDirs`).
- **How to check**: Glob `sensitiveDirs` for `*.{env,pem,key,sql,bak,zip,epub,pdf,docx}`.
- **Violation**: `public/uploads/backup.sql`: downloadable by anyone.
- **Fix**: move it to an auth-gated private directory; serve via an authenticated endpoint.

#### missing-auth-guard · L3 · error
- **What**: an endpoint that should be authenticated is missing the auth middleware (L3 declares the protected path prefixes).
- **How to check**: Glob handlers in the protected area, Read each to confirm the agreed auth middleware / decorator is attached.
- **Violation**: the `admin/deleteUser` handler has no `requireAuth`.
- **Fix**: attach the auth middleware; if genuinely public, add an escape hatch with a note.

#### unvalidated-input · L3 · warn
- **What**: external input (body / query / params) used directly without schema validation.
- **How to check**: Grep handlers that read `req.body.*` / `request.json()` directly with no adjacent validation call (zod / pydantic / joi, etc.: L3 declares which).
- **Violation**: `const id = req.body.id` taken straight to a DB query.
- **Fix**: validate against a schema before use.

### E. Documentation

#### dead-doc-link · L1 · error
- **What**: a relative link in docs (README / index / CLAUDE.md) pointing to a file that doesn't exist.
- **How to check**: Read the key docs, Grep for relative links in `](path)` form, and Glob each target to verify it exists. Skip `http(s)://` and `#` anchors.
- **Violation**: a README linking to `docs/SETUP.md`, long since deleted.
- **Fix**: correct the path, or create the missing file.

#### stale-temp-doc · L1 · warn
- **What**: accumulated temp / handoff / session docs (only the latest should remain).
- **How to check**: Glob the temp-doc convention directory (e.g. `docs/handoff/SESSION-*.md`); more than one is a flag.
- **Violation**: five old sessions sitting in `handoff/`.
- **Fix**: keep only the latest, delete the rest. **Auto-cleanable by gc.**

#### doc-code-drift · L2 · warn
- **What**: numbers / lists in docs out of sync with the code (module counts, route counts, command lists).
- **How to check**: if an architecture doc has a "module table / route table", count its entries and compare to the actual file count from Glob; a large gap is drift.
- **Violation**: the doc says "12 modules", there are actually 19.
- **Fix**: update the doc to match the code (or vice versa: decide which is the source of truth).

---

## Mode details

Which categories each mode runs, plus how it wraps up. Every mode reads `.guardrail.json` first; with no config, it falls back to L1 + L2 detected values.

### scan
Runs **A Entropy & Hygiene + E Documentation + D Security**. Finds drift, dead code, and rule violations. Doesn't mutate files; reports only.

### gc (mutates files)
Garbage collection: auto-fix what it safely can, report the rest. **It only touches deterministic, low-risk changes**:
- **Auto-fix**: delete `debug-residual` (standalone lines only), delete `stale-temp-doc` (keep latest).
- **Report only**: `dead-doc-link`, `duplicate-helper`, `todo-debt`, and anything needing judgment or written content.
- Closes with `X auto-fixed / Y need human review`. Prompt the user to review with `git diff`.

### i18n
Runs **the two i18n checks in C + forbidden terms** (those `forbiddenTerms` whose `where` matches locale directories). Needs L3 `i18nLocales`; if undeclared, skip with a note: "this project declares no localization."

### modules
Runs **all of B Architecture boundaries**. Needs L3 `layers` / `peerIsolation`; if undeclared, it can only run `circular-dependency` (L1) and `defined-but-unwired` (L2), with a note: "declare layers to unlock layering checks."

### health
A step-back health report. Rolls every dimension into a score + priorities. Metrics are tunable per project:

```
Guardrail Health
================
Config (.guardrail.json) . present        [OK]
Dead code ................ 3 files         [REVIEW]
Files over limit ......... 4               [REVIEW]
Debug residuals .......... 0               [OK]
i18n key parity .......... 2 missing       [ISSUES]
Architecture boundary .... 0 violations    [OK]
Dead doc links ........... 1               [FIX]
Hardcoded secrets ........ 0               [OK]

Overall: 5/8 green: Score: 63%
Priority: fill missing i18n keys → fix dead doc link → handle dead code
```

### pre-commit
Runs every **error-level** rule (across all categories). On any error, list them and advise fixing before committing; if clean, output `Pre-commit: all clear`. Also remind to run type checks / lint (per stack).

---

## Wiring up automated triggers

Running by hand is the foundation; once a project gets serious, weld the checks onto a few points in the workflow for defense in depth. These triggers are **language-agnostic**, and land in one of two ways:

- **Lightweight (pure AI)**: the hook triggers an AI to run the relevant mode of this skill.
- **Codified (project script)**: turn the high-frequency error-level rules into the project's own script (see the next section); the hook calls the script: fast and deterministic.

| Point | Trigger | Runs | Blocks? |
|---|---|---|---|
| File just edited | Editor / IDE hook (e.g. Claude Code PostToolUse, matching Edit\|Write) | scan (error-level) → feed results back to the AI to fix on the spot | No: instant feedback |
| Before commit | git `pre-commit` | the pre-commit combined check | Yes: errors block the commit |
| After commit | git `post-commit` | gc self-heal | No: auto cleanup |
| push / PR | CI (GitHub Actions, etc.) | full run + type checks | Yes: must pass to merge |

A `pre-commit` hook example (calling the project's codified script; failure blocks):

```sh
#!/bin/sh
# Run the project script if present; otherwise prompt to run /guardrail pre-commit by hand
if [ -f scripts/guardrail-check.* ]; then
  <runner> scripts/guardrail-check.* || {
    echo "Commit blocked: guardrail found errors. (--no-verify bypasses; CI still catches it)"
    exit 1
  }
fi
```

> Commit hooks should run only on the **changed files** (take `git diff --staged --name-only`), not re-scan the whole repo: it gets slow as the project grows.

---

## Codify into automated checks (the knowledge loop)

This is the heart of the guardrail approach: **the universal skill is the foundation + the methodology; each project, as it's used, grows its own dedicated guardrail from it.**

One pitfall → one check, the flow:

1. **Reproduce and locate**: what's the root cause?
2. **Write the human-readable rule**: record it in the project's `HARD-RULES` / `CONTRIBUTING`, explaining "why you can't write it this way."
3. **Turn it into a machine check**: anything parameterizable (forbidden terms, sensitive dirs, layers) goes into `.guardrail.json`; anything that can't be expressed that way becomes a check function in the project script (follow this list's four-part shape).
4. **Wire up the trigger**: make it run automatically at edit / commit time.

That way, the second time the same pitfall appears, the machine catches it on the spot: no human has to remember.

### A real-world example: ThePeopleBook

One project that fully instantiated this methodology (for reference, not a universal rule):

- **L3 rules** are codified into a script `harness-check.ts` (the project's own name for it), with **56** project-specific checks: layer direction (`services` may not import `routes`), bypassing the auth wrapper, ORM queries requiring a field allowlist, three-locale key parity, a dozen database-migration schema-constraint guards, third-party SDKs gated by consent… all of it distilled from real incidents.
- **AST reinforcement**: for backend rules regex can't express, a separate syntax-tree parser implements 7 more, with **counterexample tests** (fed "should error" and "should not error" samples to ensure the rules don't decay).
- **Four triggers**: edit time (PostToolUse feeds errors back to the AI), `pre-commit` (blocks commits), `post-commit` (gc self-heal), CI (full run + type checks across seven sub-projects).
- **Escape hatch**: `guardrail-ok`-style inline comments.

Its 56 are almost all **project specializations** of some universal pattern in this list: `peer-module-import` → "routes don't import each other"; `sensitive-file-in-public` → "EPUBs stay out of public/uploads"; `i18n-key-parity` → "zh/zh-TW/en three-locale alignment." **The universal list gives you the pattern; `.guardrail.json` and the project script give you this project's concrete values.**

---

## Output format

Every mode, uniformly:

```
Guardrail <Mode>
================

[ERROR] <rule-id>
  <file>:<line>
  <description>
  Fix: <how to fix>

[WARN] <rule-id>
  <file>:<line>
  <description>
  Fix: <how to fix>

[INFO] <rule-id>
  <file>:<line>: <one line>

Summary: N errors / M warnings / K info
```

Every finding carries a `Fix:`: a report doesn't just say "this is wrong," it says "here's how to change it."
