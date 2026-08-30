# Introduction

Every language has a standard library, Wi has one too. This page is a reference to it.

| Library                                                                        | Description                  | Constants         | Functions                                                                                                                                                                                                                                                                                  |
| ------------------------------------------------------------------------------ | ---------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`base`](https://github.com/cyxigo/wi/wiki/Wi-Standard-Library-Reference#base) | Built-in global functions    |                   | `print`, `puts`, `input`, `is_main`, `exit`, `error`, `assert`, `try`, `type`, `is_real`, `is_null`, `is_bool`, `is_string`, `is_array`, `is_map`, `is_foreign`, `is_function`, `is_object`, `is_userdata`, `is_falsy`, `to_real`, `to_bool`, `to_string`, `has_field`, `fields`, `equals` |
| [`os`](https://github.com/cyxigo/wi/wiki/Wi-Standard-Library-Reference#os)     | OS utility functions         |                   | `clock`, `time`, `get_env`, `args`                                                                                                                                                                                                                                                         |
| [`io`](https://github.com/cyxigo/wi/wiki/Wi-Standard-Library-Reference#io)     | File IO functions            |                   | `open`, `close`, `write`, `read`                                                                                                                                                                                                                                                           |
| [`math`](https://github.com/cyxigo/wi/wiki/Wi-Standard-Library-Reference#math) | Math constants and functions | `E`, `PI`, `HUGE` | `abs`, `acos`, `asin`, `atan`, `ceil`, `clamp`, `cos`, `deg`, `exp`, `floor`, `mod`, `log`, `log10`, `ln`, `max`, `min`, `pow`, `rad`, `random`, `round`, `sin`, `sign` `sqrt`, `tan`                                                                                                      |

# `base`

## Functions

### `print`

Print values to the standard output **without** a trailing newline <br>
Parameters:

- `any ...args`: Values to print

### `puts`

Print values to the standard output **with** a trailing newline <br>
Parameters:

- `any ...args`: Values to print

### `input`

Read a line from standard input <br>
Parameters:

- `any ...prompt`: A prompt to print before input (up to `1`)

Returns: `string` read line, or `null` on end of input

### `is_main`

Check if current script is the main one, i.e. the script used to start program execution <br>
Returns: `bool`

### `exit`

Request the state to stop execution

### `error`

Raise a runtime error <br>
Parameters:

- `string message`: Error message

### `assert`

Raise a runtime error if the value is falsy <br>
Parameters:

- `any value`: Value to check
- `string message`: Error message

Returns: `bool`

### `try`

Safely execute an error-prone function <br>
Parameters:

- `function fn`: Function to execute
- `any ...args`: Function arguments

Returns: `object` with fields `ok`, `value`, and `error`

### `type`

Get value type <br>
Parameters:

- `any value`: Value

Returns: `string` value type

### `is_real`

Check if the value is a real value <br>
Parameters:

- `any value`: Value to check

Returns: `bool`

### `is_null`

Check if the value is a null value <br>
Parameters:

- `any value`: Value to check

Returns: `bool`

### `is_bool`

Check if the value is a bool value <br>
Parameters:

- `any value`: Value to check

Returns: `bool`

### `is_string`

Check if the value is a string <br>
Parameters:

- `any value`: Value to check

Returns: `bool`

### `is_array`

Check if the value is an array <br>
Parameters:

- `any value`: Value to check

Returns: `bool`

### `is_map`

Check if the value is a map <br>
Parameters:

- `any value`: Value to check

Returns: `bool`

### `is_foreign`

Check if the value is a foreign function <br>
Parameters:

- `any value`: Value to check

Returns: `bool`

### `is_function`

Check if the value is a function <br>
Parameters:

- `any value`: Value to check

Returns: `bool`

### `is_object`

Check if the value is an object <br>
Parameters:

- `any value`: Value to check

Returns: `bool`

### `is_userdata`

Check if the value is a userdata <br>
Parameters:

- `any value`: Value to check

Returns: `bool`

### `is_falsy`

Check if the value is falsy <br>
Parameters:

- `any value`: Value to check

Returns: `bool`

### `to_real`

Try and convert a value to a real value <br>
Parameters:

- `any value`: Value to convert

Returns: `real` converted value

### `to_bool`

Try and convert a value to a bool value <br>
Parameters:

- `any value`: Value to convert

Returns: `bool` converted value

### `to_string`

Try and convert a value to a string <br>
Parameters:

- `any value`: Value to convert

Returns: `string` converted value

### `has_field`

Check if an object has a field <br>
Parameters:

- `object obj`: Object
- `string field`: Field name

Returns: `bool`

### `fields`

Get an object's fields as a map <br>
Parameters:

- `object obj`: Object

Returns: `map` object fields

### `equals`

Deep equality check - compared to standard `==` it compares arrays, maps, and objects **structurally** and not by their reference in memory <br>
Parameters:

- `any a`: Value A
- `any b`: Value B

Returns: `bool`

# `os`

## Functions

### `clock`

Get the number of CPU seconds elapsed since the program started <br>
Returns: `real`

### `time`

Get the current Unix timestamp (seconds since epoch) <br>
Returns: `real`

### `get_env`

Get the value of an environment variable <br>
Parameters:

- `string name`: Environment variable name

Returns: `string` value, or `null` if not set

### `args`

Get the command line arguments passed to the script after the `--` <br>
Returns: `array` of string arguments

# `io`

## Functions

### `open`

Open a file for reading or writing <br>
Parameters:

- `string path`: File path
- `string mode`: File access mode (`r`/`r+`, `w`/`w+`, `a`/`a+`)

Returns: `file` handle

### `close`

Close an open file, no-op on already closed file <br>
Parameters:

- `file f`: File handle

### `write`

Write content (converted to string implicitly) to a file <br>
Parameters:

- `file f`: File handle
- `any content`: Content to write

### `read`

Read the entire file content <br>
Parameters:

- `file f`: File handle

Returns: `string` file content

# `math`

## Constants

### `E`

Value: `2.7182818284590452354`

### `PI`

Value: `3.14159265358979323846`

### `HUGE`

Value: `inf`

## Functions

### `abs`

Get the absolute value of a number <br>
Parameters:

- `real x`: Value

Returns: `real`

### `acos`

Get the arc cosine of a number, in radians <br>
Parameters:

- `real x`: Value

Returns: `real`

### `asin`

Get the arc sine of a number, in radians <br>
Parameters:

- `real x`: Value

Returns: `real`

### `atan`

Get the arc tangent of a number, in radians <br>
Parameters:

- `real x`: Value

Returns: `real`

### `ceil`

Round a number up to the nearest integer <br>
Parameters:

- `real x`: Value

Returns: `real`

### `clamp`

Clamp a number between a minimum and maximum value <br>
Parameters:

- `real x`: Value
- `real min`: Minimum value
- `real max`: Maximum value

Returns: `real`

### `cos`

Get the cosine of an angle given in radians <br>
Parameters:

- `real x`: Angle, in radians

Returns: `real`

### `deg`

Convert an angle from radians to degrees <br>
Parameters:

- `real x`: Angle, in radians

Returns: `real` angle, in degrees

### `exp`

Get `e` raised to the given power <br>
Parameters:

- `real x`: Exponent

Returns: `real`

### `floor`

Round a number down to the nearest integer <br>
Parameters:

- `real x`: Value

Returns: `real`

### `mod`

Get the floating-point remainder of `a / b` <br>
Parameters:

- `real a`: Dividend
- `real b`: Divisor

Returns: `real`

### `log`

Get the logarithm of a value with the given base <br>
Parameters:

- `real value`: Value
- `real base`: Logarithm base

Returns: `real`

### `log10`

Get the base-10 logarithm of a value <br>
Parameters:

- `real x`: Value

Returns: `real`

### `ln`

Get the natural logarithm (base `e`) of a value <br>
Parameters:

- `real x`: Value

Returns: `real`

### `max`

Get the largest of the given values <br>
Parameters:

- `real ...values`: Values to compare (at least one)

Returns: `real`

### `min`

Get the smallest of the given values <br>
Parameters:

- `real ...values`: Values to compare (at least one)

Returns: `real`

### `pow`

Raise a number to the given power <br>
Parameters:

- `real base`: Base
- `real exp`: Exponent

Returns: `real`

### `rad`

Convert an angle from degrees to radians <br>
Parameters:

- `real x`: Angle, in degrees

Returns: `real` angle, in radians

### `random`

Get a pseudo-random number in the range `[0, 1)` <br>
Returns: `real`

### `round`

Round a number to the nearest integer <br>
Parameters:

- `real x`: Value

Returns: `real`

### `sin`

Get the sine of an angle given in radians <br>
Parameters:

- `real x`: Angle, in radians

Returns: `real`

### `sign`

Get the sign of a number <br>
Parameters:

- `real x`: Value

Returns: `real` `1` if positive, `-1` if negative, or `0` if zero

### `sqrt`

Get the square root of a number <br>
Parameters:

- `real x`: Value

Returns: `real`

### `tan`

Get the tangent of an angle given in radians <br>
Parameters:

- `real x`: Angle, in radians

Returns: `real`
