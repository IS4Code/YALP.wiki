These functions are located in the [`interop`](interop) package.

## Native
#### `getnative(name [, fast])`
Looks for a native function exported to Pawn scripts by its name. If the function is found, it is returned as a callable Lua function. Using the `native` table is prefered over this.

Passing `true` as `fast` switches to an alternate calling mode for the function, which does not include advanced marshalling options that requires allocation of additional structures. This disables the possibility of using strings, tables and buffers when calling the function.

#### `native`
This table can be used to retrieve and cache Pawn functions based on their name. When an element with a specific key is requested, `getnative` is called to retrieve the native function, and it also stores the result in the table so that the lookup is quicker next time it is used. The default values for the parameters of `getnative` can be changed with `nativeopts`.

```lua
interop.native.SendClientMessageToAll(-1, "Hello world!)
```

#### `vacall(func, ...)`
Returns a function which, when called, calls `func` passing the original arguments to `vacall` unchanged, and the new arguments are copied to the AMX heap and transformed to their offsets (if primitive). The results from `func` are returned, followed with the values from the heap converted back to Lua based on their original types.

This is the prefered way of calling Pawn native functions which are variadic or have reference parameters at the end.

```lua
local x, y, z = interop.vacall(interop.native.GetPlayerPos, interop.asnone, playerid)(0.0, 0.0, 0.0)
```

#### `sleep(cont, value)`
Terminates the current public function with an error representing the Pawn `sleep` instruction. If `value` is a function, it is called to obtain the sleep argument, or if it is a primitive value, it is used as the argument. A continuation function `cont` will be registered and stored in the AMX machine. When the host tries to resume the code, the continuation will be called.

#### `nativeopts([fast])`
Changes the arguments the loader function for the `native` table uses for native function lookup. The meaning of the arguments is the same as for `getnative`.

#### `marshal(...)`
Converts each argument in the argument list into a light userdata that mimics how arguments are marshalled when calling a native function. Only simple types are supported (numbers, booleans and light userdata), `nil` is ignored in trailing position.

#### `natives()`
Return an iterator function that goes through all native functions known to the script (both cached and yet uncached) and returns the name of each function and the index of its batch (plugins usually register functions in batches, thus the same batch index can be used to group similar functions together).

The order of the returned functions is unspecified. The generic `for` can be used to easily iterate the result:

```lua
for name, batch in interop.natives() do
  print(name, batch)
end
```

#### `numnatives()`
Returns the number of natives that are returned from `natives()`.

## Public
#### `public`
This table is browsed every time a public function is looked for. If a function is found in this table, it gets assigned an index which is reported back to AMX.

## Memory
#### `newbuffer(size [, zero])`
Creates a new buffer with `size` cells. If `zero` is true (it is by default), the contents are zeroed.

#### `tobuffer(...)`
Converts all arguments passed to this function to buffers, and returns them. The buffers are independent, with their contents are determined based on the marshalling of values between Lua and Pawn.

#### `tocbuffer(...)`
Same as `tobuffer`, but the buffer is read-only.

#### `span(buffer, start [, length [, const]])`
Creates a buffer pointing to range of cells inside a specific buffer. `start` is 1-based; the buffer is read-only if `const` is true.

#### `struct(...)`
Creates a single cell buffer holding all arguments, and returns spans to it specifying the range of each argument in the buffer.

#### `heap`
A special buffer representing the heap of the AMX machine used by the package. Its size might change depending on the allocations.

#### `heapalloc(size [, zero])`
Like `newbuffer`, but the allocated memory is located inside the AMX heap. A span to the newly allocated section is returned.

#### `heapfree(mem)`
Frees the memory after `mem` in the AMX heap. `mem` can be a buffer pointing to the heap, or a light userdata specifying the offset in the heap. Returns `true` if successful, `false` otherwise.

#### `toheap(...)`
Like `tobuffer`, but the memory is taken from the AMX heap.

#### `heapargs(...)`
Stores all arguments into the AMX heap and returns their offsets (as light userdata).

## Conversions
These functions expect a light userdata parameter obtained as a result of calling a native function, or as an argument to a public function.

#### `asnone(value)`
Doesn't return any value.

#### `asnil(value)`
Returns `nil`. The number of returned values makes a difference in functions like `vacall`, `bind`, or `map`.

#### `asinteger(value)`
The value is interpreted as a 32-bit signed integer.

#### `asuinteger(value)`
The value is interpreted as a 32-bit unsigned integer.

#### `asboolean(value)`
The value is interpreted as a boolean value, returning `true` for a non-zero value.

#### `asfloat(value)`
The value is interpreted as a 32-bit float.

#### `asoffset(value)`
The value is interpreted as a byte-offset into a cell array. It is divided by 4 and added to 1 to form a Lua index.

#### `ashandle(value)`
The value is interpreted as an opaque handle to a resource. `nil` is returned for 0, and other values are returned unchanged.

#### `asstring(value)`
The value is interpreted as an offset to the AMX memory. If valid, the memory block is converted to a string. `nil` is returned for an invalid offset.

#### `asbuffer(value)`
The value is interpreted as an offset to the AMX memory. A new buffer is created to hold the cells that correspond to a string in the memory.

### Notes for [GCA](https://github.com/IllidanS4/PawnPlus/wiki/Guidelines,-conventions,-and-assumptions-about-the-AMX-API-intended-for-consumers-and-extenders)-compliant code
`asstring` and `asbuffer` use `amx_GetAddr` and `amx_StrLen` to find the pointer and length of the block in memory. It is possible to extend the AMX memory space by hooking the corresponding functions.

## Strings
#### `getstring(buffer, offset [, length])`
Returns a Pawn string located in the specified buffer.

#### `setstring(buffer, string, offset [, length])`
Stores a Pawn string into the specified buffer.

#### `tocellstring(string)`
Converts a string to an unpacked cell string and stores it in a buffer. The null character is stored as `0xFFFF00`.

## Tags
#### `tagof(...)`
Converts the arguments to their AMX tag codes. If the argument is a string, it will be used as the tag name for the tag. If it is another value, the resulting name will be "Float" for a floating-point number or "bool" for a boolean. If the argument is a table, it must contain elements with the same tag.

#### `tagname(...)`
Converts each tag code in the arguments to its name. The result can be used for comparisons and conditional conversions.