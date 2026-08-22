# Introduction
Attributes are **metadata for Wi compiler** – an additional information that can alter how it behaves when dealing with certain variables. Syntax is simple:
```scala
var name <attr> = value;
```
Also can be used with function parameters:
```scala
var f = |x <attr>| => {
};
```

Now let's go over each one!

# `<const>`
Marks variable as **read-only** – any attempt to reassign it will cause a compile error
```scala
var a <const> = 10;
a = 20;
```
Will result in:
```
compile error: cannot reassign <const> variable a
   | 
 2 | a = 20;
   |   ^
   --> file.wi:2:3
```

# `<unused>`
Suppress unused **local** (or a function parameter) warning
```scala
var f = |x| => {
};
```
```
compile warning: local variable x was defined but not used
   | 
 1 | var f = |x| => {
   |          ^
   --> file.wi:1:10
```
With `<unused>`:
```scala
var f = |x <unused>| => {
};
```
(No warnings)

# `<deprecated>`
Mark variable as deprecated and warn on every use
```scala
var x <deprecated> = "hi";
print(x);
```
```
compile warning: use of deprecated variable x
   | 
 2 | print(x);
   |       ^
   --> file.wi:2:7
hi
```

Next: [FFI](https://github.com/cyxigo/wi/wiki/FFI)