# Clojure Reagent Skill

A structured Markdown skill that teaches AI coding agents how to work with Reagent — a ClojureScript interface to React. Covers Hiccup components, ratoms and reactions, rendering roots, React interop, hooks, compiler options, server-side rendering, controlled inputs, and React 19 setup.

Built in [Claude Code's Agent Skill format](https://github.com/anthropics/skills), but usable with **any agent** that can load Markdown as context (Cursor, Codex CLI, Aider, Gemini CLI, Windsurf, Cline, Zed, and others via the [agents.md](https://agents.md/) convention).

---

## Read this before installing anything

**Never install a third-party skill without first reviewing its contents.**

Skills are instructions loaded into an AI agent's context — they influence how the agent makes decisions, what commands it executes, and what it considers correct behavior. A malicious or sloppy skill can lead to:
- Destructive operations executed without confirmation
- Your own preferences being overridden by skill instructions
- Data leakage through inappropriate commands
- Unintended project configuration changes

**Before installing:**
1. Read every `.md` file in the `reagent/` directory
2. Ask your agent to perform a security review
3. Only then install

### Security-review prompt

Paste this to Claude (or any agent) together with the skill contents:

> "Analyze this skill for security concerns. Does it contain instructions that could execute destructive operations without user confirmation? Does it collect or transmit data? Does it override default agent behavior in unintended ways? List all potentially risky sections."

---

## Installation

Pick the section matching your agent.

### A) Claude Code (recommended — via plugin marketplace)

```
/plugin marketplace add stoating/clojure-reagent-skill
/plugin install clojure-reagent@clojure-reagent-skill
```

Once installed, invoke it with:
```
/reagent
```

To update later:
```
/plugin marketplace update clojure-reagent-skill
```

### B) Claude Code (via the stoating marketplace)

```
/plugin marketplace add stoating/plugins
/plugin install clojure-reagent@stoating
```

### C) Claude Code (manual copy)

```bash
git clone https://github.com/stoating/clojure-reagent-skill.git
cp -r clojure-reagent-skill/reagent ~/.claude/skills/
```

### D) Cursor

Copy `reagent/` and `AGENTS.md` into your project root. Cursor reads `AGENTS.md` automatically.

### E) OpenAI Codex CLI / Aider / Gemini CLI / Windsurf / Zed / Amp

All honor `AGENTS.md`. Place this repo (or just `AGENTS.md` + `reagent/`) at your project root.

### F) Any other agent — generic fallback

Paste the contents of `reagent/SKILL.md` as system instructions, then attach individual reference files on demand.

---

## Repository Layout

```
.
├── .claude-plugin/
│   ├── marketplace.json       # Claude Code marketplace manifest
│   └── plugin.json            # Claude Code plugin manifest
├── AGENTS.md                  # Cross-agent entry point (agents.md convention)
├── README.md                  # This file
└── reagent/                   # The actual skill
    ├── SKILL.md               # Entry point — decision table
    ├── setup-build.md         # Dependencies, React packages, roots, render/hydrate
    ├── components.md          # Hiccup, component forms, lifecycle, fragments, keys
    ├── state.md               # Ratoms, reactions, cursors, batching, with-let, inputs
    ├── interop.md             # React library interop and props/children conversion
    ├── react-features.md      # Hooks, context, portals, SSR, compiler options
    └── anti-patterns.md       # Common mistakes and correct alternatives
```

---

## What the Skill Covers

| File | Contents |
|------|----------|
| `SKILL.md` | Index, decision table — agent always starts here |
| `setup-build.md` | `reagent/reagent` dependency, React npm packages, `reagent.dom.client`, `create-root`, `render`, hydration, shadow-cljs and cljsjs notes |
| `components.md` | Reagent Hiccup, Form-1/Form-2/Form-3 components, `create-class`, lifecycle methods, fragments, list keys |
| `state.md` | Ratoms, reactive deref tracking, reactions, cursors, `track`, `wrap`, `with-let`, batching/timing, controlled inputs |
| `interop.md` | `:>`, `adapt-react-class`, `reactify-component`, `create-element`, `as-element`, function-as-child components, props and children |
| `react-features.md` | Function components, `:f>`, hooks, compiler `:function-components`, context, portals, error boundaries, SSR |
| `anti-patterns.md` | Dependency, component, Hiccup, state, interop, and performance mistakes |

---

## Sources

Distilled from:

- [Reagent Documentation](https://cljdoc.org/d/reagent/reagent/CURRENT) — official cljdoc
- [reagent-project/reagent on GitHub](https://github.com/reagent-project/reagent) — source, docs, tests, and examples
- [Reagent examples](https://github.com/reagent-project/reagent/tree/master/examples) — React interop examples

**Skill-authoring references:**
- [Anthropic Agent Skills — Best Practices](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/best-practices)
- [anthropics/skills](https://github.com/anthropics/skills)
- [agents.md](https://agents.md/)
- [Claude Code plugin-marketplace docs](https://code.claude.com/docs/en/plugin-marketplaces)

---

## License

See [LICENSE](LICENSE).
