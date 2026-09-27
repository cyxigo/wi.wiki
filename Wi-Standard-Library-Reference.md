# Introduction

Every language has a standard library, Wi has one too. This page is a reference to it.

| Module name                                                                    | Description                  | Constants                          | Functions                                                                                                                                                                                                                                                                                        |
| ------------------------------------------------------------------------------ | ---------------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`std`](https://github.com/cyxigo/wi/wiki/Wi-Standard-Library-Reference#std)   | Base, core functions         |                                    | `print`, `puts`, `input`, `ismain`, `exit`, `gc`, `memoryused`, `error`, `assert`, `try`, `type`, `isreal`, `isnull`, `isbool`, `isstring`, `isarray`, `ismap`, `isforeign`, `isfunction`, `isobject`, `isuserdata`, `isfalsy`, `real`, `bool`, `string`, `char`, `hasfield`, `fields`, `equals` |
| [`os`](https://github.com/cyxigo/wi/wiki/Wi-Standard-Library-Reference#os)     | OS utility functions         |                                    | `clock`, `monotonic`, `time`, `date`, `setenv`, `getenv`, `args`, `system`, `remove`, `rename`, `isdir`, `cwd`, `mkdir`, `listdir`, `sleep`                                                                                                                                                      |
| [`io`](https://github.com/cyxigo/wi/wiki/Wi-Standard-Library-Reference#io)     | File IO functions            | `SEEK_SET`, `SEEK_CUR`, `SEEK_END` | `exists`, `open`, `close`, `flush`, `write`, `read`, `writebytes`, `readbytes`, `seek`                                                                                                                                                                                                           |
| [`math`](https://github.com/cyxigo/wi/wiki/Wi-Standard-Library-Reference#math) | Math constants and functions | `E`, `PI`, `HUGE`                  | `abs`, `acos`, `asin`, `atan`, `atan2`, `ceil`, `clamp`, `cos`, `deg`, `exp`, `floor`, `mod`, `log`, `log10`, `ln`, `max`, `min`, `pow`, `rad`, `seed`, `random`, `round`, `sin`, `sign`, `sqrt`, `tan`                                                                                          |

# `std`

## Functions

### `print`

Print values to the standard output **without** a trailing newline  
Parameters:

- `any ...args`: Values to print

### `puts`

Print values to the standard output **with** a trailing newline  
Parameters:

- `any ...args`: Values to print

### `input`

Read a line from standard input  
Parameters:

- `any ...prompt`: A prompt to print before input (up to `1`)

Returns: `string` read line, or `null` on end of input

### `ismain`

Check if current script is the main one, i.e. the script used to start program execution  
Returns: `bool`

### `exit`

Request the state to stop execution  
Parameters:

- `real exit_code`: Optional exit code returned to the embedding host program (defaults to `0`)

### `gc`

Force a major garbage collection cycle

### `memoryused`

Get the total number of bytes currently allocated by the garbage collector  
Returns: `real`

### `error`

Raise a runtime error  
Parameters:

- `string message`: Error message

### `assert`

Raise a runtime error if the value is falsy  
Parameters:

- `any value`: Value to check
- `string message`: Error message

Returns: `bool`

### `try`

Safely execute an error-prone function  
Parameters:

- `function fn`: Function to execute
- `any ...args`: Function arguments

Returns: `object` with fields `ok`, `value`, and `error`

### `type`

Get value type  
Parameters:

- `any value`: Value

Returns: `string` value type

### `isreal`

Check if the value is a real value  
Parameters:

- `any value`: Value to check

Returns: `bool`

### `isnull`

Check if the value is a null value  
Parameters:

- `any value`: Value to check

Returns: `bool`

### `isbool`

Check if the value is a bool value  
Parameters:

- `any value`: Value to check

Returns: `bool`

### `isstring`

Check if the value is a string  
Parameters:

- `any value`: Value to check

Returns: `bool`

### `isarray`

Check if the value is an array  
Parameters:

- `any value`: Value to check

Returns: `bool`

### `ismap`

Check if the value is a map  
Parameters:

- `any value`: Value to check

Returns: `bool`

### `isforeign`

Check if the value is a foreign function  
Parameters:

- `any value`: Value to check

Returns: `bool`

### `isfunction`

Check if the value is a function  
Parameters:

- `any value`: Value to check

Returns: `bool`

### `isobject`

Check if the value is an object  
Parameters:

- `any value`: Value to check

Returns: `bool`

### `isuserdata`

Check if the value is a userdata  
Parameters:

- `any value`: Value to check

Returns: `bool`

### `isfalsy`

Check if the value is falsy  
Parameters:

- `any value`: Value to check

Returns: `bool`

### `real`

Try and convert a value to a real value  
Parameters:

- `any value`: Value to convert

Returns: `real` converted value

### `bool`

Try and convert a value to a bool value  
Parameters:

- `any value`: Value to convert

Returns: `bool` converted value

### `string`

Try and convert a value to a string  
Parameters:

- `any value`: Value to convert

Returns: `string` converted value

### `char`

Convert a codepoint to a one-character string  
Parameters:

- `real codepoint`: Unicode codepoint

Returns: `string`

### `hasfield`

Check if an object has a field  
Parameters:

- `object obj`: Object
- `string field`: Field name

Returns: `bool`

### `fields`

Get an object's fields as a map  
Parameters:

- `object obj`: Object

Returns: `map` object fields

### `equals`

Deep equality check - compared to standard `==` it compares arrays, maps, and objects **structurally** and not by their reference in memory  
Parameters:

- `any a`: Value A
- `any b`: Value B

Returns: `bool`

# `os`

## Functions

### `clock`

Get the number of CPU seconds elapsed since the program started  
Returns: `real`

### `monotonic`

Get the number of seconds elapsed on a monotonic clock, unaffected by system clock changes  
Returns: `real`

### `time`

Get the current Unix timestamp (seconds since epoch)  
Returns: `real`

### `date`

Break a Unix timestamp down into its date/time components
Parameters:

- `real timestamp`: Unix timestamp (seconds since epoch)

Returns: `object` with fields `year`, `month`, `day`, `hour`, `minute`, `second`, `weekday`

### `setenv`

Set the value of an environment variable  
Parameters:

- `string name`: Environment variable name
- `string value`: Value to set
- `bool overwrite`: Whether to overwrite an existing value

Returns: `bool` whether the variable was set

### `getenv`

Get the value of an environment variable  
Parameters:

- `string name`: Environment variable name

Returns: `string` value, or `null` if not set

### `args`

Get the command line arguments passed to the script after the `--`  
Returns: `array` of string arguments

### `system`

Run a system shell command  
Parameters:

- `string command`: Command to run

Returns: `real` exit code

### `remove`

Remove a file  
Parameters:

- `string path`: File path

Returns: `bool` whether the file was removed

### `rename`

Rename (or move) a file  
Parameters:

- `string old`: Current file path
- `string new`: New file path

Returns: `bool` whether the rename succeeded

### `isdir`

Check if a path is a directory  
Parameters:

- `string path`: Path

Returns: `bool`

### `cwd`

Get the current working directory  
Returns: `string`

### `mkdir`

Create a directory  
Parameters:

- `string path`: Directory path

Returns: `bool` whether the directory was created

### `listdir`

List the entries in a directory  
Parameters:

- `string path`: Directory path

Returns: `array` of string entry names

### `sleep`

Sleep for a number of milliseconds  
Parameters:

- `real ms`: Milliseconds to sleep

# `io`

## Constants

### `SEEK_SET`

Seek from the beginning of the file

### `SEEK_CUR`

Seek from the current position

### `SEEK_END`

Seek from the end of the file

## Functions

### `exists`

Check if a file exists  
Parameters:

- `string path`: File path

Returns: `bool`

### `open`

Open a file for reading or writing  
Parameters:

- `string path`: File path
- `string mode`: File access mode (`r`/`r+`, `w`/`w+`, `a`/`a+`)

Returns: `file` handle

### `close`

Close an open file, no-op on already closed file  
Parameters:

- `file f`: File handle

### `flush`

Flush a file's write buffer to disk  
Parameters:

- `file f`: File handle

### `write`

Write content (converted to string implicitly) to a file  
Parameters:

- `file f`: File handle
- `any content`: Content to write

### `read`

Read the entire file content  
Parameters:

- `file f`: File handle

Returns: `string` file content

### `writebytes`

Write an array of raw bytes to a file  
Parameters:

- `file f`: File handle
- `array bytes`: Array of byte values (`0`-`255`)

### `readbytes`

Read the entire file content as raw bytes  
Parameters:

- `file f`: File handle

Returns: `array` of byte values (`0`-`255`)

### `seek`

Move a file's read/write position  
Parameters:

- `file f`: File handle
- `real offset`: Offset to seek to
- `real whence`: Seek origin (`io::SEEK_SET`, `io::SEEK_CUR`, or `io::SEEK_END`)

Returns: `real` new absolute position in the file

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

Get the absolute value of a number  
Parameters:

- `real x`: Value

Returns: `real`

### `acos`

Get the arc cosine of a number, in radians  
Parameters:

- `real x`: Value

Returns: `real`

### `asin`

Get the arc sine of a number, in radians  
Parameters:

- `real x`: Value

Returns: `real`

### `atan`

Get the arc tangent of a number, in radians  
Parameters:

- `real x`: Value

Returns: `real`

### `atan2`

Get the arc tangent of `y / x`, using the signs of both arguments to determine the correct quadrant, in radians  
Parameters:

- `real y`: Y value
- `real x`: X value

Returns: `real`

### `ceil`

Round a number up to the nearest integer  
Parameters:

- `real x`: Value

Returns: `real`

### `clamp`

Clamp a number between a minimum and maximum value  
Parameters:

- `real x`: Value
- `real min`: Minimum value
- `real max`: Maximum value

Returns: `real`

### `cos`

Get the cosine of an angle given in radians  
Parameters:

- `real x`: Angle, in radians

Returns: `real`

### `deg`

Convert an angle from radians to degrees  
Parameters:

- `real x`: Angle, in radians

Returns: `real` angle, in degrees

### `exp`

Get `e` raised to the given power  
Parameters:

- `real x`: Exponent

Returns: `real`

### `floor`

Round a number down to the nearest integer  
Parameters:

- `real x`: Value

Returns: `real`

### `mod`

Get the floating-point remainder of `a / b`  
Parameters:

- `real a`: Dividend
- `real b`: Divisor

Returns: `real`

### `log`

Get the logarithm of a value with the given base  
Parameters:

- `real value`: Value
- `real base`: Logarithm base

Returns: `real`

### `log10`

Get the base-10 logarithm of a value  
Parameters:

- `real x`: Value

Returns: `real`

### `ln`

Get the natural logarithm (base `e`) of a value  
Parameters:

- `real x`: Value

Returns: `real`

### `max`

Get the largest of the given values
Parameters:

- `real ...values`: Values to compare (at least two)

Returns: `real`

### `min`

Get the smallest of the given values
Parameters:

- `real ...values`: Values to compare (at least two)

Returns: `real`

### `pow`

Raise a number to the given power  
Parameters:

- `real base`: Base
- `real exp`: Exponent

Returns: `real`

### `rad`

Convert an angle from degrees to radians  
Parameters:

- `real x`: Angle, in degrees

Returns: `real` angle, in radians

### `seed`

Seed the pseudo-random number generator  
Parameters:

- `real x`: Seed value

### `random`

Get a pseudo-random number  
Parameters:

- `real min`: Optional inclusive lower bound (must be given together with `max`)
- `real max`: Optional inclusive upper bound (must be given together with `min`)

Returns: `real` a number in `[0, 1)` when called with no arguments, or a random integer in `[min, max]` when bounds are given

### `round`

Round a number to the nearest integer, or to a given number of decimal places  
Parameters:

- `real x`: Value
- `real decimals`: Optional number of decimal places to round to (up to `1`)

Returns: `real`

### `sin`

Get the sine of an angle given in radians  
Parameters:

- `real x`: Angle, in radians

Returns: `real`

### `sign`

Get the sign of a number  
Parameters:

- `real x`: Value

Returns: `real` `1` if positive, `-1` if negative, or `0` if zero

### `sqrt`

Get the square root of a number  
Parameters:

- `real x`: Value

Returns: `real`

### `tan`

Get the tangent of an angle given in radians  
Parameters:

- `real x`: Angle, in radians

Returns: `real`
