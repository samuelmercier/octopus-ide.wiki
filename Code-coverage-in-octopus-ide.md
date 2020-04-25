# Code coverage

This article describe code coverage in octopus-ide.

## Introduction

Code coverage is computed (probably like in many if not all coverage frameworks) by injecting probes at relevant points in the program. A probe is simply a sticky boolean value, initialized to false, and set to true when executed. Something that can be represented by:
```
probes[probeIndex]=true;
```

Code coverage is then simply obtained by computing the ratio between the probes that were set to true and the total number of probes.

## Insertion points

Probes are inserted at relevant position in the program. Since they consume cpu time and memory, it is important to keep their number as low as possible.

The basic idea for javascript is to put one probe per expression. The rationale behind that is we are interested in checking if an expression as a whole was executed and deployed all its side-effects. For example, in the following case:
```
a = f() + o.g() + h();
```
We don't care that much if f throwed an exception, o was null, or a was unresolvable; we just want to make sure the probe for the expression was set once the expression was correctly evaluated. So the general rule is to rewrite every expression:
```
expression;
```
like that (with `<expressionId>` uniquely identifying the tree of the expression):
```
expression, probes[<expressionId>]=true;
```

There are however specific expressions (namely logical and and or, as well as ternary) for which we need a more fine grained analysis, and that require more probes. So the following:
```
a1 = b1 || c1;
a2 = b2 && c2;
a3 = b3 ? c3 : d3;
```
becomes that (with `<expressionIds>` uniquely identifying their corresponding trees):
```
function probe(probeIndex, value) {
    probes[probeIndex]=true;
    return value;
}

a1 = b1 || probe(<expressionIdForC1>, c1), probes[<expressionId1>]=true;
a2 = b2 || probe(<expressionIdForC2>, c2), probes[<expressionId2>]=true;
a3 = b3 ? probe(expressionIdForC3, c3) : probe(expressionIdForD3, d3), probes[<expressionId2>]=true;
```

Here we needed a way to set the probe to true **after** computing the value of the expression, while preserving the computed value, hence the introduction of the function `probe`.

Note that this is also true for cases when an expression is used as a condition, or as an initializer. For example:
```
const a = 1;
if(condition) {}
```
Must become (with `<expressionIds>` uniquely identifying their corresponding trees):
```
const a = probe(<expressionId>, 1);
if(probe(<expressionIdForCondition>, condition)) {}
```

## Implementation Details

### Naming consideration

Obviously the `probes` array and `probe` function must be globally available, and we don't want to introduce such common symbols to the global namespace, so we will replace them by `##oct##probes` and `##oct##probe` to make them unlikely but keep them meaningful.

smr / 2020-04-25
