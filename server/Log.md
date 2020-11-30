
A tiny logging utility

Enable [Node.js](https://nodejs.org/) core debug log using the `NODE_DEBUG`
and the non-core debug log with the `DEBUG` environment variable.

```sh
$ NODE_DEBUG=fs,http,net,tls,module,timers DEBUG=http:*,rule:a node server
```

Usage
-----

```javascript
var log = require("litejs").log
// or use as standalone `var log = require("litejs/log")`


// optionaly define new log levels,
// defaults are `{"error":0, "warn":1, "info":2, "debug":3}`
log.levels = {
	"emerg":  0, // Emergency
	"alert":  1, // Alerts
	"crit":   2, // Critical
	"err":    3, // Errors
	"warn":   4, // Warnings
	"notice": 5, // Notification
	"info":   6, // Information
	"debug":  7  // Debug
}

// set desired log level, default is 2
log.level(0)

// enable debug by filter
log.debug("http:*,rule:a")
// require("litejs") will run `log.debug(process.env.DEBUG)` internaly

// create your named logger
var ruleLog = log("rule:a")

// start logging
ruleLog("This is a debug info")
ruleLog.debug("also debug info")
ruleLog.info("loaded")
ruleLog.error("Something went wrong")

// later enable debug level for specific namespace
log("rule:a", true)
// or disable
log("rule:a", false)
```



