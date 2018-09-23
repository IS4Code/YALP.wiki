The main features of _YALP_ are concentrated in the Lua API. It offers 3 packages for various purposes, and also a couple of new functions in standard Lua packages.

By default, the additional packages are not loaded into the global environment, and are to be used via the standard Lua package system, loaded by their name (from the preload table):

```lua
local interop = require "interop"
interop.native.print("Hello world!")
```

This has the advantage of better code isolation, slighly faster access (local vs. global variable), and lazy loading. Some packages like `interop` may also perform a lot of actions in their loading procedure.

_YALP_ provides these new packages:

* [`interop`](interop)
* [`timer`](timer)
* [`remote`](remote)

## Other additions

#### `print(...)`
`print` behaves the same as in standard Lua, but uses the `logprintf` plugin API function.

#### `take(num, func, ...)`
Calls `func(...)`, expecting `num` results. Since some functions in the Lua API are optimized based on the number of return values, it is necessary to provide a method to specify this number explicitly. If the call returns less than `num` results, the rest is filled with `nil`s.

#### `bind(func, ...)`
Binds a function to a variable number of fixed arguments, and returns a new function which, when called, passes the original arguments as well as the new ones to `func`.

#### `async(func, ...)`
Creates a new coroutine and runs `func` within it, passing all arguments to the function. The function is expected to yield values `reg, ...`, and `async` calls `reg(cont, ...)`, where `cont` is a continuation function that resumes the coroutine.

#### `import(...)`
Traverses all available local variables in the currently executing function, and if some of them are `nil`, they are assigned based on their name from tables passed to `import`.

```lua
local print
import(_G)
assert(print == _G.print)
```

#### `argcheck(arg, type [, pos])`
Attempts to match `arg` against type `type` (or convert to if possible). `type` may be any Lua type string, as well as `integer` or `float`. The conversion follows standard Lua conversion rules (i.e. a numeric string can be converted to a number, and number can be converted to a string).

If the types don't match, an error is raised from the caller function. `pos` specifies the index of the argument in the caller function (if it is not specified, the function tries to find it based on the value).

#### `optcheck(val, arg [, pos])`
If `val` is `nil`, raise an "invalid option" error for the argument `arg` (on position `pos` in the caller function). Otherwise, returns `val`.

#### `map(func, ...)`
Calls `func(x)` for every argument `x` in `...`, and replaces `x` with the values returned from `func` (may be zero or multiple). `func` is allowed to yield. This function uses return value optimizaion, so `func` may not be called for all values.

#### `table.clear(t)`
Removes all elements from `t`. Metamethods may be invoked.

#### `table.copy(from, to)`
Copies the table contents from `from` to `to`. Metamethods may be invoked.

#### `debug.numresults([level])`
Returns the number of return values expected by the caller of a function at `level` (default is 1).