This tutorial will give an overview of the standard TIER api.

### Streams
The encoding library does encoding by writing to arbitrary lua streams. There are two kinds of streams, input streams and output streams. The library considers any lua object that has one of the interfaces specified below to be an input/output stream. If a lua object has both interfaces it is both an input stream and an output stream. Streams are created outside of the encoding module. They can be files, in memory streams, tcp streams or any other kind of stream a user wants to use. 

**Input stream interface**
```lua
--Reads count number of bytes from the stream.
stream:read(count)

--Closes the stream preventing further stream operations.
stream:close()
```

**Output stream interface**
```lua
--Writes data to the stream. Data must be a lua string.
stream:write(data)

--Flushes any buffered data. 
stream:flush()

--Closes the stream preventing further operations.
stream:close()
```

### Stream readers and Stream writers
When reading from a stream or writing to a stream the api makes use of StreamReader and StreamWriter objects. These objects have a lot of methods for reading or writing binary data to stream objects. These objects are needed by mapping and encoder/decoder objects to write data into the TIER format. 

**Constructing readers and writers**
```lua
--Creates a stream reader.
--stream must be an InputStream
encoding.reader(stream)

--Creates a stream writer.
--stream must be an OutputStream
encoding.writer(stream)
```
The reader and writer objects has many different methods to read and write binary data. However a regular user of the library does not need to use these objects explicitly. In a later tutorial we will see their use when we create a new custom mapping. 

### Encoders and Decoders
To encode application data into a TIER stream the library makes uses encoder objects. Similarly to decode a TIER stream to application data a decoder object is used. These objects have the following interfaces.

**Encoder Api** 
```lua

--Creates an encoder object. 
--output_stream must be either an OutputStream 
--              or a StreamWriter
--has_metadata determines if values should be 
--             encoded with typing information.
encoding.encoder(output [,has_metadata = true])

--encodes a value to the TIER format.
--mapping maps the value to the TIER format.
--value is the lua object to be encoded.
encoder:encode(mapping, value) 

--Closes the encoding scope. Preventing any 
--more operations on the encoder object. 
encoder:close()
```
**Decoder Api**
```lua

--Creates a Decoder object.
--input is either an InputStream containing     
--      data encoded in the TIER format or
--      a StreamReader.
--has_metadata indicates if the input has metadata
--             or not. 
encoding.decoder(input [,has_metadata = true])

--Decodes a value from the input.
--mapping is used to map a value in the TIER 
--        stream to a Lua value.
--returns a lua value 
decoder:decode(mapping)

--Closes the scope of the decoder object. 
--Preventing any further operations on it.
decoder:close() : void
```
In the TIER format several consecutive encoded values have the possibility to share state with each other (see the OBJECT tag). The encoder and decoder objects exists for the purpose of proving scopes or boundaries between sets of encoded values. What this means is that all messages that share the same encoder value will exist in the same scope. For simple values this scope is not relevant but for messages that utilize object encoding or embedded encoding it is very relevant. More information about this topic is found in [[Encoding of objects]] and [[Encoding of embedded data]]

Since this scope concept is not needed for simple value there exists a few convenience methods for encoding simple values. 

**Convenience Encoding Api** 
```lua

--This methods is roughly equivalent to 
--local encoder = encoding.encoder(stream, has_metadata)
--encoder:encode(mapping, value)
--encoder:close()
encoding.encode(stream, value, [mapping = dynamic, has_metadata = true])

--This method is roughly equivalent to
--local decoder = encoding.decoder(stream, has_metadata)
--local value   = decoder:decode(mapping)
--decoder:close()
encoding.decode(stream, [mapping = dynamic, has_metadata = true])
```

###Mappings
To map between application Lua values and values encoded in a TIER stream the library uses the concept of mapping objects. A mapping object can encode a particular kind of Lua object into a TIER stream and decode that kind of Lua value back from the stream. They do this encoding by using writer objects to encode data and reader objects to decode data. The mappings have the following interface. 

**Mapping Interface**
```lua

--The tag determines what type of data the mapping can read or write.
--For example the tag LIST indicates that the mapping can read values
--that use the LIST encoding.
mapping.tag

--Encodes a value to the TIER format.
--encoder is an encoder object that is
--        used to do the actual encoding.
--value is the lua value to encode.
mapping:encode(encoder, value)

--Decodes a value from the TIER format.
--decoder is a decoder object that is 
--        used to do the actual decoding.
--returns a lua value
mapping:decode(decoder)
```
There are in general two kinds of mappings in the API. primitive mappings and aggregate mappings.

_Primitive mappings_ are mappings that map to and from primitive types, for example `primitive.int32` maps from a lua number to a 32-bit integer number. All these mappings are located in the `encoding.primitive` submodule and can be used without having to be constructed. 

_Aggregate mappings_ are composed of other mappings to make more complex types such as tuples, lists, maps etc.
For example to make a list of integers the `standard.list` is composed with `primitive.int32`. The aggregate mappings are all found in the `encoding.standard` module. 