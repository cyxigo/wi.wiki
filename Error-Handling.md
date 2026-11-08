# Introduction

While you were reading, my dear friend, you may have noticed `compile` and `runtime` errors. While we can't do anything about the former, we actually can do something about the latter.

# `std::try`

What if you know some code **can** cause a runtime error? For example:

```
select := |n, ...args| => args[n];
std::puts(select(2));
```

This **will** cause a runtime error:

```
runtime error: array index out of range: 2
   --> file.wi:1 in select()
   --> file.wi:2 in main function
```

But we can use a handy builtin function called `std::try` – it accepts a function as the first argument, and all the next arguments get passed as the function's parameters:

```
select := |n, ...args| => args[n];
result := std::try(select, 2);

if (!result.ok) {
    std::puts("oops!");
} else {
    std::puts(result.value);
}
```

`std::try` returns an object with fields `ok`, `value`, and `error`:

- `ok`: a boolean value, `true` if no errors or `false` otherwise
- `value`: function's returned value or `null` if any error occurred
- `error`: error message, what **actually** has happened (or `null` if nothing did)

Another example:

```
select := |n, ...args| => args[n];
result := std::try(select, 2);

if (!result.ok) {
    std::puts("oops! this happened:", result.error);
} else {
    std::puts(result.value);
}
```

We'd get:

```
oops! this happened:
array index out of range: 2
```

We can also use `std::try` inside of the `select`, just wrap that dangerous code in a function:

```
select := |n, ...args| => std::try(|x| => args[x], n).value || -1;
std::puts(select(2));          %% -1
std::puts(select(2, 3, 4, 5)); %% 5
```

> [!NOTE]
> If you didn't understand this cool looking one-liner: since `std::try` sets `value` to `null` on error AND `null` is falsy we can use `||` (logical OR) to enforce some default value in case of an error! In this case it's `-1`.

> [!WARNING]
> Careful though!! `0` and `false` are falsy too, so if your function can **legitimately** return them, `|| -1` swaps them out. When that matters, check `ok` instead:
>
> ```
> select := |n, ...args| => {
>     result := std::try(|x| => args[x], n);
>
>     if (!result.ok) {
>         return -1;
>     }
>
>     return result.value;
> };
> ```

> [!TIP]
> You can even do cool stuff like combining [`std::error`](https://github.com/cyxigo/wi/wiki/Wi-Standard-Library-Reference#error) with `std::try`! Surely this will come in handy...

# Raising your own errors

You can cause runtime errors yourself with `std::error`, or with `std::assert` which raises one only if a value is falsy:

```
result := std::try(|| => std::error("boom"));
std::puts(result.error); %% boom

result = std::try(|| => std::assert(1 == 0, "huh?"));
std::puts(result.error); %% huh?
```

# What `std::try` can't catch

Only **runtime errors**. `std::exit` is not one: it stops the whole script, even inside of `std::try`. And compile errors happen before your code even runs, so there's nothing to try.

Next: [Attributes](https://github.com/cyxigo/wi/wiki/Attributes)
