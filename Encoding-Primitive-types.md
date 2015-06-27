In this tutorial we will take a look at all the primitive types that can be encoded in the TIER format. All of the mappings we will be using in this tutorial can be found in the `encoding.primitive` submodule. 

### Numbers 
TIER contains many different number encodings. All number encodings map from a lua number value to a particular kind of encoded number. 

```lua
local encoding = require"encoding"

local output = io.open("Numbers.dat", "wb")

--Encodes the number 23 as a 8 bit unsigned integer
encoding.encode(output, 23, primitive.uint8)

--Encodes the number 41 as a single byte.
--primitive.byte is an alias of primitive.uint8
encoding.encode(output, 41, primitive.byte)

--Encodes the number 1234 as a 16 bit unsigned integer
encoding.encode(output, 1234, primitive.uint16)

--Encodes the number 1000000 as a 32 bit unsigned integer
encoding.encode(output, 1000000, primitive.uint32)

--Encodes the number 1000_000_000_00 as a 64 bit unsigned integer
encoding.encode(output, 100000000000, primitive.uint64)

--Encodes the number -1 as a 8-bit signed integer
encoding.encode(output, -1, primitive.int8)

--Encodes the number -1000 as a 16-bit signed integer
encoding.encode(output, -1000, primitive.int16)

--Encodes the number -1000000 as a 32-bit signed integer
encoding.encode(output, -1000000, primitive.int32)

--Encodes the number -1000_000_000_00 as a 64-bit signed integer
encoding.encode(output, -100000000000, primitive.int64)

--Encodes the number pi as a 32-bit floating point number
encoding.encode(output, math.pi, primitive.float)

--Encodes the number e as a 64-bit floating point number
encoding.encode(output, math.e, primitive.double)

--There are plans for a 16 bit half float type and a 128bit quad float type.

--Variable length integers
--Encodes the number 16, 128 and 100000 as varint encoded integers.
encoding.encode(output, 16, primitive.varint)  -- uses 1 byte
encoding.encode(output, 128, primitive.varint) -- uses 2 bytes
encoding.encode(output, 100000, primitive.varint) -- uses 3 bytes

--Encodes the number -1, -128, -100000 as zig-zag varint encoded integers.
encoding.encode(output, -1, primitive.varintzz)   -- uses 1 byte
encoding.encode(output, -128, primitive.varintzz) -- uses 2 bytes
encoding.encode(output, -10000, primitive.varintzz) -- uses 3 bytes
```

Of the above number types varint and varintzz requires some additional explanation. The TIER format has the possibility of encoding integers with a variable number of bytes that depends on the value of the number. The larger the value the larger the number. The variable integer format used by TIER is the same format that is used in [Google Protocol Buffers](https://developers.google.com/protocol-buffers/docs/encoding#varints). The `varint` type is better at encoding unsigned integers and the `varintzz` can encode negative numbers more efficiently. More about variable integer encoding can be found in the [[TIER specification]] 

### Characters
```lua
local encoding  = require"encoding"
local primitive = encoding.primitive

local file = io.open("Characters.dat")
encoding:encode(file, primitive.char, "A")
encoding:encode(file, primitive.wchar, "\255a")
file:close()
```
###Strings
The following mappings map between lua strings and encoded strings or characters. 
```lua
--Characters
primitive.char   
primitive.wchar

--Strings
primitive.string
primitive.wchar
primitive.stream
```
In tier the `char` type represents a UTF-8 encoded character and a `wchar` represents a UTF-16 encoded character. The `string` type is an array of UTF-8 characters and `wstring` is an array of `UTF-16` characters. In lua all strings are represented as an byte array and the encoding is external therefore `wstrings` are represented as strings that are byte arrays with a length that is twice that of the `wstring` length. The `stream` type is an array of bytes (the bytes can be zero). It is represented as a string in Lua since that is the prefered option to store binary data in Lua. 

### Null and Void
There are maybe surprisingly two different kinds of empty values in TIER.
```lua 
primitive.void
primitive.null
```
Semantically void means "no value" and null means "nil".   

### Booleans 
The boolean value maps from a lua boolean to a encode bool.
```lua 
primitive.boolean
```
Booleans are encoded as the byte 0 for false and 1 for true.

This marks the end for this tutorial. In the next tutorial [[Encoding Lists]] it is show how we can encode arrays and lists of values. 