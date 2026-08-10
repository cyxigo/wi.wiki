# Introduction

Keeping all the code in one file is not a good idea. Programming projects tend to be organized into multiple files. Wi has that ability too - using the `require` statement.

# Usage
Let's imagine there are **2** files: `a.wi` and `b.wi`.
```js
// b.wi
var x = 10;
```
```js
// a.wi
```
We want that `x` variable to be used from `a.wi`. So, we **require** a `b.wi` file!
```js
// a.wi
require b = "b.wi";
print(b.x); // 10
```
So when we write `require b = "b.wi";`, we tell Wi to:
- Load file `b.wi` and execute it.
- Store its global variables into a new global object named `b`.

`require` can only be used in **top-level code**.

It's also worth mentioning that freshly created object `b` is just like any other variable.

# Errors
Wi checks for file existence at compile time:
```js
// a.wi
require c = "c.wi";
```
This results in a compile error:
```
compile error: file c.wi does not exist
   | 
 1 | require c = "c.wi";
   |             ^^^^^^
   --> a.wi:1:13
```

Next: [Attributes](https://github.com/cyxigo/wi/wiki/Attributes)