This tutorial shows how to encode arrays and lists of value in the TIER format. The mappings we will be using in this tutorial are `standard.array` and `standard.list` these are found in the `encoding.standard` submodule.

###Arrays
In TIER an array is a fixed size sequence of items. Unlike primitive types such as `primitive.int32` there does not exist a single array mapping. 

Examples:
```lua
local encoding  = require"encoding"
local primitive = encoding.primitive
local standard  = encoding.standard

local int32_array_mapping = standard.array(10, primitive.int32)
local int_array = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 }

local string_array_mapping = standard.array(5, primitive.string)
local string_array = { "Looking up", "Looking down", "Looking left", "Looking right", "Out of sight" }

local float_matrix_mapping = standard.array(3, standard.array(3, primitive.float))
local float_matrix = 
{
   { 1, 0, 0 },
   { 0, 1, 0 },
   { 0, 0, 1 }
}
```
