# Reagent Setup and Rendering

## Contents

- Dependencies
- React 19 / React 18 setup
- Namespaces
- Mounting roots
- Hydration
- Build tool notes

---

## Dependencies

For modern projects, depend on Reagent and provide React through npm:

```clj
;; deps.edn
{:deps {reagent/reagent {:mvn/version "2.0.1"}}}
```

```bash
npm install react react-dom
```

When pinning React, follow the version already used by the project. Reagent's current documentation uses React 19 from npm and notes that newer minor/patch versions should generally be safe.

For React 18 or older projects that still use cljsjs packages, see `doc/reagent1.md` in upstream Reagent. Do not switch a project between npm React and cljsjs React as a drive-by change.

## Namespaces

```cljs
(ns app.main
  (:require [reagent.core :as r]
            [reagent.dom.client :as rdomc]))
```

Use `reagent.dom.client` for React 18/19 root APIs. Older projects may still use `reagent.dom/render`; preserve that style unless the task is specifically a root API upgrade.

## Mounting with React Root API

Create a root once, then render Hiccup into it:

```cljs
(defonce root
  (rdomc/create-root (.getElementById js/document "app")))

(defn app []
  [:main
   [:h1 "Dashboard"]])

(defn ^:dev/after-load render! []
  (rdomc/render root [app]))

(defn init! []
  (render!))
```

Keep `defonce` around roots and app state during hot reload. Re-render from the hot-reload hook rather than recreating the root every reload.

## Hydration

For server-rendered markup, use `hydrate-root`:

```cljs
(defonce root
  (rdomc/hydrate-root (.getElementById js/document "app") [app]))
```

Make sure the initial client-side Hiccup renders the same structure as the server markup. Hydration mismatch debugging is mostly React debugging; inspect generated markup and the first render inputs.

## Unmounting

```cljs
(rdomc/unmount root)
```

Unmount when tearing down embedded widgets, tests, or single-page app instances mounted by a host page.

## shadow-cljs Notes

With shadow-cljs, React is normally supplied by npm:

```clj
;; shadow-cljs.edn
{:builds
 {:app
  {:target :browser
   :output-dir "public/js"
   :asset-path "/js"
   :modules {:main {:init-fn app.main/init!}}
   :devtools {:after-load app.main/render!}}}}
```

Use normal npm imports for React libraries. In Reagent code, prefer `:>` for native React components and keep props maps in ClojureScript data unless a library explicitly requires prebuilt JS values.

## Reagent 2 Upgrade Notes

Reagent 2 keeps `reagent.dom` available for React 18 compatibility, but current React 19 projects should use `reagent.dom.client`:

```cljs
(ns app.core
  (:require [reagent.dom.client :as rdomc]))

(defonce root
  (rdomc/create-root (.getElementById js/document "app")))

(defn run []
  (rdomc/render root [app]))
```

React 19 is not available through cljsjs UMD packages. Use npm React packages for React 19 projects.

## Testing Notes

React 18/19 and Reagent updates are asynchronous. Tests that mutate ratoms or React state often need to wait for DOM updates. Prefer project-local test utilities; do not assume DOM text changes are synchronous immediately after `reset!` or `swap!`.
