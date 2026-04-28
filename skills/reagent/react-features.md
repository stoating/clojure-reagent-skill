# React Features in Reagent

## Contents

- Function components and hooks
- Compiler options
- Context
- Error boundaries
- Portals
- Server-side rendering

---

## Function Components and Hooks

By default, Reagent wraps ClojureScript functions in class components. React hooks require function components.

Use `:f>` to call a Reagent function as a function component where hooks and ratoms both work:

```cljs
(ns app.counter
  (:require ["react" :as react]))

(defn hook-counter []
  (let [[count set-count] (react/useState 0)]
    [:button {:on-click #(set-count inc)}
     "Count: " count]))

(defn app []
  [:main
   [:f> hook-counter]])
```

Use `:r>` or `r/create-element` for raw React function components when you do not need ratoms inside that component.

In Reagent 2, `reagent.core/defc` defines a Reagent function component directly:

```cljs
(ns app.counter
  (:require [reagent.core :as r]
            [reagent.hooks :as hooks]))

(r/defc hook-counter []
  (let [[count set-count] (hooks/use-state 0)]
    [:button {:on-click #(set-count inc)}
     "Count: " count]))
```

`defc` components are meant to be used as components in Hiccup (`[hook-counter]`), not called as ordinary functions.

## `reagent.hooks`

Reagent 2 includes `reagent.hooks` wrappers for React hooks. These wrappers use Clojure value equality for dependency vectors and state updates where React would normally use JavaScript `Object.is`.

```cljs
(ns app.search
  (:require [reagent.core :as r]
            [reagent.hooks :as hooks]))

(r/defc search-box [{:keys [on-search]}]
  (let [[query set-query] (hooks/use-state "")]
    (hooks/use-effect
     #(on-search query)
     [query])
    [:input {:value query
             :on-change #(set-query (.. % -target -value))}]))
```

Use raw React hooks from `"react"` when the project already does so or when a wrapper is unavailable. Use `reagent.hooks` when Clojure data equality in dependencies or state is important.

## Compiler Option: Function Components

You can opt a compiler into function components:

```cljs
(def functional-compiler
  (r/create-compiler {:function-components true}))

(r/set-default-compiler! functional-compiler)
```

Or pass the compiler to rendering/conversion calls:

```cljs
(rdomc/render root [app] functional-compiler)
(r/as-element [app] functional-compiler)
```

This changes component compilation behavior across code using that compiler. Check library compatibility before making it a global default.

## Context

Use native React context with `:>`:

```cljs
(defonce theme-context (react/createContext "light"))
(def Provider (.-Provider theme-context))
(def Consumer (.-Consumer theme-context))

(defn app []
  [:> Provider {:value "dark"}
   [:> Consumer {}
    (fn [theme]
      (r/as-element [:div "Theme: " theme]))]])
```

For hooks:

```cljs
(defn show-theme []
  (let [theme (react/useContext theme-context)]
    [:p theme]))

[:f> show-theme]
```

## Error Boundaries

Use `r/create-class` for error boundaries:

```cljs
(defn error-boundary [child]
  (let [error (r/atom nil)]
    (r/create-class
     {:display-name "error-boundary"
      :get-derived-state-from-error
      (fn [e]
        (reset! error e)
        #js {})
      :component-did-catch
      (fn [_this e info]
        (js/console.error e info))
      :reagent-render
      (fn [child]
        (if @error
          [:div
           [:p "Something went wrong."]
           [:button {:on-click #(reset! error nil)} "Try again"]]
          child))})))
```

React expects `getDerivedStateFromError` to update state. Using a ratom is possible because it is closed over by the static method, but React state may be clearer for complex boundaries.

## Portals

Use React DOM portals with `r/as-element`:

```cljs
(defn modal-portal [content]
  (let [el (.getElementById js/document "modal-root")]
    (react-dom/createPortal (r/as-element content) el)))
```

## Server-Side Rendering

Reagent can render through React DOM server in a JS runtime such as Node:

```cljs
(reagent.dom.server/render-to-string
 (r/as-element [app]))
```

Rendering Reagent components on the JVM is out of scope for upstream Reagent. If the project needs JVM-side HTML, use a Clojure Hiccup renderer for static markup and keep React/Reagent behavior on the client, or run SSR in a JS environment.

## React 19 Notes

React 18+ roots batch updates. Reagent also batches ratom updates and flushes the ratom queue in a way intended to preserve responsiveness. Hook state follows React's batching behavior. If tests or UI code assume synchronous DOM updates, fix the timing assumption rather than forcing global synchronous rendering.
