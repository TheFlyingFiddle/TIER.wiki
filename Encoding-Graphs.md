This tutorial show how to construct mappings for types that refer to themselves and can contain cycles. The mapping we will be focused on in this tutorial are standard.typeref` which is located in the `standard.encoding` submodule. 

In the [[Encoding Reference]] tutorial we learned about reference mappings. Such mappings are the first part that is needed to encode tree and graph data structures that can contain cycles. The second thing that is needed is a way for mappings to be able to refer to either themselves or to have cross referencing between two or more structures. The `standard.typeref` mapping makes this self and cross referencing possible. The trick is to construct a mapping in two stages, first create a mapping with incomplete references, and then finalize that incomplete reference to be the desired type.

The case of constructing a type that refers to itself is practically a requirement when building trees or graphs and has a special function for simplifying the process. The `standard.selfref` function. 


**API**
```lua
--Creates a new typeref
standard.typeref()
typeref:setref(mapping)

--Creates a mapping that has 
--one or more sub mappings that refers to
--that mapping.
--func a function that takes a mapping and 
--     returns a mapping that uses that mapping
--     as one of its sub mappings. 
standard.selfref(func)

```
**Usage Examples**
```lua
local encoding  = require"encoding"
local standard  = encoding.standard
local primitive = encoding.primitive

--Creates a linked list mapping
local list_typeref        = standard.typeref()
local linked_list_mapping = standard.tuple
{
    { key = "payload", mapping = primitive.double },
    { key = "next",    mapping = standard.optional(list_typeref) }
}

list_typeref:setref(linked_list_mapping)

--Creates a tree mapping
local tree_node_ref = standard.typeref()
local tree_node_mapping = standard.tuple
{
    { key = "payload",   mapping = primitive.double },
    { key = "left",      mapping = standard.optional(tree_node_ref) },
    { key = "right",     mapping = standard.optional(tree_node_ref) }
}
tree_node_ref:setref(tree_node_mapping)

local tree = standard.tuple
{
    { key = "num_nodes", mapping = primitive.varint },
    { key = "root",      mapping = tree_node_mapping }
}
```

 

