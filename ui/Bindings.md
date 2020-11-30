
## Built-in bindings

Bindings starts with `&` in template files after declaring selector.
Bindings are piece of JavaScript that will be run on rendering.
Bindings ties together UI and Model.


 - **&class: [name], [force]** - Add a class to element.
 - **&txt: [content]** - Add plain text to element.


```css
a[href="#x"]
    &class: "is-selected", Math.random() > .5
    // :: is for one-time binding
    &txt:: this.href
```

