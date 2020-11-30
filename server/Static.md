

Serve static files

Api
---

app.static(root, [options]) -> function

 - **options** can be:
    - index: set `false` to disable
    - maxAge: default cache time
    - cacheControl: optional object to change cache time for specific file

Example
-------

```javascript
var litejs = require("litejs")
, app = litejs.app()

app
.get(app.static("./public" /*, {
    // default options
    index: "index.html",
    maxAge: 31536000, // One year
    cacheControl: {
        "cache.manifest": 0,
        "worker.js": 0
    }
} */ ))
```

