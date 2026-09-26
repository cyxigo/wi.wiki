# Introduction

Values are pieces of data in programming languages. They can be several types in Wi: **real**, **null**, **bool**, **string**, **array**, **map**, **function**, **foreign**, **object**, **userdata**, and **modules**.

Let's go through each one.

# Real

A real number is any number. In Wi's implementation, it uses double-precision floating point format.

```scala
0
1234
0.4321
-124
-0.421
3.14159265359
1.0
0xcafebabe
0b01010101
```

# Null

`null` represents nothing – an absence of a value.

```scala
null
```

# Bool

Bool (short for **boolean**) can store only two values: `true` or `false`. They are used to indicate whether a condition is truthy or falsy.

```scala
true
false
```

# String

A string is an **immutable** array of characters. Once created, you can access its characters via `[]`, but you **cannot** mutate it.

```scala
"Hello World!"
"I love Wi"
"Meow"
```

Accessing characters:

```scala
"Hello"[0]; // H
"Hello"[4]; // o
```

You can also write a **raw string** using backticks (\`) instead of double quotes. Raw strings don't process escape sequences (like `\n`) and can span multiple lines:

```js
`C:\Users\no need to escape backslashes here`;
```

All string functions in Wi's standard method library return **a new string** – they never modify the original.

# Array

An array is a linear collection of data. Items are accessed via `[i]`, where `i` is the index (0-based).

Arrays **can** be mutated:

```scala
a := [1, 2, 3];
a[0] = 10; // [10, 2, 3]
```

Or using built-in methods:

```scala
a := [1, 2, 3];
a->add(10); // [1, 2, 3, 10]
a->remove(2); // [1, 3, 10]
```

Accessing an index out of range will cause a runtime error:

```scala
a := [];
a[0];
```

```
runtime error: array index out of range: 0
   --> file.wi:1 in main function
```

# Map

Map is a non-linear collection of key-value pairs. Access values with `[key]`:

```scala
m := { "x": 10 };
std::puts(m["x"]); // 10

m["y"] = 20;
std::puts(m["y"]); // 20
```

Accessing a key that does not exist will cause a runtime error:

```scala
m := {};
std::puts(m["x"]);
```

```
runtime error: map has no key x
   --> file.wi:1 in main function
```

Using NaN as a key (e.g. from `0 / 0`) will cause a runtime error, since NaN never equals itself and could never be looked up again:

```scala
m := {};
m[0 / 0] = 10;
```

```
runtime error: cannot use NaN as a map key
   --> file.wi:2 in main function
```

# More complex values

They are **function**, **foreign**, **object**, **userdata**, and **modules**. They all have their respective page because there's way more to talk about.

Next: [Variables](https://github.com/cyxigo/wi/wiki/Variables)
