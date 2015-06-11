The page contains a description of the standard encoding api. The api is organized as a collection of lua modules. For standard usage the encoding module and its submodules offer a range of encoding methods. Numbers, booleans, strings and tables can be encoded using these modules. Encoding of userdata, lightuserdata and functions will be covered in later tutorials. Lets get started!

To access the functionallity of the encoding module one first needs to import it using the require function.
```lua
local encoding = require"encoding"
```

Before we being encoding we need an output stream. This can be any output stream but in this tutorial we will use a file. 

```lua
--Open a file stream in binary write mode.
local output_stream = assert(io.open("Encoded.dat", "wb"))
```

We also need an `encoder` object that will perform the actual encoding. 
```lua
local encoder = encoding.encoder(output_stream)
```

We are now prepared to encode something. For this tutorial we will start simple and encode an integer number.
```lua
local the_meaning_of_life = 42
```

Now that we have something to encode we need to create a mapping from the lua value to the encoding representation.
The `encoding.primitive` module contains a set of standard mappings for numbers. For now we will use `int32` representation. That is the number will occupy 4 bytes in the output.
```lua
local mapping = encoding.primitive.int32
```

Our setup is now complete and we can start encoding. This is done by calling the encode method on the encoder object with the mapping of our choise and the data.
```lua
encoder:encode(mapping, the_meaning_of_life)
```

Now we could continue and encode more values to the output stream, but for now, we are done. To complete the encoding we need to close the encoder, flushing any temporary data. We also close the file stream. After closing the encoder we can no longer encode values through it. 
```lua
encoder:close()
output_stream:clear()
```

Thats encoding of values. But encoding is only part of the puzzle. We also want to be able to decode the values. The process of decoding is very similar to encoding. We need an input stream a decoder object and a mapping telling the decoder what it is we are decoding. 

We open the file that contains our encoded integer.
```lua
local input_stream = assert(io.open("Encoded.dat", "rb"))
```

Then we create a decoder object that reads from that file.
```lua
local decoder = encoding.decoder(input_stream)
```

And a mapping from int32 to a lua number. It's important that we use the same mapping for decoding as we did for encoding. Otherwise we would not read the value correcly.
```lua
local mapping = encoding.primitive.int32
```

Finaly we decode the integer and make sure that the meaning of life is still 42
```lua
local the_meaning_of_life = decoder:decode(mapping)
assert(the_meaning_of_life == 42)
```

It is also proper to close the file and decoder after we have used them.
```lua
decoder:close()
input_stream:close()
```

This completes the tutorial. In a summary what is needed to do this is. Import the encoding api. Open a file stream, create an encoder from that stream, select some value to encode and then select the appropriate mapping. Using this value and mapping encode the information through the encoder object. Close the encoder object and the file. Open the file again and use it to construct a decoder object. Read back the value with the decoder and finaly close the stream.

The full code for this tutorial:
```lua
local encoding = require"encoding"

local output_stream = assert(io.open("Encoding.dat", "wb"))
local encoder = encoding.encoder(output_stream)

local the_meaning_of_life = 42
local mapping = encoding.primitive.int32

encoder:encode(mapping, the_meaning_of_life)
encoder:close()
output_stream:close()


local input_stream = assert(io.open("Encoding.dat", "rb"))
local decoder      = encoding.decoder(input_stream)

local mapping = encoding.primitive.int32
local the_meaning_of_life = decoder:decode(mapping)
assert(the_meaning_of_life == 42)
```








