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

### Built-in tokens
Some tokens are built into Ketex, and have special meanings inside regexes (AKA meta-sequences).

| Property name | Token | Description |
|:-------------:|:-----:|:-------|
| [`any`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/any.html) | `.` | any character - `[^\n\r]` |
| [`newline`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/newline.html) | `\n` | newline character |
| [`carriageReturn`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/carriage-return.html) | `\r` | carriage return character |
| [`tab`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/tab.html) | `\t` | tab character |
| [`word`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/word.html) | `\w` | word character - `[a-zA-Z0-9_]` |
| [`digit`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/digit.html) | `\d` | digit - `[0-9]` |
| [`whitespace`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/whitespace.html) | `\s` | whitespace character |
| [`unicodeNewlines`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/unicode-newlines.html) | `\R` | unicode newline character |
| [`verticalWhitespace`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/vertical-whitespace.html) | `\v` | vertical whitespace character |
| [`horizontalWhitespace`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/horizontal-whitespace.html) | `\h` | horizontal whitespace character (spaces, tabs, etc) |
| [`index`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/index.html) | `\#` | reference another matching group by its index |
| [`category`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/category.html) | `\p{Property}` | a character in the given script or with the given property |

If a token begins with `\` followed by a single character, it can be inverted using the `!` operator.
For example, `!word` would be equivalent to `\W` (any character that does not match `\w`).

```kt
regex {
  +word // \w
  +!word // \W
  +digit // \d
  +any // .
  +index(1) // \1
}
```

_note: `category` doesn't work 100% correctly yet, it needs more work._

## Groups
Groups let you isolate part of the full match for later referencing or assert the presence of a match without capturing it.

There are 3 major group types: 
- capture groups (default)
- non-capture groups
- positive/negative lookahead/behind

To create a group, use the [`group`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/group.html) function.
The type can be set using the `type` parameter (the types can be found in the [`KetexGroupType`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/-ketex-group/-ketex-group-type/index.html) enum).

### Capture Groups
Capture groups isolate a part of the match, and allow you to reference it later on, while still being included in the capture.

You can either reference the group by its ID (start at 1), or by its name (if its named).

```kt
regex {
  +group { // declare a group matching a single character
    +any
  }
  +index(1) // reference the group and find another match equal to the text matched by group 1
}
```

To name a group, use the optional `name` parameter in the `group` function.
Trying to name any other type of group will ignore the name and print an error.

```kt
regex {
  +group(name = "anychar") { // will match any single character
    +any
  }
  +name("anychar") // will match text identical to the one matched in `anychar`
}
```

### Non-capture Groups
Non-capture groups work the same as capture groups, but aren't assigned an ID and cannot be named.

They can be created by passing `KetexGroupType.NonCapture` to `type` in `group`.

```kt
regex {
  +"A"
  +group(type = KetexGroupType.NonCapture) {
    +"A"
  }
  +index(1) // this is invalid, the preceding group has no ID
}
```

### Positive/Negative Lookahead/behind
These types of groups allow you to match text *without* including it in the capture.

|                |                  Positive                  |                      Negative                      |
|:--------------:|:------------------------------------------:|:--------------------------------------------------:|
| **Lookahead**  | only match if exists after preceding token | only match if doesn't exists after preceding token |
| **Lookbehind** |   only match if exists before next token   |   only match if doesn't exists before next token   |

These types of groups can be created by passing the relevant types in `KetexGroupType` to the `type` parameter in `group`.

```kt
regex {
  +"A" // this "A" will only be matched if followed by another "A"
  +group(type = KetexGroupType.PositiveLookahead) {
    +"A" // this "A" won't be captured, only the first "A" will
  }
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

Additionally, you can use the [`set`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/set.html) property with the get (`[]`) operator to create an inline set.

This method accepts `String`, `Char`, `CharRange`, and `KetexToken`, but only one type per set.
```kt
regex {
  +set["a", "b", "c"]
  +set['a'..'z', 'A'..'Z', '0'..'9']
  +set[word, whitespace]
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

## Quantifiers
Quantifiers specify how many times you expect to see a pattern.

| Name | Token | Description |
|:----:|:-----:|:------------|
| [`count`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/count.html) | `{5}` | specifies an exact amount |
| [`between`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/between.html) | `{5,6}` | specifies a range |
| [`atLeast`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/at-least.html) | `{5,}` | specifies a min amount |
| [`some`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/some.html) | `+` | matches 1 or more |
| [`maybe`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/maybe.html) | `*` | matches 0 or more |
| [`option`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/option.html) | `?` | matches 0 or 1 |
| [`lazy`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/lazy.html) | `+?` | makes the preceding quantifier match as little chars as possible |
| [`or`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/or.html) | `a\|b` | matches the 1st token _or_ the 2nd token. can be chained |

```kt
regex {
  +("A".token count 5) // "A{5}"
  +("A".token between 5..6) // "A{5,6}"
  +("A".token atLeast 5) // "A{5,}"
  +"A".token.some() // "A+"
  +"A".token.maybe() // "A*"
  +"A".token.option() // "A?"
  +"A".token.some().lazy() // "A+?"
  +("A".token or "B".token) // "A|B"
}
```

## Anchors
Anchors allow you to assert the position of matches in the regex.

| Name | Token | Description |
|:----:|:-----:|:------------|
| [`start`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/start.html) | `^` | matches the beginning of the string |
| [`end`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/end.html) | `$` | matches the end of the string |
| [`wordBoundry`](https://ketex.theonlytails.com/ketex/com.theonlytails.ketex/word-boundry.html) | `^` | matches the position between a word character (`word`) and a non-word character (`!word`) |

```kt
regex {
  +start // ^
  +wordBoundry // \b
  +end // $
}
```

## Escaping
To avoid accidental adding of meta sequences into the regex, Ketex automatically escapes [all meta characters](https://github.com/TheOnlyTails/ketex/blob/main/src/main/kotlin/com/theonlytails/ketex/KetexFragment.kt#L99=) for you.

To add raw content without escaping, do the following:
```kt
regex {
  add("This will not be escaped. That dot will match any character.", escape = false)
}
```