This tutorial show how to encode values that retains their own identity during the encoding process. The mapping we will be focusing on in this tutorial is `standard.object` which is located in the `encoding.standard` submodule. 

In many programing languages there exist the concept of a reference type. A reference type is a type where 

**Creation**
```lua
--Creates an object mapping
--mapping is any mapping for the items that we want to retain
          identity during encoding and decoding.
standard.object(mapping)
```

**Usage Examples**
```lua
local encoding  = require"encoding"
local standard  = encoding.standard
local primitive = encoding.primitive

local unique_integers = standard.object(primitive.int32)

```