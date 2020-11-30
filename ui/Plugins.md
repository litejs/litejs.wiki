
## Built-in plugins

Plugins starts with `@` in template files.

 - **@child** - Content will be put there.
 - **@def [route,...] [route|file,...]** - Define routes and required files for them.
 - **@el [name]** - Create a new custom element.
 - **@view [route] [parent]** - Organize views into a hierarchy with built-in router.
    - Accepts Level 1 URI Templates [RFC 6570][].
    - Views starting with `#` are hidden without a route.

```css
@el menu
	ul
		@el row
			li.my-row
				i.icon
				b
					@child
		row.first
			a[href="#home"] Home
		row.last
			a[href="#page/about"] About
	hr

@el footer
	.footer
		hr
		i Bye

@view home #body
	menu
	h1 Home
	footer

@view page/{pageName} #body
	menu
	h1 Welcome to {route.pageName} page!
	section Hello World!
	footer
```

[See it in action](https://cdn.rawgit.com/litejs/litejs/master/test/ui/example2.html)


