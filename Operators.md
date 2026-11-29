# Introduction

Operators let you do specific operations on a pair of values (or a single value) and result in a new value. By now (if you read everything in order) you've seen two operators: `=` and `[]`. But there are way more! Let's go through each category.

> [!NOTE]
> If you thought about `:=`, well, technically it's a **statement**, not an operator!

# Expressions

Before we start, we need to talk about something called **expressions**. Every value itself and the results of operators are expressions, so:

- `[1, 2, 3]` – this is **array literal expression**.
- `1.0` – this is **real literal expression**.
- `2 + 2` – this is **binary term expression**.
- `f()` – this is **call expression**.

This works with any value type, including functions and objects (we haven't talked about them yet but remember this part) too.

# Assignment

As you've read in [Variables](https://github.com/cyxigo/wi/wiki/Variables), this operator modifies the variable.

```
a := 10;
a = 20; %% a is now 20
```

Assignment is an expression too, so `a = b = 0;` works.

# Arithmetic

```
10 + 5;  %% 15 (addition)
10 - 5;  %% 5 (subtraction)
10 * 5;  %% 50 (multiplication)
10 / 5;  %% 2 (division)
10 // 3; %% 3 (integer division)
10 % 3;  %% 1 (modulo – calculates the remainder of the division)
2 ** 3;  %% 8 (power)
```

> [!NOTE]
> If you're coming from Python or Lua, Wi's `//` and `%` behavior might confuse you because in Wi – they behave the same as in C, i.e. they **truncate** the result rather than **floor** it.  
> Dividing by zero is **not** an error: `1 / 0` is `inf` and `0 / 0` is `NaN`, same as in C.  
> Unary operators bind tighter than `**`, so `-2 ** 2` is `(-2) ** 2`, which is `4` – not `-4`. If you meant `-4`, write `-(2 ** 2)`.

Arithmetic works on **reals only**. That includes `+`, which does **not** join strings – common in other languages, but not in Wi.

To glue strings together, use [string interpolation](https://github.com/cyxigo/wi/wiki/Values#string-interpolation): `"${a}${b}"`, or `join`: `["a", "b"]->join("")`.

# Comparison

```
10 == 10; %% true (is equal to)
10 != 10; %% false (is NOT equal to)
1 > 2;    %% false (greater than)
2 >= 2;   %% true (greater than OR equal to)
1 < 2;    %% true (less than)
2 <= 2;   %% true (less than OR equal to)
```

`>`, `>=`, `<` and `<=` work on reals only too. To order strings, use `"a"->less("b")` (`true` if `a` sorts before `b`).  
`==` and `!=` work on anything – values of different types are simply never equal, and reference types are compared **by reference**, but we'll get to that laaaaaater!

# Logical

`&&` means logical AND – the result is truthy **if and only if** both operands are truthy.

```
true && false;  %% false
true && true;   %% true
false && true;  %% false
false && false; %% false
```

`||` means logical OR – the result is truthy **if and only if** at least one of operands is truthy.

```
true || false;  %% true
true || true;   %% true
false || true;  %% true
false || false; %% false
```

`!` means logical NOT – the result is the opposite of the operand. If operand is truthy, result is falsy, if operand is falsy, result is truthy.

```
!true;  %% false
!false; %% true
!0;     %% true
!1;     %% false
```

These operators work on comparison expressions because comparison results in a boolean value:

```
!(10 == 10);         %% false
!(10 != 10);         %% true
(1 > 2) && (2 >= 2); %% false
(1 < 2) || (2 <= 2); %% true
```

It is worth mentioning that in Wi you can check falsiness of **every** value type. `null`, `0` and `false` are falsy – everything else is truthy. **Everything**, including `""` and `[]`: an empty string or an empty array is truthy here. To check for emptiness use `#`: `#"" == 0`.

> [!IMPORTANT]
> `&&` and `||` **short-circuit** (the right side only runs if it has to) and they return one of their **operands**, not necessarily a bool:
>
> ```
> 1 && 2;       %% 2
> 0 && 2;       %% 0 (stopped at the first falsy value, 2 never ran)
> null || "hi"; %% hi
> "a" || "b";   %% a
> ```
>
> That's why `value || default` is a thing in Wi. `!` is the only logical operator that always gives you a bool.

# Bitwise

Bitwise operators work on the **binary representation** of numbers. They operate on the individual bits (0s and 1s).
I won't talk much about binary math here because you should know or should learn about it yourself – it isn't **that** important to Wi programming.

```
5 | 3;  %% 7 (bitwise OR)
5 ^ 3;  %% 6 (bitwise XOR)
5 & 3;  %% 1 (bitwise AND)
5 << 1; %% 10 (bitwise left shift)
5 >> 1; %% 2 (bitwise right shift)
~5;     %% -6 (bitwise NOT)
```

Bitwise operators work on **integers**: a real like `1.5` has no integer representation and causes a runtime error, and shift amounts must be between `0` and `63`.

# Length

Length operator `#` is used to get the length of an indexable value (strings, arrays, and maps):

```
std::puts(#[1, 2, 3]);            %% 3
std::puts(#"string");             %% 6
std::puts(#{ "x": 10, "y": 20 }); %% 2
```

For strings, `#` counts **codepoints**, so `#"héllo"` is `5`. If you want to count **bytes**, use `bytes` array length: `#"héllo"->bytes()` is `6`.

# Call

Call operator `()` is used to call functions. We'll talk about them soon. It accepts arguments separated by `,`:

```
my_function(arg1, arg2);
```

# Subscript

Subscript operator `[]` is used to access elements of collections – strings, arrays and maps.

```
[1, 2, 3][0];       %% 1
"Hello"[0];         %% H
({ "x": 10 })["x"]; %% 10
```

> [!NOTE]
> A `{` at the start of a statement begins a block, so wrap a map literal in `()` when it starts a statement.

# Module access

Module access operator `::` is used to access exported variables from a module.

```
%% module.wi
x := 20;

export {
    x
};

%% main.wi
module := import "module";
std::puts(module::x); %% 20
```

# Field

The field operator `.` is used to access fields of an object.

```
obj.x = 10; %% obj must already have a field x
obj.x;      %% 10
```

# Invoke

The invocation operator `->` is used to call a method on an object and pass object as the first argument. So instead of:

```
obj.method(obj, argument);
```

You write:

```
obj->method(argument);
```

It also works with built-in types:

```
"string"->sub(1, 4);          %% tri
[10]->count();                %% 1
({ "a": 1, "b": 2 })->keys(); %% an array with "a" and "b", in no particular order. yep
```

Everything about objects and methods will make more sense later after you read about them.

# Object literal and `..`

> [!NOTE]
> Technically, `..` is not an operator, but let's forget about that for now. (I have no idea where else to put it)

An object is written `.{ }`, with fields of the form `.name = value;`:

```
obj_person := .{
    .name = "";
};
```

The `..` operator is used to clone an object. It creates a new object that is a copy of the original, optionally with fields set or added in braces:

```
alice := ..(obj_person) {
    .name = "Alice";
};

bob := ..(obj_person) {
    .name = "Bob";
};

std::puts(alice.name); %% Alice
std::puts(bob.name);   %% Bob
```

Several objects can be merged: `..(a, b)`. The objects always go in parentheses.

`..` is essential for Wi's prototype-based OOP. We'll talk more about OOP and the objects later.

Full precedence table, from **tightest** to **loosest**:

| Precedence | Operator   | Description           | Associativity   |
| ---------- | ---------- | --------------------- | --------------- |
| 1          | `a()`      | Function call         | Left-to-right → |
|            | `a[]`      | Subscript             |                 |
|            | `a::b`     | Module access         |                 |
|            | `a.b`      | Field access          |                 |
|            | `a->b()`   | Method invocation     |                 |
| 2          | `#a`       | Length                | Right-to-left ← |
|            | `-a`       | Negation              |                 |
|            | `~a`       | Bitwise NOT           |                 |
|            | `!a`       | Logical NOT           |                 |
| 3          | `a ** b`   | Power                 | Right-to-left ← |
| 4          | `a * b`    | Multiplication        | Left-to-right → |
|            | `a / b`    | Division              |                 |
|            | `a // b`   | Integer division      |                 |
|            | `a % b`    | Modulo                |                 |
| 5          | `a + b`    | Addition              | Left-to-right → |
|            | `a - b`    | Subtraction           |                 |
| 6          | `a >> b`   | Bitwise right shift   | Left-to-right → |
|            | `a << b`   | Bitwise left shift    |                 |
| 7          | `a & b`    | Bitwise AND           | Left-to-right → |
| 8          | `a ^ b`    | Bitwise XOR           | Left-to-right → |
| 9          | `a \| b`   | Bitwise OR            | Left-to-right → |
| 10         | `a > b`    | Greater than          | Left-to-right → |
|            | `a >= b`   | Greater than or equal |                 |
|            | `a < b`    | Less than             |                 |
|            | `a <= b`   | Less than or equal    |                 |
| 11         | `a == b`   | Equality              | Left-to-right → |
|            | `a != b`   | Inequality            |                 |
| 12         | `a && b`   | Logical AND           | Left-to-right → |
| 13         | `a \|\| b` | Logical OR            | Left-to-right → |
| 14         | `a = b`    | Assignment            | Right-to-left ← |

Next: [Control Flow](https://github.com/cyxigo/wi/wiki/Control-Flow)
