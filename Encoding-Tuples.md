This tutorial show how to encode tuple of values in the TIER format. The mapping we will be focusing on in this tutorial is `standard.tuple` which is located in the `encoding.standard` module. 

In TIER a tuple is a collection of one or more items each with an individual type. A tuple mapping is an aggregate mapping that uses one or more sub mappings. The sub mappings can be any sort of mapping including other tuple mappings. Tuples are used to give structure to lua tables enabling a user to encode tables that have different values in different fields. There exists two kinds of tuples, named tuples and anonymous tuples. Named tuples as the name suggests have names associated with types for each sub mapping. Anonymous tuples do not have names associated with sub mappings. 

Creating a tuple is a little more complex than the other mappings we have seen so far. It is created via a table of tables that contain information on how to map each individual field.

**Creation**
```lua 
--Creates a tuple mapping.
--members is a lua sequence of the sub mappings
--        that should go into the tuple  
--        aswell as how these mappings are
--        taken from a lua table. 
standard.tuple(members)
```

**Named Tuple Usage Examples**
```lua
local encoding  = require"encoding"
local primitive = encoding.primitive
local standard  = encoding.standard



```


