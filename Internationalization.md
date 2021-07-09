
LiteJS provides the standard i18n features such as
translations,
plurals,
date and number format.

 - [Number extension](#numbers) starts with `#` or `+`
 - Plural extension starts with `*`
 - Date extension starts with `@`
 - Pick extension starts with `?`

```javascript
i18n.add("pl", {
// Define time formats in `@` map
"@": {
	LT:    "HH:mm",       // Local Time
	LD:    "dd.MM.y"      // Local Date
},
// Define custom number formats in `#` map
"#": {
	// format;NaN;negFormat;0;Infinity;-Infinity;roundPoint
	temp: "+1°C;-;-#°C",
	money: " $# ###,05 ;;($# ###,05)"
},
// Define pluralized words in `*` map
"*": {
	// Plural forms https://www.gnu.org/software/gettext/manual/html_node/Plural-forms.html
	"": "n==0||n==1?n:n%10>=2&&n%10<=4&&(n%100<10||n%100>=20)?2:3",
	"file": "zero plików;1 plik;# pliki;# plików"
},
// Define select list in `?` map
"?": {
	They: "They;male=He;female=She"
},
// Other translations
"file-temp-list": "- {fileCount;*file} {inTemp;#temp} {price;#money}"
})

// Use extensions in fext format

i18n("file-temp-price-list", {inTemp: 12.3, fileCount: 5, price: 1234.34})
// "- 5 plików +12°C  $1 234,35 "

// Use extensions directly

i18n.pick("male", "?They")       // "He"
i18n.plural(1, "file")           // "1 plik")
i18n.plural(2, "file")           // "2 pliki")
i18n.plural(5, "file")           // "5 plików")
i18n.number( 12.3, "#temp")      // "+12°C"
i18n.number(-12.3, "#temp")      // "-12°C"
i18n.number( 1234.34, "#money")  // " $1 234,35 "
i18n.number(-1234.34, "#money")  // "($1 234,35)"

// Fractions
i18n.number(.70, "#.25")   // ".75"
i18n.number(.70, "#/4")    // "¾"
i18n.number(.70, "0/4")    // "0¾"
i18n.number(.80, "#/4")    // "¾"
i18n.number(1.8,  "#/5")   // "1⅘"
```

## Numbers

Number format pattern:

 - must always contain a number to specify rounding  
   Correct: `#.1`, `#.05` Invalid: `#.0`, `#.##`
 - defines a decimal separator with last and once occurring `[.,]`  
   Eg. `#.01`, `0,01`
 - defines a thousands separator with `[ .,_·]`  
   Eg. `#,###.01`, `#,###_##'##1.`
 - is split by `;` to specify optional options
   `pattern;nan;negPattern;zero;Infinity;-Infinity;roundPoint`  
    - nan defaults to `-`  
      Example `#.05;𝄪`
    - negPattern defaults to `-pattern` and single `#` represents default pattern  
      Example `#,###.05 ;;(#)`
    - roundPoint can be a number from 0 to 1
      `0 = Math.floor`, `1 = Math.ceil`

See [tests](../blob/main/test/i18n-number.js) for more examples.

