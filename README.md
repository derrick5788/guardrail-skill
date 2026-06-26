# 🛡️ Guardrail

> Universal code guardrail for any codebase. Turn a project's **implicit rules** into **explicit checks that run every time**.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-orange.svg)

Guardrail is a [Claude Code](https://claude.com/claude-code) skill. It turns the rules a project carries in its head (architecture boundaries, naming conventions, the bug you swore you'd never write again) into checks a machine or an AI runs on every edit, every commit, every PR.

A mistake is allowed to happen **once**. The second time, it gets caught on the spot.

It runs entirely by hand with Grep / Glob / Read. No project-specific script, no build step, no language lock-in. Point it at a Python repo, a Go service, or a TypeScript monorepo, and it adapts.

## Why

Three beliefs hold the whole thing together:

1. **Shift errors left.** The same bug gets cheaper the earlier you catch it: edit time (seconds) < commit (half a minute) < CI (minutes) < production (an incident).
2. **Ratchet knowledge.** Every new pitfall becomes a check. The guardrail only grows; it accumulates with the project.
3. **Determinism over diligence.** Don't rely on anyone *remembering* to check. Make the check automatic.

## Every project is different: the three-layer model

The hard part of a *universal* guardrail is that rules can't be one-size-fits-all. Project A is a Fastify monorepo; project B is Django; project C has no localization at all. Guardrail tags every check with the layer it lives on:

| Layer | Meaning | Needs | Examples |
|---|---|---|---|
| **L1 Universal** | Holds for any codebase | Zero config | Dead code, oversized files, hardcoded secrets, dead doc links |
| **L2 Detected** | Universal rule, stack-specific form | Auto-detected | Debug residue (`console.log` / `print` / `fmt.Println`) |
| **L3 Declared** | Belongs only to this project | A `.guardrail.json` file | Layer direction, forbidden terms, sensitive dirs, locales |

L1 runs out of the box. L2 adapts after Guardrail reads your manifest (`package.json`, `go.mod`, and so on). L3 is whatever you declare in a small `.guardrail.json` at the project root.

## What it checks

23 checks across five categories. Every one is documented in [`guardrail/SKILL.md`](guardrail/SKILL.md) with how to verify it by hand, what a violation looks like, and how to fix it.

- **Entropy & Hygiene**: `unused-import`, `dead-code`, `oversized-file`, `oversized-function`, `debug-residual`, `todo-debt`, `duplicate-helper`, `commented-out-code`
- **Architecture boundaries**: `layer-direction`, `peer-module-import`, `circular-dependency`, `defined-but-unwired`
- **Consistency**: `i18n-key-parity`, `i18n-placeholder-parity`, `magic-literal`, `config-single-source`
- **Security**: `hardcoded-secret`, `sensitive-file-in-public`, `missing-auth-guard`, `unvalidated-input`
- **Documentation**: `dead-doc-link`, `stale-temp-doc`, `doc-code-drift`

## Install

Guardrail is a Claude Code skill, which is a folder under `.claude/skills/`.

**Global (available in every project):**
```bash
git clone https://github.com/derrick5788/guardrail-skill.git
cp -r guardrail-skill/guardrail ~/.claude/skills/
```

**Single project:**
```bash
cp -r guardrail-skill/guardrail /path/to/your-project/.claude/skills/
```

Restart Claude Code so it picks up the new skill, then type `/guardrail`.

## Usage

One entry point, several modes:

```
/guardrail detect       First time in a repo: profile it, optionally scaffold .guardrail.json
/guardrail scan         Entropy scan: dead code, debug residue, stale docs, security smells
/guardrail modules      Architecture boundaries: layer direction, peer imports, cycles, wiring
/guardrail i18n         Localization: key parity, placeholder parity, forbidden terms
/guardrail gc           Garbage collection (mutates files): delete debug residue + stale docs
/guardrail health       Roll everything up into a health score + priorities
/guardrail pre-commit   Every error-level rule, run before committing
```

## Configure

Drop a `.guardrail.json` at your project root to declare the L3 rules Guardrail can't guess. The full field reference lives in [`guardrail/SKILL.md`](guardrail/SKILL.md#the-guardrailjson-convention). A taste:

```json
{
  "layers": ["routes", "services", "lib"],
  "sensitiveDirs": ["public/uploads"],
  "i18nLocales": ["en", "zh", "ja"],
  "fileSizeLimit": 500,
  "escapeHatch": "guardrail-ok"
}
```

Any line carrying the escape-hatch comment (`// guardrail-ok`) is exempted. Exceptions must be declared, not smuggled.

## Automate (optional)

Running by hand is the floor. Once a project gets serious, weld the checks onto your workflow for defense in depth: edit-time (IDE hook), `pre-commit` (block the commit), `post-commit` (gc self-heal), CI (must pass to merge). Hook examples are in [`guardrail/SKILL.md`](guardrail/SKILL.md#wiring-up-automated-triggers).

## Origin

Guardrail was distilled from a real production codebase, where the same methodology grew into 56 project-specific checks plus AST-level reinforcement and four automated triggers. The universal skill is the foundation; each project grows its own guardrail from it. That story is the closing section of [`guardrail/SKILL.md`](guardrail/SKILL.md#a-real-world-example-thepeoplebook).

## License

[MIT](LICENSE) © 2026 derrick5788
