# vs2019-extension-dev-skill

**[English](README.md) | [中文](README.zh-CN.md)**

An AI skill (Claude Code SKILL.md format) with battle-tested guidance for developing **Visual Studio 2019 VSIX editor extensions** — dev workflow, key editor APIs, offline build, VSIX packaging, install/deploy, debugging, testing and publishing, plus a complete list of real-world pitfalls.

## Install

Clone or download this repo, then copy `SKILL.md` to one of:

- **User level** (all projects): `~/.claude/skills/vs2019-extension-dev/SKILL.md`
- **Project level**: `.claude/skills/vs2019-extension-dev/SKILL.md` inside your project

The skill is picked up automatically by Claude Code / compatible agents via the frontmatter (`name: vs2019-extension-dev`).

## Contents

- Environment pre-checks (VS2019, MSBuild, Roslyn, targeting packs, network)
- Development workflow (API research → offline scaffolding → smoke test → iterate)
- Offline VSIX packaging (OPC zip rules, PowerShell pitfalls)
- Key editor extension implementation points (margins, scroll events, outlining, classifiers, zoom semantics)
- Pixel-perfect geometry alignment (TranslatePoint, DPI traps)
- Testing checklist, debugging methods, GitHub publishing flow
- Pitfalls B1–B5: VSIXInstaller 17.14 vs VS2019 quirks, API gotchas, offline build, permissions, PowerShell encoding

## Reference Project

The skill was distilled from building [vs2019-sticky-scroll](https://github.com/CJ-tpub/vs2019-sticky-scroll) — a complete sticky-scroll extension with offline build scripts.

## License

MIT — see [LICENSE](LICENSE).
