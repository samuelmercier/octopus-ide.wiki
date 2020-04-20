# Introduction

The script implemented in octopus is quite close to javascript, but neither are the other.

Here are a few (known) differences listed.

## Mandatory semicolon

Semicolons are mandatory in octopus at the end of each statement. This means that the following code will not parse properly:
```
return false
```

And the following code will be interpreted as a single statement rather than two.
```
return 0
+1;
```

## Annotations
octopus uses annotations with a syntax similar to java. Those are not properly recognised as valid javascript and are commented or excluded during the generation phase.
For example, the `@native` annotation can be used to introduce a symbol for the analyzer, without generating code.
```
@native var document;
```

smr / 2020-04-20
