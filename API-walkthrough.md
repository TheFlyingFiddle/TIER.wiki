This tutorial will give an overview of the standard TIER api.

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

### Decoders and Encoders 
To actually decode or encode something in the TIER format the library uses decoder and encoder objects. These object serve as scope objects 


encoding.encoder
encoder:encode
encoder:close

encoding.decoder
decoder:decode
decoder:close


###Mappings
To map between application Lua values and values encoded in a TIER stream the library uses the concept of mapping objects. A mapping object can encode a particular kind of Lua object into a TIER stream and decode that kind of Lua value back from the stream. They do this encoding by using writer objects to encode data and reader objects to decode data. The mappings have the following interface. 

**Mapping Interface**
```lua
mapping:encode(encoder : Encoder) : void
mapping:decode(decoder : Decoder) : Value
mapping.tag
```



**Primitive submodule** 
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

**Standard submodule**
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


### Readers and Writers
When reading from a stream or writing to a stream the api makes use of reader and writer objects. These objects have a lot of methods for reading or writing binary data to stream objects. For example a reader has the method `reader:uint32()` which reads a 32 bit unsigned integer from an input stream. Similarly a writer has the corresponding method `writer:uint32(number)`. In a later tutorial we will look more in depth on the different methods in the reader and writer objects. 

**Constructing readers and writers**
```lua
encoding.reader(stream : InputStream) : reader
encoding.writer(stream : OutputStream) : writer
```














