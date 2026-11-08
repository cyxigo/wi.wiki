# Introduction

Before we go any further, we need to finally learn one VERY important thing – modules! They are used to organize your code into multiple files and load various libraries.  
You have already seen them: `std::puts` that we used everywhere, `std` is a module too!

# Exporting

Module's variables have to come from... somewhere. When you write a Wi script you need to explicitly **export** a bunch of variables via `export` statement – only they will be available when importing that script as a module. Let's create a script called `b.wi`:

```
%% b.wi
x := 10;
y := 20;
z := 30;

export {
    x, y
};
```

Only `x` and `y` will be available from outside this script, `z` won't since we didn't export it!

A small convention: the `export` list is at the bottom of the script, so you can see at a glance what this script (a.k.a module) provides. It also has to come **after** the variables it names, because Wi reads top to bottom:

```
export {
    x
};

x := 10;
```

```
compile error: variable x is used but not defined
   |
 2 |     x
   |     ^
   --> b.wi:2:5
```

`export` is also only allowed in top-level code (not inside blocks or functions), and you can export **only** global variables.

# Importing

Let's create our main script, called `a.wi`, and import `b.wi` using `import`:

```
%% a.wi
b := import "b";
```

You don't need to write `.wi` in `import`, Wi handles it automatically. Now, we can access `x` and `y` via `::`!

```
%% a.wi
b := import "b";
std::puts(b::x);
std::puts(b::y);
```

However, if we try to access `z`:

```
%% a.wi
b := import "b";
std::puts(b::x);
std::puts(b::y);
std::puts(b::z);
```

We get an error:

```
10
20
runtime error: variable z was not exported from module b.wi
   --> a.wi:5 in main function
```

So don't forget to export-what-you-need!

Paths are resolved relative to the directory of the script that contains the `import` (absolute paths work too), and every module is loaded only once – importing it again gives you the same module.

> [!NOTE]
> Wi tells modules apart by their resolved path _text_, not by the file it points to, so `import "b"` and `import "./b"` (or the same file reached through `../`) count as two different modules. Pick one spelling and stick to it.

For `import "b"`, Wi looks for, in this order:

1. `b.wi`
2. `b/init.wi`
3. `b.wi` inside `lib/wi` (next to the `bin` folder your Wi executable is in)
4. `b/init.wi` inside `lib/wi`

If no script exists, Wi tries to load a **library** (`b.so` on Linux, `b.dll` on Windows), first next to the importing script and then in `lib/wi`. Foreign libraries are not supported on other platforms.

You can clearly see all of this if you try to import an unexistent script:

```
%% a.wi
c := import "c";
```

Output is:

```
compile error: failed to import module c
   no script c.wi
   no script c/init.wi
   no script /home/cyxigo/wi/lib/wi/c.wi
   no script /home/cyxigo/wi/lib/wi/c/init.wi
   failed to load library ./c.so: cannot open shared object file: No such file or directory
   failed to load library /home/cyxigo/wi/lib/wi/c.so: cannot open shared object file: No such file or directory
   |
 2 | c := import "c";
   |              ^
   --> a.wi:2:14
```

`import` is an expression, so you can use it anywhere – even inside a function! Wi checks that the script exists when compiling, but runs it only the first time the `import` actually executes. (Libraries are the exception: they get loaded as soon as the script compiles.)

Module variables are **read-only** from the outside: `b::x = 5;` is a compile error (`unexpected symbol`). And don't import in circles (`a` imports `b` imports `a`)! Wi doesn't support that and you'll end up with a `C stack overflow` error:

```
%% a.wi
b := import "b";
```

```
%% b.wi
a := import "a";
```

```
runtime error: C stack overflow (limit is 200)
   --> b.wi:2 in main function
```

> [!NOTE]
> Wi used to have two separate syntaxes for script and library importing, being `require` and `load`!

# Is this the main script?

Sometimes a script is both a module **and** something you want to run directly: a demo, some tests, a tiny CLI. `std::ismain` is `true` only in the script you started with `wi`:

```
%% b.wi
add := |a, b| => a + b;

if (std::ismain()) {
    std::puts(add(2, 2)); %% prints only with `wi b.wi`, not when imported
}

export {
    add
};
```

Next: [Error Handling](https://github.com/cyxigo/wi/wiki/Error-Handling)
