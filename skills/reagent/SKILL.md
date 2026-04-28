---
name: reagent
description: Use when working with Reagent — the ClojureScript interface to React. Activate when the user asks about Hiccup components, reagent.core/atom, ratoms, reactions, cursors, track, wrap, with-let, reagent.dom or reagent.dom.client rendering, React interop, adapt-react-class, reactify-component, as-element, :>, :f>, hooks, function components, compiler options, context, portals, SSR, controlled inputs, React 18/19 setup, or building ClojureScript UIs with React.
version: 1.0.0
---

# Reagent

Reagent lets ClojureScript code build React UIs with Hiccup-like data and ordinary functions. Components return vectors, reactive state lives in ratoms, and Reagent converts the data into React elements.

## Quick Decision: What do you need?

| Task | Go to |
|------|-------|
| Add Reagent to a project, choose dependencies, mount roots, hydrate | [setup-build.md](setup-build.md) |
| Write components, choose Form-1/Form-2/Form-3, lifecycle methods, fragments, keys | [components.md](components.md) |
| Manage ratoms, reactions, cursors, derived state, timing, controlled inputs | [state.md](state.md) |
| Use React libraries or expose Reagent components to React | [interop.md](interop.md) |
| Hooks, function components, context, portals, error boundaries, SSR, compiler options | [react-features.md](react-features.md) |
| Something is broken / warnings / things to avoid | [anti-patterns.md](anti-patterns.md) |

## Core Mental Model

Reagent components are ClojureScript functions that return Hiccup. A vector whose first element is a keyword becomes a DOM element; a vector whose first element is a function becomes a Reagent component; `:>` and `adapt-react-class` bridge to native React components.

`reagent.core/atom` is like a Clojure atom with render tracking. When a component dereferences a ratom during render, Reagent records that dependency. Later ratom changes queue a re-render for dependent components. Updates are batched and flushed around animation frames, with React 18/19 root behavior layered underneath.

Use plain Form-1 components for pure rendering, Form-2 or `with-let` for per-instance local state/setup, and `create-class` only when lifecycle methods, error boundaries, DOM integration, or custom class behavior are needed.

## Namespaces

| Namespace | Purpose |
|-----------|---------|
| `reagent.core` | Hiccup conversion, ratoms, reactions, component helpers, compiler options |
| `reagent.dom` | Legacy DOM rendering helpers |
| `reagent.dom.client` | React 18/19 root API: `create-root`, `render`, `hydrate-root`, `unmount` |
| `reagent.dom.server` | Server-side rendering helpers around React DOM server |
| `reagent.hooks` | Reagent 2 wrappers around React hooks with Clojure value equality for dependencies/state |
| `reagent.ratom` | Lower-level ratom/reaction APIs |

## Default Advice

Prefer data-in/Hiccup-out components, keep side effects out of render, dereference ratoms only where the component should re-render, and keep React interop boundaries explicit. Before changing dependencies or mount code, check the project's Reagent version, React version, and build tool.
