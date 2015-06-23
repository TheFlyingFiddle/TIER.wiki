In this tutorial we will take a look at all the primitive types that can be encoded in the TIER format. All of the mappings we will be using in this tutorial can be found in the `encoding.primitive` submodule. 

### Numbers 
There are a large variety of different number encodings. 
```lua 
local encoding  = require"encoding"
local primitive = encoding.primitive

local file = io.open("Numbers.dat")
encoding:encode(file, primitive.byte, 0)   
encoding:encode(file, primitive.int16, 1)  
encoding:encode(file, primitive.int32, 2)
encoding:encode(file, primitive.int64, 3)
encoding:encode(file, primitive.uin16, 4)
encoding:encode(file, primitive.uint32, 5)
encoding:encode(file, primitive.uint64, 6)
encoding:encode(file, primitive.float, 7)
encoding:encode(file, primitive.double, 8)
encoding:encode(file, primitive.varint, 9)
encoding:encode(file, primitive.varintzz, 10)

file:close()
```

### Characters 
### Null and Void
### Booleans 

