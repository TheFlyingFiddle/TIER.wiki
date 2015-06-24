In this tutorial we will take a look at all the primitive types that can be encoded in the TIER format. All of the mappings we will be using in this tutorial can be found in the `encoding.primitive` submodule. 

### Numbers 
TIER contains many different number encodings. All number encodings map from a lua number value to a particular kind of encoded number. 

```lua
--Fixed size Unsigned Integers:
primitive.uint8 or primitive.byte
primitive.uint16
primitive.uint32
primitive.uint64

--Fixed size Signed Integers
primitive.int8 
primitive.int16
primitive.int32
primitive.int64

--Floating point 
primitive.float
primitive.double

--There are plans for a 16 bit half float type and a 128bit quad float type.

--Variable length integers
primitive.varint
primitive.varintzz
```
Of the above number types varint and varintzz requires some additional explanation. The TIER format has the possibility of encoding integers with a variable number of bytes that depends on the value of the number. The larger the value the larger the number. The variable integer format use is the same as int [Google Protocol Buffers](https://developers.google.com/protocol-buffers/docs/encoding#varints). The `primitive.varint` type is better at encoding unsigned integers and the `primitive.varintzz` can encode negative numbers more efficiently than `primitive.varint. More about variable integer encoding can be found in the [[TIER specification]] 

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
```lua
local encoding  = require"encoding"
local primitive = encoding.primitive

local file = io.open("Characters.dat")
encoding:encode(file, primitive.char, "A")
encoding:encode(file, primitive.wchar, "\255a")
file:close()
```
###Strings and Streams
```lua
local encoding  = require"encoding"
local primitive = encoding.primitive

local file = io.open("Strings.dat")

encoding:encode(file, primitive.stream, "This is a stream")
encoding:encode(file, primitive.string, "This is a string")

--Wide chars are not that useful from a pure Lua stand point
--But can be very useful if communicating with languages
--whose string types are based on UTF-16.
encoding:encode(file, primitive.wchar, "\255a\255p\255a")

file:close()
```
### Null and Void
```lua 
local encoding  = require"encoding"
local primitive = encoding.primitive

local file = io.open("Empty.dat")
encoding:encode(file, primitive.null, nil)
encoding:encode(file, primitive.void) 
file:close()
```
### Booleans 
```lua 
local encoding  = require"encoding"
local primitive = encoding.primitive

local file = io.open("Booleans.dat")
encoding:encode(file, primitive.boolean, true)
file:close()
```

### Sub byte primitives
```lua 
local encoding  = require"encoding"
local primitive = encoding.primitive

local file = io.open("Bits.dat")
encoding:encode(file, primitive.flag, true)
encoding:encode(file, primitive.sign, 1)

encoding:encode(file, primitive.uint3, 2)
encoding:encode(file, primitive.uint7, 100)
encoding:encode(file, primitive.uint13, 1056)

encoding:encode(file, primitive.int3,  -1)
encoding:encode(file, primitive.int7,   -45)
encoding:encode(file, primitive.int13,  -1000)

file:close()
```


