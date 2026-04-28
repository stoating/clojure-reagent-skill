# Reagent Anti-Patterns

## Dependency and Setup

### Mixing React Providers

Do not mix npm React and cljsjs React in the same build unless the project already has a deliberate compatibility setup. Prefer npm React for modern shadow-cljs projects.

### Recreating Roots on Hot Reload

Avoid creating a new React root on every reload:

```cljs
;; Bad
(defn render! []
  (let [root (rdomc/create-root (.getElementById js/document "app"))]
    (rdomc/render root [app])))
```

Use `defonce`:

```cljs
(defonce root
  (rdomc/create-root (.getElementById js/document "app")))

(defn render! []
  (rdomc/render root [app]))
```

## Components

### Calling Components as Plain Functions

```cljs
;; Bad: loses component identity
(defn app []
  [:div (user-card user)])

;; Good
(defn app []
  [:div [user-card user]])
```

Only call a component function directly when you intentionally want plain Hiccup expansion.

### Stale Form-2 Arguments

```cljs
;; Bad: inner render closes over initial value
(defn label [value]
  (let [seen (r/atom false)]
    (fn []
      [:span value])))
```

Repeat arguments in the inner render:

```cljs
(defn label [value]
  (let [seen (r/atom false)]
    (fn [value]
      [:span value])))
```

### Using `:render` in `create-class`

Use `:reagent-render` for Reagent arguments and Hiccup:

```cljs
(r/create-class
 {:display-name "chart"
  :reagent-render (fn [data] [:canvas])})
```

`:render` is raw React class rendering and receives `this`.

### Missing Keys in Sequences

```cljs
;; Bad
(for [item items]
  [item-row item])
```

```cljs
;; Good
(for [item items]
  ^{:key (:id item)}
  [item-row item])
```

## State

### Dereferencing App State Too High

Do not dereference a broad app atom in the root just to pass many values down. Dereference in the component that needs the value, or pass focused values and callbacks intentionally.

### Side Effects in Render

Avoid timers, subscriptions, DOM writes, network calls, or random ID generation in render. Use event handlers, `with-let` cleanup, lifecycle methods, hooks, or app effects.

### Assuming DOM Updates Are Immediate

Ratom changes are batched. Do not mutate a ratom and immediately inspect DOM expecting it to be current. Use `r/after-render`, test helpers, or React testing utilities.

## Interop

### Returning Hiccup to Raw React Callbacks

If a React library calls a render prop/function-as-child, return a React element:

```cljs
(fn [props]
  (r/as-element [child (js->clj props :keywordize-keys true)]))
```

### Passing Reagent Components to React Without `reactify-component`

When a React library expects a component class/function as a prop, wrap Reagent components with `r/reactify-component` and make them accept a props map.

### Using Hooks in Class-Wrapped Components

Hooks need function components. Use `r/defc`, `:f>`, raw React function components, or a compiler with `:function-components true`.

### Calling `defc` Components as Plain Functions

`r/defc` creates a React function component wrapper. Use it in Hiccup:

```cljs
[my-defc-component arg]
```

Do not treat it as a normal helper function in render logic. Extract pure helper functions separately when you need ordinary function calls.

## Performance

### Converting Large Data on Every Render

Avoid repeated `clj->js` on large props in hot render paths. Convert at boundaries, memoize, or write a small wrapper that owns the conversion.

### Overusing Form-3

Most components should be Form-1, `with-let`, or Form-2. Reach for `create-class` only for lifecycle methods, error boundaries, DOM integration, or explicit React class behavior.
