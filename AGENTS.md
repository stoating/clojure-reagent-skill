# Agent instructions

This repository contains the **`reagent`** skill — a structured set of Markdown files that teach an AI coding agent how to work with Reagent, the ClojureScript interface to React.

**Any agent that understands this `AGENTS.md` convention should:**

1. Treat `reagent/SKILL.md` as the entry point — it contains a decision table pointing to the right reference file for the task.
2. Load reference files on demand based on that table:
   - `setup-build.md` — dependencies, React npm packages, namespaces, roots, render/hydrate, shadow-cljs and cljsjs notes
   - `components.md` — Hiccup syntax, Form-1/Form-2/Form-3 components, lifecycle methods, fragments, keys
   - `state.md` — `reagent.core/atom`, reactions, cursors, `track`, `wrap`, batching, `with-let`, controlled inputs
   - `interop.md` — React library interop, `:>`, `adapt-react-class`, `reactify-component`, `as-element`, props and children
   - `react-features.md` — hooks, function components, compiler options, context, portals, error boundaries, SSR
   - `anti-patterns.md` — common mistakes and things to avoid
3. Prefer idiomatic Reagent Hiccup and ratoms for Reagent components, and use React interop forms only when crossing into React libraries or React-only features.
4. Clarify the React/Reagent major version and build tool before suggesting dependency or root-rendering changes.

This file follows the [agents.md](https://agents.md/) convention and is honored by OpenAI Codex CLI, Cursor, Aider, Zed, Amp, Gemini CLI, Google Jules, Windsurf, Factory, RooCode, and many others.

For Claude Code, the richer native format is `.claude-plugin/` + `reagent/SKILL.md`.
