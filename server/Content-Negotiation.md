
[content negotiation]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Content_negotiation
[RFC 4647]: http://tools.ietf.org/html/rfc4647
[RFC 8187]: http://tools.ietf.org/html/rfc8187

Choose the best-suited content to the client
using provided HTTP [content negotiation][] headers.

> HTTP/1.1 defines
> [Accept](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept-Language),
> [Accept-Charset](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept-Charset),
> [Accept-Encoding](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept-Encoding) and
> [Accept-Language](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept-Language)


Features packed in 1KB:

 - Accept [quality value](https://developer.mozilla.org/en-US/docs/Glossary/Quality_values)
 - Capture and decode parameters, eg. `text/html; charset=UTF-8`
 - Decode [RFC 8187][] extended notation, eg. `text/html; title*=utf-8'en'%C2%A3%20rates`

> Although [accept.js](https://github.com/litejs/litejs/blob/main/accept.js)
> is bundled into LiteJS package,
> it does not have any dependencies and
> it can be used as stand-alone even in a browser.


Api
---

accept(availableTypes[, priorityRule]) -> function

 - **availableTypes** can be:
    - a string with all types and parameters combined `"text/html, */json;space="`
    - an array of strings `["text/html", "*/json;space="]`
    - an object `{"text/html": {myVar:1}, "*/json;space=": {myVar:2}}`  
      > Value is accessible from `result.o`
 - **priorityRule** - an optional string to define a behavior with equal quality weights.
    - by default the first match is returned
    - `"||m.q===l.q"` - return last match
    - `"||m.q===l.q&&l.match.length<m.match.length"` - return longest match
    - `"||m.q===l.q&&l.match>m.match"` - use alphabetical order


Usage
-----

```javascript
var accept = require("litejs/accept").accept
, negotiateAccept = accept({
    '*/json': JSON.stringify,
    // Define optional parameters with default values
    'text/csv;header=absent;br="\r\n"': function(str) {/* decode csv */}
})
// Use `*` to capture all other languages
, negotiateLanguage = accept("en,de,de-CH,*")
```


### Negotiaton function will return always an object

```javascript
negotiateAccept("text/plain")
// {q:null}

negotiateAccept("text/plain, */*")
// {rule:"*/json",match:"*/*",subtype:"json",suffix:"",q:1}

negotiateAccept("text/csv, application/json;q=0.8")
// {rule:"text/csv",match:"text/csv",type:"text",subtype:"csv",suffix:"",q:1,header:"",br:"\r\n"}

negotiateAccept('text/csv;header=present;br=%0A, application/json;q=0.8')
// {rule:"text/csv",match:"text/csv",type:"text",subtype:"csv",suffix:"",q:1,header:"present",br:"\n"}

negotiateLanguage("en; q=0.5; de")
// {rule:"en",match:"en",q:0.5}

negotiateLanguage("et, *;q=0.1")
// {rule:"*",match:"et",q:1}
```

### Usage with server

```javascript
server.on("request", function(req, res) {
    // Reuse previously defined `negotiateAccept`
    var type = negotiateAccept(req.headers.accept)
    , lang = negotiateLanguage(req.headers['accept-language'])

    if (!type.match) {
        res.statusCode = 406
	res.end("Not Acceptable")
        return
    }

    // Use the Vary header so that caches can work optimally
    res.setHeader("Vary", "Accept, Accept-Language")

    // Respond in english when matching language not found
    if (lang.rule === "*") lang.match = "en"

    // type.o is our provided object - stringify function in this case
    res.end(type.o(i18n("Hello world", lang.match)))
})
```

See [tests](../blob/main/test/accept.js) for more examples.

