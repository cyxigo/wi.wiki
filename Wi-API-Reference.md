## Using Wi API to create a library

If you're using Wi API to create a library, your library must have a `wi_foreign_init` function marked as `WI_FOREIGN_INIT` with `1` parameter being `wi_state_t* state`.

# `wi.h`

## Macros

### `WI_API`
Expands to:
- `#ifdef _WIN32`: `__declspec(dllexport)`
- `#else`: `   `

Used to mark all public API functions

### `WI_FOREIGN_INIT`
Expands to:
- `#ifdef _WIN32`: `__declspec(dllexport)`
- `#else`: `   `

Used to mark foreign library entry point (`wi_foreign_init`)

## Types

### `wi_real_t`
Wi's number type

### `wi_object_t`
Opaque Wi object handle

### `wi_run_result_t`
The result of running Wi code
- `WI_RUN_OK`: No errors occurred
- `WI_RUN_ERROR`: A runtime error or a compile error occurred
- `WI_RUN_ABORT`: Execution was aborted early via `wi_state_abort`

### `wi_state_t`
Opaque Wi state handle

### `wi_foreign_fn_t`
Foreign (C) function pointer, called from Wi scripts

### `wi_userdata_finalizer_fn_t`
Userdata finalizer - function called when the userdata gets collected by GC

### `wi_load_require_fn_t`
Function called in the `require` statement. Use this in a custom virtual filesystem (your app, for example). <br>
Must return Wi code

### `wi_require_exists_fn_t`
Function used to check whether a `require`d file exists, called at compile time. <br>
Must return whether a file exists

## Functions

### `wi_def_std`
Define the standard library in a state <br>
Parameters:
- `wi_state_t* state`: Wi state instance

### `wi_def_foreign`
Define a foreign (C) function in the state <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `const char* name`: Function name
- `wi_foreign_fn_t fn`: Pointer to the C function implementation
- `int arity`: Function's arity (number of arguments it expects)
- `bool is_variadic`: Whether function is variadic or not

### `wi_def_object`
Define an object in the state (global) <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `const char* name`: Object name

Returns: `wi_object_t*` Pointer to the created object

### `wi_set_field_real`
Set a real field on an object <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `wi_object_t* object`: Target object
- `const char* name`: Field name
- `wi_real_t real`: Value to set

### `wi_set_field_bool`
Set a boolean field on an object <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `wi_object_t* object`: Target object
- `const char* name`: Field name
- `bool boolean`: Value to set

### `wi_set_field_string`
Set a string field on an object <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `wi_object_t* object`: Target object
- `const char* name`: Field name
- `char* string`: Value to set

### `wi_set_field_userdata`
Set userdata as a field on an object <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `wi_object_t* object`: Target object
- `const char* field_name`: Field name
- `const char* name`: Userdata name, used for type checking
- `void* userdata`: Pointer to userdata
- `wi_userdata_finalizer_fn_t finalizer`: Userdata finalizer

### `wi_set_field_foreign`
Set a foreign (C) function as a field on an object <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `wi_object_t* object`: Target object
- `const char* name`: Field name
- `wi_foreign_fn_t fn`: Pointer to the C function implementation
- `int arity`: Function's arity (number of arguments it expects)
- `bool is_variadic`: Whether function is variadic or not

### `wi_new_state`
Create a new Wi state instance <br>
Parameters:
- `wi_conf_t conf`: Wi configuration, see `wi_conf.h` for more

Returns: `wi_state_t*` Created Wi state instance

### `wi_delete_state`
Delete a Wi state instance and free all associated memory <br>
Parameters:
- `wi_state_t* state`: Wi state instance

### `wi_state_set_require_load_fn`
Set the `require` load callback <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `wi_load_require_fn_t fn`: Load callback function

### `wi_state_set_require_exists_fn`
Set the `require` existence check callback <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `wi_require_exists_fn_t fn`: Existence check callback function

