This tutorial shows how to encode arrays and lists of values in the TIER format. The mappings we will be using in this tutorial are `standard.array` and `standard.list` these are found in the `encoding.standard` submodule.

###Arrays
In TIER an array is a fixed size sequence of items. Unlike primitive types such as `primitive.int32` there does not exist a single array mapping. An array mapping has to be constructed using an _item mapping_. The _item mapping_ can be any kind of mapping, including an array mapping!. This makes it possible to construct arrays of arbitrary rank with any desired value mapping. 

Before we dig into mapping lua arrays to a TIER encoding first we need to explain what a _lua array_ is. For the purpose of mappings a lua array is a lua sequence that is, a lua table where the set of its positive numeric keys is equal to {1..n}. Since TIER arrays are fixed size it's important that the size specified when creating the array is the same as n. 

**Creation**
```lua
--Creates an array mapping. 
--item_mapping is the kind of item that the array contains.
--size is the fixed number of items in an array.
standard.array(item_mapping, size)
```

**Usage Examples**
```lua
--We start by fetching the standard libraries.
local encoding  = require"encoding"
local primitive = encoding.primitive
local standard  = encoding.standard

--An output file. 
local file = io.open("Arrays.dat", "wb")

--A mapping from a table with 5 integer numbers.
local int_array_mapping = standard.array(5, primitive.int32)
local int_array_data = { 0, 1, 2, 3, 4 }

--Encodes the integer array
encoding:encode(file, int_array_data, int_array_mapping);

--Another mapping this time a table with 3 strings.
local string_array_mapping = standard.array(3, primitive.string)
local string_array_data = { "First", "Second", "Third" }

--Encodes the string array
encoding:encode(file, string_array_data, string_array_mapping)

--A 4x4 matrix of floats.
local float_matrix_mapping = standard.array(4, standard.array(4, primitive.float))
local float_matrix_data = 
{
   { 1, 0, 0, 0 },
   { 0, 1, 0, 0 },
   { 0, 0, 1, 0 },
   { 0, 0, 0, 1 }
}

--Encodes the matrix
encoding:encode(file, float_matrix_data, float_matrix_mapping)
file:close()

--We can now decode the values we wrote. 
local infile = io.open("Arrays.dat", "rb")

--Notice that we supply the mappings here. We do not have to do this
--It will work either way, but supplying the mappings will indicate
--What type we want and provide some type checking.
local int_array    = encoding:decode(infile, int_array_mapping)
local string_array = encoding:decode(infile, string_array_mapping)
local float_matrix = encoding:decode(infile, float_matrix_mapping)
infile:close()


```