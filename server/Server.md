
The `app` denotes the LiteJS backend application.


```javascript
var litejs = require("litejs")
, app = litejs.app(/* options */)

app
.use(
	app.initRequest,
	app.static("./ui")
)
.get("/hello", function(req, res, next) {
	res.end("Hello world!")
})
.listen()
```

## Build in middlewares

 - **app.initRequest** - extends req and res with helper methods
 - **[[app.static(root)|Static]]** - returns static file server middleware


## Request

 - **req.content(next)** - read request body
 - **req.cookie(name)** - read client provided cookie by name
 - **req.date** - request time
 - **req.ip** - client ip
 - **req.originalUrl** - unchanged req.url


## Response

 - **res.cookie(name, value, [options])** - set cookie
 - **res.link(url, rel)** - set `Link` header
 - **res.send(body)**
 - **res.sendFile(path)**
 - **res.sendStatus(code)**


## Options

```javascript
var defaultOptions = {
	maxURILength: 2000,
	maxBodySize:  1e6,
	memBodySize:  1e6,
	maxFields:    1000,
	maxFiles:     1000,
	maxFieldSize: 1000,
	maxFileSize:  Infinity,
	negotiateAccept: accept([
		'application/json;space=',
		'text/csv;headers=no;delimiter=",";NULL=;br="\r\n"',
		'application/sql;NULL=NULL;table=table;fields='
	]),
	negotiateContent: accept({
		'application/json': function(str) {
			return JSON.parse(str || "{}")
		},
		'application/x-www-form-urlencoded': function(str) {
			return qs.parse(str)
		},
		'multipart/form-data;boundary=': function(str) {
			throw "Not Implemented"
		}
	}),
	errors: {
		"URIError": { code: 400 }
	}
}
```



