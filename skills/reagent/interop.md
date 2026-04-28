# React Interop

## Contents

- `:>` and `adapt-react-class`
- `create-element` and `as-element`
- `reactify-component`
- Props and children
- Function-as-child components
- JavaScript data conversion

---

## Native React Components in Hiccup

Use `:>` for React components from npm libraries:

```cljs
(ns app.ui
  (:require ["@mui/material/Button" :default Button]))

(defn save-button []
  [:> Button {:variant "contained"
              :on-click save!}
   "Save"])
```

`:>` adapts the native React component and converts the ClojureScript props map to a JS object.

The longer form is `r/adapt-react-class`:

```cljs
[(r/adapt-react-class Button) {:variant "contained"} "Save"]
```

Prefer `:>` for direct use in Hiccup.

## React Elements and Hiccup

`r/create-element` calls React's `createElement` directly:

```cljs
(r/create-element "div" #js {:className "box"} "Hello")
```

`r/as-element` converts Reagent Hiccup into a React element:

```cljs
(r/as-element [:strong "Hello"])
```

Use `as-element` when a React callback or prop expects a React element, not Hiccup data.

## Reagent Components as React Components

Use `r/reactify-component` when a React API expects a component class/function:

```cljs
(defn user-card [{:keys [name]}]
  [:article.card name])

(def ReactUserCard
  (r/reactify-component user-card))
```

The Reagent component should accept a single props map when passed through `reactify-component`.

`adapt-react-class` and `reactify-component` are not symmetric: `adapt-react-class` lets Reagent use React components; `reactify-component` lets React use Reagent components.

## Function-as-Child Components

Some React libraries expect a child function that returns React elements:

```cljs
[:> AutoSizer {}
 (fn [dims]
   (let [{:strs [height width]} (js->clj dims)]
     (r/as-element [virtual-list {:height height :width width}])))]
```

Return React elements from the child function with `r/as-element`. Do not return raw Hiccup unless the library specifically calls back into Reagent.

## Props and Children

In Reagent components, arguments are ordinary function parameters:

```cljs
(defn panel [title body]
  [:section
   [:h2 title]
   body])
```

In React components used with `:>`, the first map becomes JS props and following forms become React children:

```cljs
[:> Dialog {:open true :on-close close!}
 [:> DialogTitle "Settings"]
 [settings-form]]
```

To inspect props/children of the current Reagent component for interop, use `r/current-component`, `r/props`, and `r/children` at the top of the component function, not inside event handlers or lazy sequence bodies.

## JavaScript Data Conversion

Reagent converts prop maps for native elements and `:>` components. Nested values are usually converted enough for ordinary React props, but some libraries expect exact JS objects, arrays, class instances, refs, or functions. In those cases, build the exact JS value:

```cljs
[:> Chart {:options #js {:responsive true}
           :series (clj->js series)}]
```

Avoid repeated `clj->js` of large data in render paths. Precompute, memoize, or pass ClojureScript data through a small wrapper component when possible.

## Refs

Use React refs for React libraries that require them:

```cljs
(defn focused-input []
  (r/with-let [ref (react/createRef)]
    [:input {:ref ref
             :on-key-down #(when (= "Enter" (.-key %))
                             (.focus (.-current ref)))}]))
```

For Reagent class components, `r/dom-node` is often simpler inside lifecycle methods.
