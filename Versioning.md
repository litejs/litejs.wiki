


LiteJS uses [Calendar Versioning](https://calver.org/) scheme
<abbr title="BREAKING.FEATURE.FIX">YEAR.MONTH.PATCH</abbr>[-rc.NUM].

This encourages to plan releases
so incompatible API changes are no more than once a year.

 - Version tags are prefixed with `v`. `git tag v20.2.0`
 - Last month version from every year will be Long Term Support (LTS) version. `20.12.55`
 - Minor version 0 is a pre-release. `20.0.0-rc.1`
 - Pre-release can be published with tag. `npm publish --tag next`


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

