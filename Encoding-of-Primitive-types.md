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

This marks the end for this tutorial. In the next tutorial [[Encoding of Arrays and Lists]] it is show how we can encode arrays and lists of values. 