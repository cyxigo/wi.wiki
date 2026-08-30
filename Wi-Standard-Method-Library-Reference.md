# Introduction

This page mirrors [Standard Library Reference](https://github.com/cyxigo/wi/wiki/Wi-Standard-Library-Reference), but for **Standard Method Library**.

| Type                                                                                      | Methods                                                                                                                                                                   |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`string`](https://github.com/cyxigo/wi/wiki/Wi-Standard-Method-Library-Reference#string) | `sub`, `upper`, `lower`, `trim`, `has`, `index_of`, `starts_with`, `ends_with`, `compare`, `replace`, `split`, `reverse`, `each`, `select`, `where`                       |
| [`array`](https://github.com/cyxigo/wi/wiki/Wi-Standard-Method-Library-Reference#array)   | `copy`, `clear`, `capacity`, `count`, `reverse`, `reversed`, `add`, `has`, `index_of`, `remove`, `remove_at`, `pop`, `concat`, `slice`, `each`, `select`, `where`, `sort` |
| [`map`](https://github.com/cyxigo/wi/wiki/Wi-Standard-Method-Library-Reference#map)       | `copy`, `clear`, `capacity`, `count`, `keys`, `values`, `has`, `get_or_default`, `remove`, `each`, `select`, `where`                                                      |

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

### `index_of`

Get the index of the first occurrence of a substring in a string <br>
Parameters:

- `string str`: String
- `string target`: Substring to search for

Returns: `real` index of the substring, or `-1` if not found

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

### `compare`

Check if a string is **lexicographically** less than another <br>
Parameters:

- `string a`: String A
- `string b`: String B

Returns: `bool` whether `a` sorts before `b`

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

### `each`

Call a function for each character in a string <br>
Parameters:

- `string str`: String
- `function fn`: Function called with `(char)` for each character

### `select`

Create a new string by transforming each character with a function <br>

- `string str`: String
- `function fn`: Function called with `(char)` for each character, its return value is concatenated to the result string, return value **must** be a string

Returns: `string` new string of transformed characters

### `where`

Create a new string containing only the characters for which a function returns a truthy value <br>
Parameters:

- `string str`: String
- `function fn`: Function called with `(char)` for each character

Returns: `string` new string for which `fn` returned truthy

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

### `index_of`

Get the index of the first occurrence of a value in an array <br>
Parameters:

- `array arr`: Array
- `any value`: Value to search for

Returns: `real` index of the value, or `-1` if not found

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

### `select`

Create a new array by transforming each item with a function <br>
Parameters:

- `array arr`: Array
- `function fn`: Function called with `(item)` for each item, its return value is added to the result array

Returns: `array` new array of transformed items

### `where`

Create a new array containing only the items for which a function returns a truthy value <br>
Parameters:

- `array arr`: Array
- `function fn`: Function called with `(item)` for each item

Returns: `array` new array of items for which `fn` returned truthy

### `sort`

Sort an array **in place** using a comparator function <br>
Parameters:

- `array arr`: Array
- `function fn`: Function called with `(a, b)` for each comparison, should return truthy if `a` should be ordered before `b`

Returns: `array` the same array, sorted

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

### `select`

Create a new map by transforming each key and value with functions <br>
Parameters:

- `map m`: Map
- `function key_fn`: Function called with `(key)` for each entry, its return value becomes the new key
- `function value_fn`: Function called with `(value)` for each entry, its return value becomes the new value

Returns: `map` new map of transformed entries

### `where`

Create a new map containing only the entries for which a function returns a truthy value <br>
Parameters:

- `map m`: Map
- `function fn`: Function called with `(key, value)` for each entry

Returns: `map` new map of entries for which `fn` returned truthy
