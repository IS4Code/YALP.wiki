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
