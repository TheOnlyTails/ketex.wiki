## Creating a basic regex
To create a basic regex, you have 3 options: `regex`, `regexAsString`, and `buildRegex`.

- [`regex`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/regex.html) is the default option, returning a basic [`Regex`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.text/-regex/) object to use with the Kotlin standard library extensions or the JDK methods.
- [`regexAsString`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/regex-as-string.html) returns the raw regex string, which can then be used as you wish.
- [`buildRegex`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/build-regex.html) returns an object of the internal [`KetexBuilder`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/-ketex-builder/index.html) type, which is not recommended, but possible if you wish.

Examples:
```kt
regex {
  +'A'
} // returns Regex

regexAsString {
  +'A'
} // returns String - "A"

buildRegex {
  +'A'
} // returns KetexBuilder
```