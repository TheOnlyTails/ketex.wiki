## Welcome to the Ketex wiki!
Ketex is a Kotlin/JVM library which provides a friendly and idiomatic DSL for creating regular expressions (RegExp) in Kotlin.

For API documentation, please take a look at the [docs](https://ketex.theonlytails.com/).

For usage instructions, you can use the next [wiki page](/theonlytails/ketex/wiki/Usage-Instructions).

## Installation
Ketex can be added to any Kotlin/JVM project with your existing build tools.

**_WARNING_**: this library requires you to enable context receivers, a new experminental feature available in Kotlin/JVM since version 1.6.20.

Replace `VERSION` in these lines with the following version: [![Maven metadata URL](https://img.shields.io/maven-central/v/com.theonlytails/ketex?color=blue)](https://search.maven.org/artifact/com.theonlytails/ketex)

_click the badge to view instructions for other build tools_

### Gradle/Kotlin
```kt
implementation("com.theonlytails:ketex:VERSION")
```

### Gradle/Groovy
```gradle
implementation 'com.theonlytails:ketex:VERSION'
```

### Maven
```xml
<dependency>
  <groupId>com.theonlytails</groupId>
  <artifactId>ketex</artifactId>
  <version>VERSION</version>
</dependency>
```