### `wi_state_set_args`
Set the command line arguments that will be available to Wi scripts via `os.args` <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int argc`: Number of arguments
- `const char** argv`: Array of argument strings

### `wi_state_print_backtrace`
Print the current call stack backtrace to `stderr` <br>
Parameters:
- `wi_state_t* state`: Wi state instance

### `wi_state_error`
Throw a runtime error in the state <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `const char* format`: `printf` format string
- `...`: Format arguments

### `wi_state_abort`
Request the state to stop execution, returning `WI_RUN_ABORT` from `wi_state_run`. Must only be called while a script is running (e.g., from a foreign (C) function). Calling it outside `wi_state_run` is undefined behavior <br>
Parameters:
- `wi_state_t* state`: Wi state instance

### `wi_state_interrupt`
Request the state to stop execution as soon as possible, returning `WI_RUN_ABORT` from `wi_state_run`. In contrast to `wi_state_abort`, this function is safe to call asynchronously (e.g., from a signal handler or another thread) <br>
Parameters:
- `wi_state_t* state`: Wi state instance

### `wi_state_run`
Execute Wi code <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `const char* file_path`: Path to the script, used for error messages
- `const char* src`: Code string

Returns: `wi_run_result_t` Run result

## Slot functions
Used in C functions to get arguments from the Wi caller and to set the return value. Slot `0` is reserved for the return value.

### `wi_slot_is_real`
Check if a slot contains a real value <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])

Returns: `bool`

### `wi_slot_is_null`
Check if a slot contains a null value <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])

Returns: `bool`

### `wi_slot_is_bool`
Check if a slot contains a boolean value <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])

Returns: `bool`

### `wi_slot_is_string`
Check if a slot contains a string value <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])

Returns: `bool`

### `wi_slot_is_userdata`
Check if a slot contains userdata <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])

Returns: `bool`

### `wi_slot_set_real`
Store a real value in a slot <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])

### `wi_slot_set_null`
Store a null value in a slot <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])

### `wi_slot_set_bool`
Store a boolean value in a slot <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])

### `wi_slot_set_string`
Store a string value in a slot <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])

### `wi_slot_set_userdata`
Store userdata in a slot <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])
- `const char* name`: Userdata name, used for type checking
- `void* userdata`: Pointer to userdata
- `wi_userdata_finalizer_fn_t finalizer`: Userdata finalizer

### `wi_slot_get_real`
Get a real value from a slot <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])

Returns: `wi_real_t` Real stored in a slot

### `wi_slot_get_bool`
Get a boolean value from a slot <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])

Returns: `bool` Boolean stored in a slot

### `wi_slot_get_string`
Get a string value from a slot <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])

Returns: `char*` String stored in a slot

### `wi_slot_get_string_len`
Get the string length from a string slot. <br>
This exists because Wi strings support the `\0` escape sequence; `strlen()` will give the wrong length <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])

Returns: `int` String length

### `wi_slot_get_userdata`
Get userdata from a slot <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])

Returns: `void*` Userdata stored in a slot

### `wi_slot_check_real`
Get a real value from a slot with type-checking <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])

Returns: `wi_real_t` Real stored in a slot

### `wi_slot_check_bool`
Get a boolean value from a slot with type-checking <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])

Returns: `bool` Boolean stored in a slot

### `wi_slot_check_string`
Get a string value from a slot with type-checking <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])

Returns: `char*` String stored in a slot

### `wi_slot_check_string_len`
Get the string length from a slot with type-checking <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])

Returns: `int` String length

### `wi_slot_check_userdata`
Get userdata from a slot with type-checking <br>
Parameters:
- `wi_state_t* state`: Wi state instance
- `int slot`: Slot index (0-[arg_count])
- `const char* name`: Userdata name, used for type checking

Returns: `void*` Userdata stored in a slot

# `wi_conf.h`

## Macros

### `WI_DEFAULT_CONF`
Expands to: `0` <br>
Default configuration (all flags disabled)

### `WI_VERSION_STRING`
Expands to: `"4.2.0-beta"` <br>
Wi version as a string

## Constants

### `WI_VERSION_MAJOR`
Value: `4`

### `WI_VERSION_MINOR`
Value: `2`

### `WI_VERSION_PATCH`
Value: `0`

### `WI_CONSTANT_MAX`
Value: `65535` <br>
Maximum number of constants in a function

### `WI_JUMP_MAX`
Value: `65535` <br>
Maximum jump offset

### `WI_LOOP_MAX`
Value: `65535` <br>
Maximum loop offset

### `WI_LOCALS_MAX`
Value: `255` <br>
Maximum number of local variables in a function

### `WI_UPVALUES_MAX`
Value: `255` <br>
Maximum number of upvalues in a function (closure)

### `WI_GC_MIN_HEAP`
Value: `10485760` <br>
Initial heap size before first collection (`10MB`)

### `WI_GC_HEAP_GROW_FACTOR`
Value: `2` <br>
Heap growth factor per garbage collection run

### `WI_CALL_FRAMES_COUNT`
Value: `16384` <br>
Maximum number of call frames

### `WI_STACK_COUNT`
Value: `65535` <br>
Maximum number of values on the VM stack

### `WI_C_CALL_STACK_MAX`
Value: `200` <br>
Maximum depth of nested `wi_state_call` and of recoveries

## Types

### `wi_conf_flag_t`
Configuration flags for the Wi state
- `WI_CONF_PRINT_CODE`: Print bytecode after compilation
- `WI_CONF_STRESS_GC`: Run garbage collection on every allocation
- `WI_CONF_LOG_GC`: Log garbage collection

### `wi_conf_t`
Configuration bitmask type

## Functions

### `wi_conf_set`
Set a configuration flag <br>
Parameters:
- `wi_conf_t* conf`: Configuration bitmask
- `wi_conf_flag_t flag`: Configuration flag

### `wi_conf_is_set`
Check if a configuration flag is set <br>
Parameters:
- `wi_conf_t* conf`: Configuration bitmask
- `wi_conf_flag_t flag`: Configuration flag

Returns: `bool`