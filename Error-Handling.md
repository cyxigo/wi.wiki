# Introduction

While you were reading, my dear friend, you may have noticed `compile` and `runtime` errors. While we can't do anything about the former, we actually can do something about the latter.

# `try`

What if you know some code **can** cause a runtime error? For example:
```scala
var select = |n, ...args| => {
    return args[n];
};

print(select(2));
```
This **will** cause a runtime error:
```
runtime error: array index out of range: 2
   --> file.wi:2 in select()
   --> file.wi:5 in main function
```
But we can use a handy built-in function called `try` – it accepts a function as the first argument, and all the next arguments get passed as the function's parameters:
```scala
var select = |n, ...args| => {
    return args[n];
};

var result = try(select, 2);

if (!result.ok) {
    print("oops!");
} else {
    print(result.value);
}
```
`try` returns an object with fields `ok`, `value`, and `error`:
- `ok`: a boolean value, `true` if no errors or `false` otherwise
- `value`: function's returned value or `null` if any error occurred
- `error`: error message, what **actually** has happened

Another example:
```scala
var select = |n, ...args| => {
    return args[n];
};

var result = try(select, 2);

if (!result.ok) {
    print("oops! this happened:", result.error);
} else {
    print(result.value);
}
```
We'd get:
```
oops! this happened:
array index out of range: 2
```
We can also use `try` inside of the `select`, just wrap that dangerous code in a function:
```scala
var select = |n, ...args| => {
    return try(|x| => args[x], n).value || -1;
};

print(select(2)); // -1
print(select(2, 3, 4, 5)); // 5
```

Of course, this is all examples, `try` catches **any** runtime error. 

Next: [Require](https://github.com/cyxigo/wi/wiki/Require)