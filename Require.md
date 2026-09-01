# Introduction

Keeping all the code in one file is not a good idea. Programming projects tend to be organized into multiple files. Wi has that ability too – using the `require` expression.

# Usage

Let's imagine there are **2** files: `a.wi` and `b.wi`.

```scala
// b.wi
x := 10;
```

```scala
// a.wi
```

We want that `x` variable to be used from `a.wi`. So, we **require** a `b.wi` file!

```scala
// a.wi
b := require "b.wi";
puts(b.x); // 10
```

So when we write `b := require "b.wi";`, we tell Wi to:

- Load file `b.wi` and execute it.
- Store its global variables into a new object named `b`.
- Store that object into a variable!

> [!IMPORTANT]
> It's also worth mentioning that the created object is cached, meaning when you require one script multiple times, you get the **same object**. That's because Wi runs a script only **one** time and then caches it.

And you can do this:

```scala
require "b.wi";
```

Which will just... execute `b.wi`. Well it may not seem useful but may be in the future!

# Errors

Wi checks for file existence at compile time:

```scala
// a.wi
c := require "c.wi";
```

This results in a compile error:

```
compile error: file c.wi does not exist
   |
 1 | c := require "c.wi";
   |               ^^^^
   --> a.wi:1:15
```

Next: [Attributes](https://github.com/cyxigo/wi/wiki/Attributes)
