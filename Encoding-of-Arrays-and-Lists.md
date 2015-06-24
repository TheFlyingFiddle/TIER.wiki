This tutorial shows how to encode arrays and lists of values in the TIER format. The mappings we will be using in this tutorial are `standard.array` and `standard.list` these are found in the `encoding.standard` submodule.

###Arrays
In TIER an array is a fixed size sequence of items. Unlike primitive types such as `primitive.int32` there does not exist a single array mapping. An array mapping has to be constructed using an _item mapping_. The _item mapping_ can be any kind of mapping, including an array mapping!. This makes it possible to construct arrays of arbitrary rank with any desired value mapping. 

Before we dig into mapping lua arrays to a TIER encoding first we need to explain what a _lua array_ is. For the purpose of mappings a lua array is a lua sequence that is, a lua table where the set of its positive numeric keys is equal to {1..n}. Since TIER arrays are fixed size it's important that the size specified when creating the array is the same as n. 

**Creation**
```lua
--Creates an array mapping. 
--elment_mapping is the mapping used for the
--               elements of the array.
--size is the fixed number of items in an array.
standard.array(element_mapping, size)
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
local int_array_mapping = standard.array(primitive.int32, 5)
local int_array_data = { 0, 1, 2, 3, 4 }

--Encodes the integer array
encoding.encode(file, int_array_data, int_array_mapping)

--Another mapping this time a table with 3 strings.
local string_array_mapping = standard.array(primitive.string, 3)
local string_array_data = { "First", "Second", "Third" }

--Encodes the string array
encoding.encode(file, string_array_data, string_array_mapping)

--A 4x4 matrix of floats.
local matrix_mapping = standard.array(standard.array(primitive.float, 4), 4)
local matrix_data = 
{
   { 1, 0, 0, 0 },
   { 0, 1, 0, 0 },
   { 0, 0, 1, 0 },
   { 0, 0, 0, 1 }
}

--Encodes the matrix
encoding.encode(file, matrix_data, matrix_mapping)
file:close()

--We can now decode the values we wrote. 
local infile = io.open("Arrays.dat", "rb")

--Notice that we supply the mappings here. We do not have to do this
--It will work either way, but supplying the mappings will indicate
--What type we want and provide some type checking.
local int_array    = encoding.decode(infile, int_array_mapping)
local string_array = encoding.decode(infile, string_array_mapping)
local float_matrix = encoding.decode(infile, float_matrix_mapping)
infile:close()
```

###List
Like arrays lists are also a sequence of items. What separates arrays and lists is that lists do not have to be created with a particular size. Thus the same list mapping can be used for a table of any size. 

**Creation**
```lua
--Creates a list mapping
--element_mapping is the mapping used for the 
--                elements of the list
standard.list(elemen_mapping)
```

**Usage Example**
```lua
local encoding  = require"encoding"
local primitive = encoding.primitive
local standard  = encoding.standard

local outfile = io.open("Lists.dat", "wb")

--A mapping from a table with integer numbers.
local int_list_mapping = standard.list(primitive.int32)
local int_list_1 = { 1, 2, 3, 4, 5 }
local int_list_2 = { 0, 2 }

--Encode a couple of different integer lists.
encoding.encode(outfile, int_list_1, int_list_mapping)
encoding.encode(outfile, int_list_2, int_list_mapping)

--A mapping from an List of List of floats.
local float_lists_mapping = standard.list(standard.list(primitive.float))
local float_list_data =
{
   { 0, 1, 0 },
   { 1 },
   { 0, 1, 2 , 3 ,4, 5 }
}

--Encode the list of float list data.
encoding.encode(outfile, float_list_data, float_lists_mapping)
outfile:close()

--We can now read back the values.
local infile = io.open("Lists.dat", "rb")
local int_list_a = encoding.decode(infile, int_list_mapping)
local int_list_b = encoding.decode(infile, int_list_mapping)
local float_list = encoding.decode(infile, float_lists_mapping)
infile:close()
```

This marks the end of this tutorial. In the next tutorial [[Encoding of Sets and Maps]] it is show how we can encode lua tables that are sets or maps.

