This tutorial show how to encode maps of values in the TIER format, The mapping we will be focusing on in this tutorial is `standard.map` which is located in the `encoding.standard` module. 

In TIER a map is a sequence of key value pairs, the keys are unique but the values can be the same. A map mapping is an aggregate mapping that uses two sub mappings. A _key mapping_ for mapping keys and a _value mapping_ for mapping values. The _key mapping_ and the _value mapping_ can be any kinds of mappings but in the usual case the keys are either strings or integers and values can be anything. 

The `standard.map` mapping maps from lua maps to an encoded sequence of key value pairs. A lua table is already a lua map so it does not need to satisfy some specific format. However it's important that all keys can be encoded with the _key mapping_ and that all values with the _value_ mapping. 

**Creation**
```lua

-- Creates a map mapping
-- key_mapping   the mapping used by keys
--               in a lua table
-- value_mapping the mapping used by values
--               in the lua table
standard.map(key_mapping, value_mapping)
```

**Usage Example**
```lua
local encoding  = require"encoding"
local primitive = encoding.primitive
local standard  = encoding.standard

local outfile = io.open("Maps.dat", "wb")

--Mapping of a map with strings and ints
local string_to_int_mapping = standard.map(primitive.string, primitive.int32)
local string_to_int_data =
{
    this = 1, is = 32, a = 123,
    mapping = 32, between = 3,
    strings = 23, ["and"] = 123,
    ints = 61
}

--Encode the string to int map
encoding.encode(outfile, string_to_int_data, string_to_int_mapping)

--Mapping of a map 
local string_to_string_mapping = standard.map(primitive.string, primitive.string)
local string_to_string_data  =
{
   A = "T", T = "A", 
   G = "C", C = "G",
   a = "t", t = "a",
   g = "c", c = "g"
}

encoding.encode(outfile, string_to_string_data, string_to_string_mapping)
outfile:close()

--Reads back the values encoded
local infile = io.open("Maps.dat", "rb")
local string_to_int = encoding.decode(infile, string_to_int_mapping)
local string_to_string = encoding.decode(infile, string_to_string_mapping)
infile:close()
```

This marks the end of this tutorial. The next tutorial [[Encoding Tuples]] is going to be very interesting. We will take a look at encoding lua tables as tuples and how we can use them to create some interesting objects.