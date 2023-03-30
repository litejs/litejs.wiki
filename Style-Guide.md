
[SUIT CSS]: https://github.com/suitcss/suit/blob/master/doc/naming-conventions.md


    "Arguments over style are pointless.
    There should be a style guide, and you should follow it."
    -- Rebecca Murphey "Idiomatic JavaScript" 2012

    "All code in any code-base should look like a single person typed it,
    no matter how many people contributed."
    -- Rick Waldron "Idiomatic JavaScript" 2011

    "A style guide is about consistency.
    Consistency with this style guide is important.
    Consistency within a project is more important.
    Consistency within one module or function is the most important."
    -- Guido van Rossum "PEP 8 – Style Guide for Python Code" 2001


General Style Guide
-------------------

 - Indent the start of the line with tabs, line up text within a line with spaces.
   <a name="ref-1" href="#note-1"><sup>[1]</sup></a>
 - Use no more than 5 levels of indentation.
   If you need more you should fix your code.
 - Limit lines to 80 characters.
   Break longer statements into sensible chunks,
   unless exceeding 80 columns significantly increases readability
   and does not hide information.  
   However, never break user-visible strings such as `printk` messages,
   because that breaks the ability to grep for them.
 - Use double quotes, unless there are less escaping with single quotes.
 - Use UNIX-style newlines `\n`,
   and a newline character as the last character of a file.
 - Do not include trailing whitespace on any lines.
   Do not indent empty lines.
 - Do not use spaces in file and directory names.
   Consider substituting a hyphen `-` where you would normally use spaces.
 - Split code into as many small files as makes sense.  
   Merge distinct components into a single or a couple of files in a [build](https://github.com/litejs/cli/wiki/build) step.


JavaScript Style Guide
----------------------

 - Use comma first style of variable declaration,
   uninitialized variables at the beginning on one line.
 - Use a leading dot when making long method chains.
 - Do not add semicolons at the end of each line.  
   A semicolon is a statement separator, not a statement terminator,
   use it before `[`, `{` or `/` at the beginning of the line.
 - Do not use `that` to refer to an outer `this`.  
   Use the name of the constructor instead (with the first char lowercased).
 - Curly braces belong on the same line as the thing that necessitates them.
 - One space before `{`, after `;` in for loops, around binary operators `1 + 2`.
 - No space between unary operator and variable `i++`.
 - Indent the `switch` and its subordinate `case` at the same level
   instead of double-indenting the `case` statements.
 - Use `lowerCamelCase` for method and variable names.
 - Use `UpperCamelCase` for constructor names.
 - Use `CAPITAL_SNAKE_CASE` for symbolic constants.
 - Private methods and properties begin with an underscore `_`.

```javascript
var foo, bar
, MAX_AGE = 120
, baz = "baz"
, quux = 123

function Person(name, sex) {
    var person = this
    person.name = name
    for (var i = 100; --i; ) {
        person.sing(i + " bottles of beer on the wall")
    }
    switch (sex) {
    case "male":
        person.wear("bow tie")
        break
    case "female":
        person.do("makeup")
        break
    default:
        person
        .be("confused")
        .do("makeup")
    }
    ;["healthy", "pretty", "wise"].map(person._setFlags, person)
}
Person.prototype._setFlags = function(flag) {
    this[flag] = true
}
```

 - Pass the scope rather than binding where possible.
 - Accept an optional scope argument in functions that accept a callback.
 - Prefer function declarations to function expressions.  
   Named function declarations are easier to identify in call stacks
   and the whole function is hoisted.
   (Only the reference of a function expression is hoisted)

```javascript
// Bad
var a = function() {}

// Good
function a() {}
```


CSS Style Guide
---------------

 - One selector per line, one rule per line.  
   Large blocks of single declarations can use a single-line format.
 - Related values and vendor-prefixed properties can be aligned with spaces.
 - Arrange comma-separated values across multiple lines.
 - One space before `{` and after `:`.
 - Opening brace `{` on the same line as the last selector.
 - Closing brace `}` on its own line at same indentation level as the selector.
 - A trailing semi-colon `;` after each declaration.
 - Use [SUIT CSS][] naming conventions.  
   Syntax: `[<namespace>-]<ComponentName>[-descendentName][--modifierName]`
 - `.is-` prefixed global modifiers should have a style only when combined with a component.  
   E.g. `.is-error` alone has no style, `.Btn.is-error` has one style, and `.Message.is-error` has a different style.
 - Use different classes for UI structure, skin, and function.  
   No `.js-` prefixed classes in CSS files, these are used for functionality in JavaScript files.
 - Use shorthand properties where possible.
 - Do not use ID selectors.
 - Use class names that are as short as possible but as long as necessary.  
   E.g. `.nav` not `.navigation`.
 - No preprocessor.
   <a name="ref-2" href="#note-2"><sup>[2]</sup></a>
 - No Media Queries.
   Environment classes set by JavaScript are simpler.


```css
/* icon.css */
.Icon {
    width:  16px;
    height: 16px;
    background-image: url(sprite.png);
    box-shadow:
        1px 1px 1px #000,
        2px 2px 1px 1px #ccc inset;

    -webkit-transition: all 4s ease;
       -moz-transition: all 4s ease;
        -ms-transition: all 4s ease;
         -o-transition: all 4s ease;
            transition: all 4s ease;
}

.Icon--person   { background-position: -16px   0  ; }
.Icon--files    { background-position:   0   -16px; }
.Icon--settings { background-position: -16px -16px; }
```


Commit Message Guide
--------------------

```md
scope: Capitalized summary up to 50 chars

More detailed explanation after a blank line.
Explain why you made the changes, what changed are in the diff.
Wrap it to about 72 characters or so.

 - Use the imperative, present tense: `Add`, not `Adding` or `Added`.
 - Specify the type of commit with a common verb in the subject.  
   Add, Document, Fix, Polish, Refactor, Remove, Update, Test, and so on.
 - Use optional `scope` to narrow down the working area.  
   build, ci, docs, style, test, ui/form
 - Start the subject with `! ` to mark breaking changes:  
   ! Rewrite public api  
   ! ui: Use localStorage for session id  
   ! ui/sync: Replace http api with websocket
 - Do not end the subject line with a period.
 - Lists can be used for more than a one item.
 - Put issue tracker references to the bottom of the body.

BREAKING:
 - List all breaking changes in the commit.
 - Replace `@` with `%` for plugins.

Fix: #123
Resolve: #124
Signed-off-by: Alice <alice@example.com>
Reviewed-by: Bob <bob@example.com>
See-also: fe3187489d69 (Subject of related commit)
See-also: litejs/ui#1
```


Workflow
--------

 - Rebase before pushing.
 - One commit should do just one thing.  
   With a small bugfix and a refactor in one commit
   you lose the refactor in case of revert the bugfix.
 - Commit often, perfect later, publish once.
 - Use the same name and email address for all commits.
 - Do not change published history.
 - Whenever you fix a bug, write a regression test.
   A bug fixed without a regression test is almost certainly going to break again in the future.


Semantic line breaks
--------------------

    ### Hints for Preparing Documents
    
    Most documents go through several versions
    (always more than you expected) before they are finally finished.
    Accordingly, you should do whatever possible
    to make the job of changing them easy.

    First, when you do the purely mechanical operations of typing,
    type so subsequent editing will be easy.
    Start each sentence on a new line.
    Make lines short, and break lines at natural places,
    such as after commas and semicolons, rather than randomly.
    Since most people change documents by rewriting phrases and adding,
    deleting and rearranging sentences,
    these precautions simplify any editing you have to do later.
    
    -- Brian W. Kernighan "UNIX for Beginners" 1974


Tags
----

Certain tags are used in comments to assist in indexing common issues:

 - TODO    to indicate planned enhancements.
 - FIXME   to mark potential problematic code that requires special
           attention and/or review.
 - BUG     for founded bugs.
 - THANKS  for the acknowledgments.

There is a risk that tags accumulate over time; it is advisable to
include the date and the tag owner in the comment to ease tracking.

```
// TODO:2008-12-06:johnc: Add support for negative offsets.
// While it is unlikely that we get a negative offset,
// it can occur if the garbage collector runs out of space.
// THANKS: Ralf Holly - TODO or not TODO [http://www.approxion.com/?p=39]
```


Logging
-------

Please clean up logs when they are no longer helpful.
In particular, logging the same object over and over again is not helpful.
Logs should report what's happening
so that it's easier to track down where a fault occurs.

---

> <a name="note-1" href="#ref-1"><sup>[1]</sup> ↵</a> Tabs let everyone pick how wide indentation level they need. I use tab-width 8. [[Link]][link1]  
> <a name="note-2" href="#ref-2"><sup>[2]</sup> ↵</a> Final CSS size and performance is more important than small and cool source files.

[link1]: https://www.reddit.com/r/javascript/comments/c8drjo/nobody_talks_about_the_real_reason_to_use_tabs/

