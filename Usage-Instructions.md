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

## Tokens
Tokens are a special concept used internally by Ketex to represent text fragments.

They can represent:
- [`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/)
- [`Char`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-char/)
- [`CharRange`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.ranges/-char-range/) (uses a [set](#sets))
- [`KetexGroup`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/-ketex-group/index.html) (implements `KetexToken` internally, no need for any conversion)
- [`KetexSet`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/-ketex-set/index.html) (implements `KetexToken` internally, no need for any conversion)

Some features of the DSL automatically convert those types into the [`KetexToken`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/-ketex-token/index.html) type.

However, some features (such as [Quantifiers](#quantifiers)) require you to explicitly convert said types into tokens, which can be done with the [`token`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/token.html) extension property.

```kt
regex {
  +('A'.token count 5) // here, we use `token` to convert the Char into a token, and add a quantifier to it.
}
```

To create custom, more complex tokens, you can use the `KetexToken` interface (though it's very rarely needed):
```kt
regex {
  +(KetexToken {
    if (Random().nextBoolean()) "true" else "false"
  })
}
```

## Sets
Sets are character classes which will match any characters inside them.

To create a set, use the [`set`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/set.html) function:
```kt
regex {
  +set {
    +"a"
    +"1"
  } // turns into "[a1]", will match either 'a' or '1'
}
```

You can add all types of [tokens](#tokens) to sets (including sets themselves).

You can invert sets (`[^abcd]`) using the [`not`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/-ketex-set/index.html#1346728423%2FFunctions%2F769193423) operator (`!`).

```kt
regex {
  +!set {
    +"abcd"
  } // turns into `[^abcd]`
}
```

Or intersect them with the infix [`intersect`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/-ketex-set/index.html#-16721898%2FFunctions%2F769193423) function, which acts the same as a boolean `&&` operator.

```kt
regex {
  // turns into `[a-z&&[^g]]`
  // will match any character from 'a' to 'z' except 'g'
  +(set {
    +"a-z"
  } intersect !set { +'g' }) 
}
```
