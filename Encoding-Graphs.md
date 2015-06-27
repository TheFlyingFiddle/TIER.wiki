This tutorial show how to construct mappings for types that refer to themselves and can contain cycles. The mapping we will be focused on in this tutorial are `standard.typeref` which is located in the `encoding.standard` submodule.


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

 

