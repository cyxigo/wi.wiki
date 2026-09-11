# Introduction

Control flow is used to decide what blocks of code will execute and how many times.

# Statements

**Statement** is a piece of code that does not produce any side expressions or values. All control flow constructs are statements. Also **blocks** and **variable declarations via `:=`** (which we talked about in the very beginning) are statements themselves.

# If

The simplest statement: if condition is truthy – execute a block of code; if not – don't.

```scala
if (1 < 0) {
    std::puts("Won't execute");
}
```

But we can also provide an `else` clause. **If** condition of `if` is not truthy, the `else` branch executes:

```scala
if (1 < 0) {
    std::puts("Won't execute");
} else {
    std::puts("This will execute");
}
```

You can also combine `else` with `if`!:

```scala
if (1 < 0) {
    std::puts("Won't execute");
} else if (1 > 0) {
    std::puts("This will execute");
} else {
    std::puts("Won't execute");
}
```

You can create many many branches with this.

# While

The simplest looping statement: **while** condition is truthy, execute the block of code.

```scala
i := 0;

while (i < 10) {
    std::puts(i);
    i = i + 1;
}
```

This will print:

```
0
1
2
3
4
5
6
7
8
9
```

# For

The `for` statement is a looping statement which consists of four parts: an **initializer**, a **condition**, an **increment**, and, of course, the **block of code** to execute.

Syntax:

```scala
for (initializer; condition; increment) {
    // code here
}
```

For example, our `while` example can be written as a `for` statement more gracefully:

```scala
for (i := 0; i < 10; i = i + 1) {
    std::puts(i);
}
```

Will print:

```
0
1
2
3
4
5
6
7
8
9
```

- `i := 0;` is the **initializer**
- `i < 10` is the **condition**
- `i = i + 1` is the **increment**.
- `std::puts(i);` is the **block of code**. A tiny one.

You can use `for` to go through array elements:

```scala
a := [1, 2, 3, 4];

for (i := 0; i < #a; i = i + 1) {
    std::puts(a[i]);
}
```

Will print:

```
1
2
3
4
```

# Break

Sometimes you want to end the loop right from inside the loop itself. That's what `break` does:

```scala
for (i := 0; i < 10; i = i + 1) {
    if (i == 4) {
        break;
    }

    std::puts(i);
}
```

Will print only:

```
0
1
2
3
```

# Continue

Sometimes you want to **skip** one iteration of the loop. That's what `continue` does:

```scala
for (i := 0; i < 10; i = i + 1) {
    if (i == 4) {
        continue;
    }

    std::puts(i);
}
```

Will print:

```
0
1
2
3
5
6
7
8
9
```

See? It didn't execute `std::puts(i);` because we decided that **if `i` is 4**, we start a new iteration.

Next: [Functions](https://github.com/cyxigo/wi/wiki/Functions)
