# Introduction

This page mirrors [Standard Library Reference](https://github.com/cyxigo/wi/wiki/Wi-Standard-Library-Reference), but for **Standard Method Library**.

| Type                                                                                      | Methods                                                                                                                            |
| ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| [`string`](https://github.com/cyxigo/wi/wiki/Wi-Standard-Method-Library-Reference#string) | `sub`, `upper`, `lower`, `trim`, `has`, `starts_with`, `ends_with`, `replace`, `split`, `reverse`                                  |
| [`array`](https://github.com/cyxigo/wi/wiki/Wi-Standard-Method-Library-Reference#array)   | `copy`, `clear`, `capacity`, `count`, `reverse`, `reversed`, `add`, `has`, `remove`, `remove_at`, `pop`, `concat`, `slice`, `each` |
| [`map`](https://github.com/cyxigo/wi/wiki/Wi-Standard-Method-Library-Reference#map)       | `copy`, `clear`, `capacity`, `count`, `keys`, `values`, `has`, `get_or_default`, `remove`, `each`                                  |

# `string`

## Methods

### `sub`
Get a substring <br>
Parameters:
- `string str`: String
- `real start`: Start index, inclusive
- `real end`: End index, exclusive

Returns: `string` substring from `start` to `end`

### `upper`
Convert a string to uppercase <br>
Parameters:
- `string str`: String

Returns: `string` <br>
Note: is **not** UTF-8 aware (will only work on ASCII, everything else - no op)

### `lower`
Convert a string to lowercase <br>
Parameters:
- `string str`: String

Returns: `string` <br>
Note: is **not** UTF-8 aware (will only work on ASCII, everything else - no op)

### `trim`
Remove leading and trailing whitespace from a string <br>
Parameters:
- `string str`: String

Returns: `string`

### `has`
Check if a string contains a substring <br>
Parameters:
- `string str`: String
- `string target`: Substring to search for

Returns: `bool`

### `starts_with`
Check if a string starts with a prefix <br>
Parameters:
- `string str`: String
- `string prefix`: Prefix to check for

Returns: `bool`

### `ends_with`
Check if a string ends with a suffix <br>
Parameters:
- `string str`: String
- `string suffix`: Suffix to check for

Returns: `bool`

### `replace`
Replace all occurrences of a substring with another string <br>
Parameters:
- `string str`: String
- `string old`: Substring to replace
- `string new`: Replacement string

Returns: `string`

### `split`
Split a string by a separator <br>
Parameters:
- `string str`: String
- `string sep`: Separator

Returns: `array` of `string` parts

### `reverse`
Reverse a string <br>
Parameters:
- `string str`: String

Returns: `string`

# `array`

## Methods

### `copy`
Create a shallow copy of an array <br>
Parameters:
- `array arr`: Array

Returns: `array` copy

### `clear`
Remove all the items from an array <br>
Parameters:
- `array arr`: Array

### `capacity`
Get the current item capacity of an array <br>
Parameters:
- `array arr`: Array

Returns: `real`

### `count`
Get the number of the items in an array <br>
Parameters:
- `array arr`: Array

Returns: `real`

### `reverse`
Reverse an array <br>
Parameters:
- `array arr`: Array

Returns: `array` the same array, reversed

### `reversed`
Get a new array with the items in reverse order <br>
Parameters:
- `array arr`: Array

Returns: `array` new reversed array

### `add`
Add a value to the end of an array <br>
Parameters:
- `array arr`: Array
- `any value`: Value to add

Returns: `any` the added value

### `has`
Check if an array contains a value <br>
Parameters:
- `array arr`: Array
- `any value`: Value to search for

Returns: `bool`

### `remove`
Remove the first occurrence of a value from an array <br>
Parameters:
- `array arr`: Array
- `any value`: Value to remove

Returns: `bool` whether a value was found and removed

### `remove_at`
Remove the item at the given index <br>
Parameters:
- `array arr`: Array
- `real index`: Index to remove

Returns: `any` the removed value

### `pop`
Remove the last item of an array <br>
Parameters:
- `array arr`: Array

Returns: `any` the removed value

### `concat`
Concatenate multiple arrays into a new array <br>
Parameters:
- `array ...arrays`: Arrays to concatenate

Returns: `array` new concatenated array

### `slice`
Get a slice of an array <br>
Parameters:
- `array arr`: Array
- `real start`: Start index, inclusive
- `real end`: End index, exclusive

Returns: `array` new array containing the items from `start` to `end`

### `each`
Call a function for each item in an array <br>
Parameters:
- `array arr`: Array
- `function fn`: Function called with `(item)` for each item

# `map`

## Methods

### `copy`
Create a shallow copy of a map <br>
Parameters:
- `map m`: Map

Returns: `map` copy

### `clear`
Remove all the entries from a map <br>
Parameters:
- `map m`: Map

### `capacity`
Get the current entry capacity of a map <br>
Parameters:
- `map m`: Map

Returns: `real`

### `count`
Get the number of live entries in a map <br>
Parameters:
- `map m`: Map

Returns: `real`

### `keys`
Get all the keys in a map <br>
Parameters:
- `map m`: Map

Returns: `array` of keys

### `values`
Get all the values in a map <br>
Parameters:
- `map m`: Map

Returns: `array` of values

### `has`
Check if a map has a key <br>
Parameters:
- `map m`: Map
- `any key`: Key to check for

Returns: `bool`

### `get_or_default`
Get a value from a map, or a default value if the key is not present <br>
Parameters:
- `map m`: Map
- `any key`: Key to look up
- `any default`: Value to return if the key is not present

Returns: `any`

### `remove`
Remove a key from a map <br>
Parameters:
- `map m`: Map
- `any key`: Key to remove

Returns: `bool` whether the key existed and was removed

### `each`
Call a function for each entry in a map <br>
Parameters:
- `map m`: Map
- `function fn`: Function called with `(key, value)` for each entry
