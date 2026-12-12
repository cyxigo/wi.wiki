# Introduction

Attributes are **metadata for the Wi compiler** – additional information that can alter how it behaves when dealing with certain variables. Syntax is simple, they are plain names after the variable name:

```
name attr := value;
```

Also can be used with function parameters:

```
f := |x attr| => {
};
```

Since they are **compile-time**, each attribute works **only** in the script where it's used. This means `b::x` from another script won't trigger a `deprecated` warning, for example.

Now let's go over each one!

# `const`

Marks variable as **read-only** – any attempt to reassign it will cause a compile error

```
a const := 10;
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

> [!NOTE]
> `const` guards the **variable**, not the value in it! `a const := [];` followed by `a->add(1);` is perfectly fine – you can't point `a` at a different array, but the array itself can change (see [Reference Types](https://github.com/cyxigo/wi/wiki/Reference-Types)).

# `unused`

Suppress unused **local** (or a function parameter) warning

```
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

With `unused`:

```
f := |x unused| => {
};
```

(No warnings)

Only locals and parameters are checked, globals never get this warning.

# `deprecated`

Mark variable as deprecated and warn on every use

```
x deprecated := "hi";
std::puts(x);
```

```
compile warning: use of deprecated variable x
   |
 2 | std::puts(x);
   |           ^
   --> file.wi:2:11
hi
```

The warning shows up on **every** use, assignments included.

# Combining

Attributes can be combined:

```
a const deprecated := 10;
```

# Unknown attributes

An unknown attribute is a compile error:

```
compile error: unknown attribute hello
   |
 1 | a hello := 0;
   |   ^^^^^
   --> file.wi:1:3
```

Next: [The End](https://github.com/cyxigo/wi/wiki/The-End)
