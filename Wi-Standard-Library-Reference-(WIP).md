# Introduction

Every language has a standard library, Wi has one too. This page is a reference to it. 

# `base` (built-in globals)

## Functions

### `print`
Print values to the standard output <br>
Parameters:
- `any ...args`: Values to print

### `input`
Read a line from standard input <br>
Returns: `string` read line, or `null` on end of input

### `load_foreign`
Load foreign library <br>
Parameters:
- `string path`: Foreign library path (relative to `foreign` folder)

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