## Contents

 - [Overview](#overview)
 - [Attaching a logger](#attaching-a-logger)
 - [Example](#example)
 - [Specifying a custom prefix](#specifying-a-custom-prefix)

## Overview

If you'd like to take a peep under the hood and see how your regex is being built, step by step, you can attach a logger to `RegexBuilder`.

## Attaching a logger

`RegexBuilder` is completely logger-agnostic: it doesn't log to any particular logging output or framework, it just allows you to attach a logger of your choice by providing an implementation of the `RegexBuilder.Logger` interface to `RegexBuilder.addLogger(Logger logger)`. If you're using Java 8+, you can pass a lambda or method reference.

### Java 7 and older

```java
Pattern regex = new RegexBuilder()
    .addLogger(new RegexBuilder.Logger() {
        @Override
        public void log(String message) {
            System.out.println(message);
        }
    })
    // etc.
```

### Java 8 and later

Use a lambda:

```java
Pattern regex = new RegexBuilder()
    .addLogger(message -> System.out.println(message))
    // etc.
```

or a method reference:

```java
Pattern regex = new RegexBuilder()
    .addLogger(System.out::println)
    // etc.
```

Just make sure you call `addLogger()` at the top of your `RegexBuilder` pipeline to get log output as shown below.

## Example

```java
Pattern regex = new RegexBuilder()
    .addLogger(System.out::println)
    .wordBoundary()
    .text("Regex")
    .anyOf("Builder", "Toolbox")
    .wordBoundary()
    .buildRegex();
```

will output this to your console:

```text
RegexBuilder: wordBoundary(): \b
RegexBuilder: text("Regex"): Regex
RegexBuilder: anyOf("Builder", "Toolbox"): (?:Builder|Toolbox)
RegexBuilder: wordBoundary(): \b
RegexBuilder: buildRegex(): \bRegex(?:Builder|Toolbox)\b
```

**Note:** logging only starts at the point where you call `addLogger()`, so you'll probably want to call it right after the constructor.

## Specifying a custom prefix

If you'd prefer a different prefix instead of `RegexBuilder` you can specify that as an extra argument to either version of `addLogger`:

```java
Pattern regex = new RegexBuilder()
    .addLogger(System.out::println, "My sample regex")
    .wordBoundary()
    .text("Regex")
    .anyOf("Builder", "Toolbox")
    .wordBoundary()
    .buildRegex();
```

will output this:

```text
My sample regex: wordBoundary(): \b
My sample regex: text("Regex"): Regex
My sample regex: anyOf("Builder", "Toolbox"): (?:Builder|Toolbox)
My sample regex: wordBoundary(): \b
My sample regex: buildRegex(): \bRegex(?:Builder|Toolbox)\b
```