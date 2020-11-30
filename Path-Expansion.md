


File and route paths are expanded.



Percent sign expansion
----------------------

Remove shortest match from last non-expanded token end
to next char after persent sign
and append remaining.

    `require="path/a.js,%.css"` == `require="path/a.js,path/a.css"`
    `@def settings %.view,%.css` == `@def settings settings.view,settings.css`



Plus sign expansion
-------------------

Append to last non-expanded token.

    `require="litejs,+/model,+-ui"` == `require="litejs,litejs/model,litejs-ui"`



