This tutorial shows how to encode sets of values in the TIER format. The mapping we will be focusing on in this tutorial is `standard.list` which is located in the `encoding.standard` module. 

In TIER a set is a sequence of unique elements, that is no element is repeated in the sequence. A set mapping is an aggregate mapping that uses a single _element mapping_ to encode and decode the elements in a sequence. Like the other aggregate types the set is composable so sets within sets is possible. 

The set mapping maps from lua sets to an encoded sequence of elements. For the purposes of the `standard.set` mapping a lua set is a lua table where the keys are used to contain the elements with a value of true.
 
**Lua set examples**
```lua
local string_set = 
{
   this = true,   is   = true,
   a    = true,   set  = true,
   of   = true    strings = true
}

local number_set = 
{
   [123] = true, [12] = true,
   [56]  = true, [132] = true
} 
```


  