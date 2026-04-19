# Reagent Components

## Contents

- Hiccup syntax
- Form-1 components
- Form-2 components
- `with-let`
- Form-3 / `create-class`
- Fragments and keys

---

## Hiccup Basics

DOM elements are vectors:

```cljs
[:div {:class ["panel" (when active? "is-active")]
       :style {:color "red"}}
 "Hello "
 [:strong "world"]]
```

The first item is the tag. A following map is props/attributes. Children follow. CSS id/class shorthand works on keywords:

```cljs
[:section#profile.card.primary "Profile"]
```

Use `:class` collections for conditional classes. Nil values are removed:

```cljs
[:button {:class ["button" (when selected? "selected")]} "Save"]
```

Multiple siblings need a parent or a fragment:

```cljs
[:<>
 [:dt "Name"]
 [:dd name]]
```

## Form-1: Pure Render Function

Use Form-1 for ordinary components:

```cljs
(defn user-row [{:keys [id name email]}]
  [:tr
   [:td id]
   [:td name]
   [:td email]])
```

Call Reagent components in square brackets:

```cljs
(defn users-table [users]
  [:table
   [:tbody
    (for [user users]
      ^{:key (:id user)}
      [user-row user])]])
```

Do not call components as plain functions inside Hiccup unless you intentionally want to inline their return value and skip component identity.

## Form-2: Per-Instance Setup

Use Form-2 when each component instance needs setup or local state:

```cljs
(defn timer []
  (let [seconds (r/atom 0)
        id (js/setInterval #(swap! seconds inc) 1000)]
    (fn []
      [:div "Seconds: " @seconds])))
```

Repeat arguments in the inner render function:

```cljs
(defn editable-label [initial-value on-save]
  (let [draft (r/atom initial-value)]
    (fn [initial-value on-save]
      [:input {:value @draft
               :on-change #(reset! draft (.. % -target -value))
               :on-blur #(on-save @draft)}])))
```

The outer function runs once per component instance. The inner function renders repeatedly with current arguments. If the inner function closes over outer arguments, it may render stale values.

## Prefer `with-let` for Simple Local State

`r/with-let` creates bindings once per component instance and supports cleanup:

```cljs
(defn pointer-position []
  (r/with-let [pos (r/atom nil)
               handler #(reset! pos [(.-clientX %) (.-clientY %)])
               _ (.addEventListener js/window "pointermove" handler)]
    [:pre (pr-str @pos)]
    (finally
      (.removeEventListener js/window "pointermove" handler))))
```

Use `with-let` to avoid unnecessary Form-2 wrappers when setup fits inside one component body.

## Form-3: `create-class`

Use `r/create-class` for lifecycle methods, DOM integration, error boundaries, or custom React class behavior:

```cljs
(defn canvas-chart [data]
  (r/create-class
   {:display-name "canvas-chart"

    :component-did-mount
    (fn [this]
      (draw! (r/dom-node this) data))

    :component-did-update
    (fn [this old-argv]
      (let [[_ old-data] old-argv
            [_ new-data] (r/argv this)]
        (when (not= old-data new-data)
          (draw! (r/dom-node this) new-data))))

    :reagent-render
    (fn [data]
      [:canvas {:width 600 :height 300}])}))
```

Use `:reagent-render`, not `:render`, unless you are intentionally writing a raw React render method that receives `this`.

Always include `:display-name` for diagnostics.

## Props, Children, and Args

Reagent function arguments are not JSX props by default. If the first argument is a map, Reagent uses it as React props and the remaining arguments as children on the underlying React component. For Reagent code, treat component arguments as normal function arguments. For React interop, read [interop.md](interop.md).

## Keys

Every element emitted from a sequence needs a stable key:

```cljs
(for [{:keys [id] :as item} items]
  ^{:key id}
  [item-card item])
```

You can also put `:key` in props where appropriate:

```cljs
[:li {:key id} label]
```

Prefer domain IDs. Avoid array indexes when the collection can be reordered, inserted into, or filtered.
