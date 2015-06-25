This tutorial show how to encode value references. The mapping we will be focusing on in this tutorial is `standard.object` which is located in the `encoding.standard` submodule. 

Unlike many other popular encoding formats TIER supports encoding of value references. When encoding the **same value** as a reference, the full value will only be encoded the first time, after the first time values will instead be encoded as references to that first encoded value. A reference mapping is an aggregate mapping that uses a single type mapping to encode and decode the full values of a particular type. The type mapping can be any kind of mapping excluding another reference mapping. A reference to a reference does not make any sense in TIER.

Encoding references has two primary purposes. The first is to make it possible to encode data structures that can  contain cycles, such as graphs. The second is to save space by only encoding the same value a single time in the encoded stream. The first case will not be covered in this tutorial, instead it's covered in the [[Encoding Cyclic Data]] tutorial. 

**Creation**
```lua
--Creates a reference mapping
--mapping a mapping for a type we want to encode
          as a reference
standard.object(mapping)
```

**Usage Examples**
```lua
local encoding  = require"encoding"
local standard  = encoding.standard
local primitive = encoding.primitive

local unique_integers = standard.object(primitive.int32)

```