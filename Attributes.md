# Introduction

Attributes are **metadata for Wi compiler** – an additional information that can alter how it behaves when dealing with certain variables. Syntax is simple:

```scala
name @attr := value;
```

Also can be used with function parameters:

```scala
f := |x @attr| => {
};
```

Now let's go over each one!

# `@const`

Marks variable as **read-only** – any attempt to reassign it will cause a compile error

```scala
a @const := 10;
a = 20;
```

Will result in:

```
compile error: cannot reassign variable a
   |
 2 | a = 20;
   |   ^
   --> file.wi:2:3
```

# `@unused`

Suppress unused **local** (or a function parameter) warning

```scala
f := |x| => {
};
```

```
compile warning: local variable x was defined but not used
   |
 1 | f := |x| => {
   |       ^
   --> file.wi:1:7
```

With `@unused`:

```scala
f := |x @unused| => {
};
```

(No warnings)

# `@deprecated`

Mark variable as deprecated and warn on every use

```scala
x @deprecated := "hi";
puts(x);
```

```
compile warning: use of deprecated variable x
   |
 2 | puts(x);
   |      ^
   --> file.wi:2:6
hi
```

Next: [FFI](https://github.com/cyxigo/wi/wiki/FFI)
