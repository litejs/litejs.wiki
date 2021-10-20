
[LiteJS]: https://github.com/litejs/litejs
[UI-wiki]: https://github.com/litejs/ui/wiki
[Build]: https://github.com/litejs/cli/wiki/Build
[CLI]: https://github.com/litejs/cli
[npm]: https://docs.npmjs.com/getting-started/installing-node

This guide will show you how to build a simple app using [LiteJS][] from scratch.

1. [Installation](#1-installation).
2. [Create a new application](#2-create-a-new-application).
3. [Write a new UI component](#3-write-a-new-ui-component).
4. [Declare a new page](#4-declare-a-new-page).
   > At this point you will have a fully working single-page application with two pages,  
   > no compiler/transpiler/builder has been needed.
5. [Combine and minimize UI files](#5-combine-and-minimize-ui-files).


## 1. Installation

> Prerequisites: [Node.js](https://nodejs.org/), [Git](https://git-scm.com/), terminal.

Install [LiteJS command line tool][CLI] as a global package using [npm][] to get command line utility `lj`  
(or install as `devDependencies` and prefix all `lj` commands with `npx`).


```sh
npm install -g @litejs/cli
```

 - Run `lj` on your command line to find out more about commands.


## 2. Create a new application

```sh
lj init demo-project
```

This command will create a new directory `demo-project`
and set up a new LiteJS application inside of it using `default` template:

```
demo-project
├── server               // backend code
│   └── index.js
├── node_modules
│   └── litejs           // Only one production dependency
├── package.json
├── README.md
└── ui                   // ui code
    ├── app.css
    ├── app.js
    ├── dev.html
    └── view
        └── main.view
```

Start the server

```sh
cd demo-project
node server
```

Then, load http://localhost:8080/dev.html in a browser to see the result.

 - Hit Ctrl-C in your terminal to stop the server.


## 3. Write a new UI component

For quick start lets add components to `ui/view/main.view` file.  
Later it is easy to split components into separated files
and let LiteJS to load only files needed.

```diff
diff --git a/ui/view/main.view b/ui/view/main.view
index c12b21d..92bd722 100644
--- a/ui/view/main.view
+++ b/ui/view/main.view
@@ -1,4 +1,14 @@
 
+/  An end-of-line comment starts with a slash
+/ ╭─────────────────╼ plugin `el` declares a new reusable element tag
+/ │   ╭─────────────╼ custom element tag name for later use
+/╭┤ ╭─┴╮
+%el menu
+       nav.menu
+               ul
+                       li>a[href="#"] Home
+
 %view home #body
+       menu
        p Hello World
```

Now you have a reusable `menu` ready for every page.


## 4. Declare a new page

```diff
diff --git a/ui/view/main.view b/ui/view/main.view
index 92bd722..2f6d1e6 100644
--- a/ui/view/main.view
+++ b/ui/view/main.view
@@ -7,8 +7,18 @@
        nav.menu
                ul
                        li>a[href="#"] Home
+                       li>a[href="#about"] About
 
 %view home #body
        menu
        p Hello World
 
+/  ╭────────────────╼ plugin `view` declares a new routed view
+/  │     ╭──────────╼ route, this view is accessible from #about or `/about` url
+/  │     │     ╭────╼ parent view route where this view will be mounted
+/╭─┴╮ ╭──┴╮ ╭──┴╮
+%view about #body
+       menu
+       p About page
+
```


## 5. Combine and minimize UI files

To speed up your new UI even more,
use LiteJS [build tool][Build]
to minimize and combine `html`, `js` and `css` files.

```sh
lj build
```

 - default `build` conf was added to package.json by `lj init`

---

> Read more about writing [UI][UI-wiki] and [[backend|Server]].

