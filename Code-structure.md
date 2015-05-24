# Code

The library is composed of modules that are loaded via 'require', such as:

```lua
local encoding = require "encoding"
```

The sole purpose of this library is be to support application developers to write the code that will encode the application data into the encoding format described [here](https://github.com/TheFlyingFiddle/GSOC-binformat/wiki) and decode it back. A particular encoding/decoding procedure is referred to as a _mapping_, which maps application values into a structured data stream and back.

To encode/decode values using a particular mapping we'll need to establish an mapping scope that will define when it begins and ends. The scoped shall be defined by two types of objects, one for encoding that I'll call "encoder", and another for decoding that I'll call "decoder". Each encoder or decoder will have an output or input stream associated to where it will write the output stream or read the input stream. Therefore the library should provide the following operations to create such objects:

   encoder = encoding.encoder(output)
   decoder = encoding.decoder(input)

These objects shall provide operations to encode and decode applications values using some appropriate mapping defined by the application, like in the example below ('mapping' and 'appdata' are values defined elsewhere):

   out = assert(io.open("stream.dat", "wb"))
   encoder = encoding.encoder(out) -- new clean scope
   encoder:encode(mapping, appdata)
   encoder:close() -- ends the scope and finishes the output
   out:close()

   in = assert(io.open("stream.dat", "rb"))
   decoder = encoding.decoder(in) -- new clean scope
   recovered = decoder:decode(mapping)
   decoder:close() -- ends the scope and finishes the decoding
   in:close()

OK, now we'll have to provide means for the application to define mappings suitable for its needs. To allow customized mappings we'll define a standard interface for mappings objects. For such, we'll assume that mapping objects provided by the application will provide the following operations (interface):

   -- string that contains the metadata of the serial structure,
   -- such as the byte sequence for things like 'LIST VARINT' or
   -- 'TUPLE 03 STRING VARINT BIT'
   mapping.tag

   -- translates 'value' into the serial structure using the 'encoder'
   mapping:encode(encoder, value)

   -- translates the serial structure from 'decoder' into an application
   -- value and returns it.
   value = mapping:decode(decoder)

Ideally the user won't have to implement such mapping objects from scratch. Therefore we'll provide a framework to create such mappings more easily. But it will be nice to allow them to do so if needed.

To allow such highly customized mappings we must make 'encoder' and 'decoder' objects provide a reasonable set of operations to allow the implementation of the 'mapping' objects. Such operations will become obvious as we implement our standard set of mapping objects, so I wouldn't bother to much about trying to figure them all out right now. But here are some features that I believe will be necessary:

   [decoder]
   - write the contents of a string into the output.
   - write a number in range [0..255] into a single byte to the output.
   - write a number as a un/signed integer as two's complement in packs of 16, 32 or 64-bits to the output.
   - write a number as floating-poing in IEEE 754 single or double precision to the output.
   - write a number as non-negative integer using the Google's Protocol Buffer varint format.
   - write a number as integer using the Google's Protocol Buffer zig-zag varint format.

   [encoder]
   - read some bytes from the input into a string.
   - read a single byte from the input as a number.
   - read as a number the number in two's complement representation in packs of 16, 32 or 64-bits from the input.
   - read as a number the value in IEEE 754 single or double precision floating-point format from the input.
   - read as number a value encoded in Google's Protocol Buffer varint format from the input.
   - read as number a value encoded in Google's Protocol Buffer zig-zag varint format from the input.

To implement such funcionality you should consider using the following Lua libraries (in my order of preference):

   - Lua 5.3 standard functions 'string.pack', 'string.unpack', ans 'string.packsize'
   - Write the bare bit-cruncking code using bitwise ops of Lua 5.3.
   - Write the bare bit-cruncking code using the standard library 'bit32' of Lua 5.2.
   - Lua Struct Library for Lua 5.1/5.2 (http://www.inf.puc-rio.br/~roberto/struct/)
   - LuaData Library for Lua 5.1/5.2 (https://github.com/lneto/luadata)

OK, once these 'encoder', 'decoder', and 'mapping' APIs are defined and implemented, we can move on to design and implement the framework to support the implementation of new mappings in a composable fashion. At first we'll provide a module with standard implementations of some basic mappings, one for each primitive structure of our encoding format. Each one implements the standard 'mapping' interface described above:

   local primitive = require "encoding.primitive"

   primitive.void -- maps structure 'VOID' to no value in Lua.
   primitive.null -- maps structure 'NULL' to 'nil' in Lua.
   primitive.bit -- maps structure 'BIT' to 'boolean' in Lua.
   primitive.boolean -- maps structure 'BOOLEAN' to 'boolean' in Lua.
   primitive.byte -- maps structure 'BYTE' to 'number' in Lua.
   primitive.varint -- maps structure 'VARINT' to 'number' in Lua.
   primitive.varintzz -- maps structure 'VARINTZZ' to 'number' in Lua.
   primitive.uint16 -- maps structure 'UINT16' to 'number' in Lua.
   primitive.uint32 -- maps structure 'UINT32' to 'number' in Lua.
   primitive.uint64 -- maps structure 'UINT64' to 'number' in Lua.
   primitive.int16 -- maps structure 'SINT16' to 'number' in Lua.
   primitive.int32 -- maps structure 'SINT32' to 'number' in Lua.
   primitive.int64 -- maps structure 'SINT64' to 'number' in Lua.
   primitive.fpsimple -- maps structure 'SIMPLE' to 'number' in Lua.
   primitive.fpdouble -- maps structure 'DOUBLE' to 'number' in Lua.
   primitive.fpquad -- maps structure 'QUAD' to 'number' in Lua.
   primitive.char -- maps structure 'CHAR' to 'string' in Lua.
   primitive.wchar -- maps structure 'WCHAR' to 'string' in Lua.
   primitive.stream -- maps structure 'STREAM' to 'string' in Lua.
   primitive.string -- maps structure 'STRING' to 'string' in Lua.
   primitive.wstring -- maps structure 'WSTRING' to 'string' in Lua.

After this we provide a new module with helper functions that can be used to create mappings for composed structures, such as LIST, TUPLE, SET, MAP, etc. But unlike a primtive structure that will most likely always be mapped to Lua the same way (e.g. VARINT will usually become a 'number' in Lua for most applications), for composed structures it is interesting to allow the application to map to different application values in a easy way. To accomplish this we'll introduce the concept of 'handler' objects, which will be responsible to handle an application value as a LIST, TUPLE, SET, MAP, etc. Lets see some handler interfaces:

   -- LIST handler interface
   size = handler:getsize(value) -- gets the number of items in 'value'.
   item = handler:getitem(value, index) -- gets value at 'index' in 'value'.
   value = handler:create(size) -- creates new value to store 'size' items.
   handler:setitem(value, index, item) -- sets 'item' at 'index' in 'value'.

   -- SET handler interface
   size = handler:getsize(value) -- gets the number of items in 'value'.
   item = handler:getitem(value, i) -- gets the 'i'th item in 'value'.
   value = handler:create(size) -- creates new value to store 'size' items.
   handler:putitem(value, item) -- puts 'item' to 'value'.

   -- MAP handler interface
   size = handler:getsize(value) -- gets the number of items in 'value'.
   key, item = handler:getitem(value, i) -- gets the 'i'th key+item in 'value'.
   value = handler:create(size) -- creates new value to store 'size' items.
   handler:putitem(value, key, item) -- adds 'item' with 'key' to 'value'.

   -- ARRAY/TUPLE handler interface
   item = handler:getitem(value, index) -- gets value at 'index' in 'value'.
   value = handler:create() -- creates new value.
   handler:setitem(value, index, item) -- sets 'item' at 'index' in 'value'.

   -- UNION handler interface
   kind, encodable = handler:select(value) -- returns the index of the
                                           -- union's mapping 'value' must
                                           -- be encoded and the equivalent
                                           -- encodable value compatible to
                                           -- the mapping.
   value = handler:create(kind, decoded) -- creates value from 'decoded',
                                         -- which is a value decoded with
                                         -- union's mapping of index 'kind'.

   -- OBJECT handler interface
   id = handler:identify(value) -- returns the value uniqueness id, like a
                                -- hash code for the value. This id is used
                                -- to compare when a value has already been
                                -- encoded in the current scope.

With such value handler interfaces we can provide functions to create composed mappings based on these handler that shall be implemented by the application developer (our library user). So we'll have a new module with such the following functions:

   local composed = require "encoding.composed"

   listMapping = composed.list(listHandler, itemMapping)
   setMapping = composed.set(setHandler, itemMapping)
   mapMapping = composed.map(mapHandler, keyMapping, itemMapping)
   arrayMapping = composed.array(arrayHandler, itemMapping, size)
   tupleMapping = composed.tuple(tupleHandler, mapping1, mapping2, ...)
   unionMapping = composed.union(unionHandler, mapping1, mapping2, ...)
   objectMapping = composed.object(objectHandler, mapping)
   embeddedMapping = composed.embedded(mapping)
   semanticMapping = composed.semantic(mapping)

To avoid that users write usual handlers over and over again, we shall provide alternative functions to create composed mapping adopting some standard handlers for frequent use cases. For example, it seems reasonable to assume that applications will often map LIST and ARRAY to a table containing the sequence of its elements. Therefore we can implement a handler for tables containing sequences and provide a functions to create LIST and ARRAY composed mappings using such handler. That would be something like:

   --
   -- Implementation of module 'encoding.standard'.
   --
   local composed = require "encoding.composed"

   local standard = {}

   local TableAsSeq = {}
   function TableAsSeq:getsize(value) return #value end
   function TableAsSeq:getitem(value, index) return value[index] end
   function TableAsSeq:create() return {} end
   function TableAsSeq:setitem(value, index, item) value[index] = item end

   local newlist = composed.list
   function standard.list(...)
        return newlist(TableAsSeq, ...)
   end

   local newarray = composed.array
   function standard.array(...)
        return newarray(TableAsSeq, ...)
   end

   -- other module definitions ...

   return standard

With this new module we could easily create mappings like:

   local standard = require "encoding.standard"

   -- maps 'LIST VARINT' to a table like '{2, 3, 5, 7, 11, ...}'
   integers = standard.list(primitive.varint)

   -- maps 'ARRAY 05 VARINT' to a table like '{2, 3, 5, 7, 11}'
   fiveInts = standard.array(primitive.varint, 5)