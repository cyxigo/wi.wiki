# Introduction

**FFI (Foreign Function Interface)** lets you call C functions from Wi.

# Loading a library

To load a library you use the `load` statement:

```scala
load "mylib";
```

You don't need to write an extension, `.dll` or `.so` – Wi handles these extensions internally depending on the platform you're running it on.

It will search in the `foreign` folder right next to the Wi executable.

# Using Wi API

For that, check out [Wi API Reference](https://github.com/cyxigo/wi/wiki/Wi-API-Reference).
