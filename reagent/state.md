# Reagent State

## Contents

- Ratoms
- Reactive deref tracking
- Derived state
- Cursors and wraps
- Batching and timing
- Controlled inputs

---

## Ratoms

`reagent.core/atom` behaves like an atom and participates in render tracking:

```cljs
(defonce app-state
  (r/atom {:count 0}))

(defn counter []
  [:button {:on-click #(swap! app-state update :count inc)}
   "Count: " (:count @app-state)])
```

Any component that dereferences a ratom during render is re-rendered when the ratom changes.

## Place Derefs Deliberately

Dereference ratoms in the smallest component that needs the value:

```cljs
(defn count-label []
  [:span (:count @app-state)])

(defn toolbar []
  [:header
   [count-label]
   [:button {:on-click #(swap! app-state update :count inc)} "Increment"]])
```

If a top-level component dereferences a huge app atom and passes all values down, more of the tree re-renders than necessary. Split components or use cursors/reactions for hot paths.

## Derived State

Use reactions or `track` for values derived from ratoms:

```cljs
(defn visible-items [state]
  (let [{:keys [items filter]} state]
    (filter #(matches? filter %) items)))

(def visible
  (r/reaction (visible-items @app-state)))

(defn item-list []
  [:ul
   (for [item @visible]
     ^{:key (:id item)}
     [:li (:label item)])])
```

`r/track` creates a cached reactive computation around a function:

```cljs
(defn visible-items* []
  (visible-items @app-state))

(defn item-list []
  (let [items (r/track visible-items*)]
    (fn []
      [:ul
       (for [item @items]
         ^{:key (:id item)}
         [:li (:label item)])])))
```

Use derived state when the computation is shared, expensive, or clarifies ownership. Do not introduce reactions for trivial one-off expressions.

## Cursors

Use cursors to focus on part of a larger atom while preserving updates to the source:

```cljs
(def profile (r/cursor app-state [:profile]))

(defn profile-form []
  [:input {:value (:name @profile)
           :on-change #(swap! profile assoc :name (.. % -target -value))}])
```

Use cursors sparingly. In many components, passing values plus event callbacks is clearer.

## `wrap`

`r/wrap` makes a local atom-like value that writes through a callback:

```cljs
(defn text-input [value on-change]
  (let [v (r/wrap value on-change)]
    [:input {:value @v
             :on-change #(reset! v (.. % -target -value))}]))
```

This is useful for reusable controls whose owner controls the actual state.

## Batching and Timing

Ratom changes are batched. The DOM is not guaranteed to reflect state immediately after `reset!` or `swap!`.

Use `r/next-tick` before the next render or `r/after-render` after a render when you truly need timing hooks:

```cljs
(swap! app-state assoc :open? true)
(r/after-render #(focus-first-input!))
```

Avoid reading DOM immediately after state changes in event handlers unless you know the update has flushed.

## React 18/19 Batching

With React 18/19 roots, React also batches updates. Reagent mitigates ratom latency by flushing its ratom queue through React's flush mechanism. Hook state and non-ratom React state still follow React's batching semantics.

## Controlled Inputs

Use `:value` with `:on-change` for controlled inputs:

```cljs
(defn name-field []
  [:input {:value (:name @app-state)
           :on-change #(swap! app-state assoc :name (.. % -target -value))}])
```

Reagent contains DOM input handling to preserve cursor position for ordinary browser inputs. For React Native or custom React input components, prefer uncontrolled inputs (`:default-value`) or library-specific callbacks if controlled values cause cursor jumps.

## Cleanup

Use `with-let` `finally`, lifecycle unmount methods, or hook cleanup for subscriptions, timers, and DOM listeners. Do not allocate intervals, listeners, or network subscriptions directly in a render body without cleanup.
