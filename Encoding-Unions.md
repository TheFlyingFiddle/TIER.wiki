This tutorial show how to encode values that can be of variable type in the TIER format. The mappings we will be focusing on in this tutorial is `standard.union` and `standard.optional` which are located in the `encoding.standard` module. 

In TIER a union is a set of different types, where a value encoded as a union will be a value that is one of these types. A union mapping is an aggregate mapping that uses one or more sub mappings. The sub mappings can be any sort of mapping including other union mappings, however one rarely wants to use unions as sub mappings to other unions. In general unions serve two different purposes, the first purpose is to allow for making encoding of some values optional, and the second use case is to create semi dynamic mappings where a few different types are possible. (It is possible to represent most kinds of lua values as a union mapping. In the tutorial [[Creating Generic Lua Value Mappings]] we will see an example of just that.) 

The standard union mapping is based on the [lua type function](http://www.lua.org/pil/2.html). A union is constructed using a table that maps from a string name of a type to a mapping for that type. There exists a special case version of the standard union mapping. The optional mapping. This is simply a mapping that maps from a lua value or no value (void). This is useful to indicate values in a TIER mapping that can be optional.

**Creation**
```lua
--Creates a union mapping 
-- type_mappings is a table with string keys and 
--               mapping values.
standard.union(type_mappings)

--Creates an optional mapping.
--mapping is a mapping of the type that can be optional
standard.optional(mapping)
```

**Usage Examples**
```lua

```

