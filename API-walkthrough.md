This tutorial will give an overview of the standard TIER api. TIER is organized in a number of modules. This tutorial will focus on the `encoding` module and its submodules. 

##The encoding module
This module contains all functionality needed for simple usage of the format. With it we can encode/decode lua numbers, booleans, strings and tables. In lots of different ways. 

### Streams
The encoding library does encoding by writing to arbitrary lua streams. There are two kinds of streams, input streams and output streams. The library considers any lua object that has one of the interfaces specified below to be an input/output stream. If a lua object has both interfaces it is both an input stream and an output stream. Streams are created outside of the encoding module. They can be files, in memory streams, tcp streams or any other kind of stream a user wants to use. 

**Input stream interface**
```lua
stream:read(count : number) : string
stream:close() : void
```

**Output stream interface**
```lua
stream:write(data : string) : void
stream:flush() : void
stream:close() : void
```

### Readers and Writers
When reading from a stream or writing to a stream the api makes use of `reader` and `writer` objects. These objects have a lot of methods for reading or writing very specific data to `stream` objects. For example a reader has the method `reader:uint32()` which reads a 32 bit integer from an input stream. Similarly a writer has the corresponding method `writer:uint32()`. The encoding api has a standard `reader` type that can be created via `encoding.reader(input_stream)` and a standard `writer` type that can be created via `encoding.writer(output_stream)`. In a later tutorials we will look more in depth on the methods on `reader` and `writer`objects. 
 


encoding.writer(output_stream)
This function creates a writer object. A writer object is an object that is capable of writing directly to an output stream of your choice. An output stream is an object that has the following methods. `stream:write(string)`,`stream:flush()` and `stream:close()`. An example of a stream is a file.  


encoding.encoder



encoder:encode
encoder:close

encoding.reader
encoding.decoder
decoder:decode
decoder:close


encoding.encode
encoding.decode


#The encoding.standard submodule
standard.list
standard.array
standard.set
standard.map
standard.tuple
standard.union
standard.object
standard.type
standard.dynamic

#The encoding.primitive submodule

primitive.byte
primitive.varint
primitive.varintzz
primitive.uint16
primitive.uint32
primitive.uint64
primitive.int16
primitive.int32
primitive.int64
primitive.fpsingle
primitive.fpdouble
--primitive.fphalf
--primitive.fpquad
primitive.stream
primitive.void
primitive.null
primitive.boolean
primitive.char
primitive.wchar
primitive.string
primitive.wstring
primitive.flag
primitive.sign

primitive.intxx
primitive.uintxx
















