# Introduction

Wi is an **object-oriented** programming language. But unlike languages like Java or C#, Wi uses **concatenative prototype-based OOP**. Meaning clones are independent copies: changing the original later won't affect clones that already exist.

> [!NOTE]
> Mostly! Arrays, maps, and other reference types are shared, more on that in the next chapter.

Instead of classes, Wi has **objects**. You create an object, and then you can **clone** it to make new objects. You can also add new fields while cloning, extending them with more functionality.

# Object definition

Objects, just like functions, are expressions. To define an object, you write `@{ }`:

```
o := @{
};
```

Objects are just bags of data. How do you define that data? You define **fields**. A field is written exactly like a variable declaration: a name, `:=`, a value, and a `;`:

```
o := @{
    x := 0;
};
```

Now object `o` has a field called `x` with the value `0`. To access that field, we use the field operator `.`:

```
o := @{
    x := 0;
};

o.x = 1;
std::puts(o.x); %% 1
```

Just like with variables, `:=` creates and `=` modifies. An object can't get new fields after it's created, so assigning to a field it doesn't have is a runtime error:

```
o := @{
    x := 0;
};

o.y = 2;
```

```
runtime error: object has no field y
   --> file.wi:5 in main function
```

Defining the same field twice in one object is a compile error:

```
o := @{
    x := 0;
    x := 1;
};
```

```
compile error: field x is already defined
   |
 3 |     x := 1;
   |     ^
   --> file.wi:3:5
```

# Methods

A **method** is a function associated with a specific object. To create a method, we simply define a function field:

```
o := @{
    my_method := |self| => {
    };
};
```

You may notice the parameter `self` – this is the object reference parameter. It's here so we can actually access the object's fields within its method.

Now, remember the invocation operator `->` we talked about earlier? That's why it exists. If you access a method via the field operator `.` you need to pass `self` explicitly, but `->` passes self implicitly!

```
o.my_method(o); %% bad (explicit self)
o->my_method(); %% good (implicit self)
```

It's not only easier to write `->`, it's also faster in execution. And if you forget it, Wi will hint at it:

```
o.my_method();
```

```
runtime error: expected 1 arguments but got 0 ('->' passes self)
   --> file.wi:7 in main function
```

By the way, `self` is just a regular parameter name – a convention. `->` passes the object as the first argument no matter what you call it.

# Cloning

We talked about how Wi relies on **cloning**. To clone an object, create a new one and **merge** the original into it with `..` – merging simply copies all fields of one object into another:

```
obj_person := @{
    name := "";
};

alice := @{
    ..obj_person;
    name := "Alice";
};

bob := @{
    ..obj_person;
    name := "Bob";
};

std::puts(alice.name); %% Alice
std::puts(bob.name);   %% Bob
```

`..obj_person;` copies every field of `obj_person` into the new object, and then `name := "Alice";` replaces the copied `name`. You can add brand new fields there too:

```
bob := @{
    ..obj_person;
    name := "Bob";
    job := "unemployed";
};
```

You may notice the `obj_` prefix here. Wi has a convention that every object intended to be used as a template should start with `obj_`, to avoid confusion between the template and its clones.

Cloning works with methods too:

```
obj_person := @{
    name := "";
    greet := |self| => {
        std::puts("Hello ${self.name}!");
    };
};

alice := @{
    ..obj_person;
    name := "Alice";
};

alice->greet(); %% Hello Alice!

bob := @{
    ..obj_person;
    name := "Bob";
};

bob->greet(); %% Hello Bob!
```

# Merging

You can use `..` as many times as you want to **merge** multiple objects into one. For example this:

```
obj_contact := @{
    email := "";
    phone := "";
};

obj_address := @{
    street := "";
    city := "";
};

obj_person := @{
    ..obj_contact;
    ..obj_address;
    name := "";
    show_info := |self| => {
        std::puts("${self.name} lives in ${self.city}, email: ${self.email}");
    };
};

alice := @{
    ..obj_person;
    name := "Alice";
    email := "alice@work.com";
    city := "New York";
};

alice->show_info(); %% Alice lives in New York, email: alice@work.com
```

Quite a big example, but I don't have anything else, welp... **Later wins**: if a name collision occurs, whatever comes later in the literal takes precedence, be it another `..` or a field:

```
obj_a := @{
    x := 1;
};

obj_b := @{
    x := 2;
};

c := @{
    ..obj_a;
    ..obj_b;
};

std::puts(c.x); %% 2

d := @{
    ..obj_b;
    x := 3;
};

std::puts(d.x); %% 3
```

Only the fields you write yourself are checked for duplicates, since a merge overriding something is something you asked for. `..` only works on objects, anything else is a runtime error.

That's it for the objects! Phew... However...

# Standard Method Library (STM)

You may have noticed that before we called methods on strings, arrays, and maps too! But how? They are not some undercover objects right?! Yeah of course they are not. It's the work of something called the **Standard Method Library** or **STM** in Wi. Let's say we had a hypothetical `array` library. Typing something like:

```
a := [1, 2, 3];
array.add(a, 4);
```

Would be horrible, especially in large programs. So, when you type:

```
a->add(4);
```

Somewhere, under the hood, Wi redirects this call to a method in STM!

But why STM is separated from **STD** (**Standard Library**)? Because they are different things, **STD** is a bunch of libraries and useful **functions**, STM is a bunch of **methods for builtin types** that you access only via `->` on builtin types. If you want to read all about them check out [Wi Standard Method Library Reference](https://github.com/cyxigo/wi/wiki/Wi-Standard-Method-Library-Reference)!

Next: [Reference Types](https://github.com/cyxigo/wi/wiki/Reference-Types)
