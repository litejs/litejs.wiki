

LiteJS follows a [Calendar Versioning](https://calver.org/) scheme
`YEAR.MONTH.PATCH[-rc.NUM]` (BREAKING.FEATURE.FIX).

This encourages to plan releases
so incompatible API changes are no more than once a year.

 - Version tags are prefixed with 'v' (e.g., `v20.2.0`),
   and the December version is designated as the Long Term Support (LTS) version (e.g., `20.12.55`).
 - Minor version 0 signifies a pre-release (e.g., `24.0.0-rc.1`),
   which can be published with the 'next' tag. `npm publish --tag next`


Util
----

LiteJS contains a small version comparator.

```javascript
var lj = require("litejs")
// versionMatch(actual, expected)
lj.versionMatch("1.0.2", "1.0.2")    // true
lj.versionMatch("1.0.2", "1.0.x")    // true
lj.versionMatch("1.0.2", "1.x.x")    // true
lj.versionMatch("1.0.2", ">1.0.2")   // false
lj.versionMatch("1.0.2", ">=1.0.2")  // true
lj.versionMatch("1.0.2", "<1.0.2")   // false
lj.versionMatch("1.0.2", "<=1.0.2")  // true
```

