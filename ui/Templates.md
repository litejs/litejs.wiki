
Most template engines translates its own custom syntax to HTML string
and then let browsers to parse HTML into a DOM.


    HTML is a markup language for building DOM tree from a string.


LiteJS have a DOM-aware template engine,
that bypasses HTML string part
and turns templates directly to DOM nodes.

Declare elements and attributes with clear, well-indented CSS selectors.


```css
a#123.link.bold[href="#A"] My link
ul
	li Item A
	li Item B
.footer>button:disabled[title=go] Click
```

becomes

```html
<a id="123" class="link bold" href="#A">My link</a>
<ul>
	<li>Item A</li>
	<li>Item B</li>
</ul>
<div class="footer">
	<button disabled="disabled" title="go">Click</button>
</div>
```

 - [Type selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/Type_selectors),
   [class selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/Class_selectors),
   [ID selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/ID_selectors),
   [attribute selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/Attribute_selectors), and
   [pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)
   are supported.
   [Child combinators](https://developer.mozilla.org/en-US/docs/Web/CSS/Child_selectors)
   can be used and you can leave off the tag to get a div.

