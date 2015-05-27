Welcome to the GSOC-binformat wiki!
===================================

This repository contains a specification and implementation of a typed binary format intended to be used as a data transfer and communcation format. It's intended to serve as an alternative to other commonly used formats such as JSON or Google's Protocoll Buffers. By adding meta type information to a binary stream of data it's possible to  enforce structural and semantical compatability between diffrent nodes in a distributed network. Thus allowing for a typesafe dynamically evolving distributed applications.

The binary format is generall enough that any language would find it usefull as a data exchange language. This repository will habe an implementation in the Lua programing language. More specifically it targets Lua 5.3. In the future there will hopefully be support for Lua 5.1 aswell. Further into the future, when the binary format has been extensively tested and has reached a stable state I hope to port the format to additional languages.

This wiki will serve as the documentation both of the binary format specification but also the code structure. The documentation can be found on the gituhub wiki pages following. 

A specification of the binary format can be found under the [encoding format page](https://github.com/TheFlyingFiddle/GSOC-binformat/wiki/Encoding-format). 

An explanation of how the code is structured can be found under the [code structure page](https://github.com/TheFlyingFiddle/GSOC-binformat/wiki/Code-structure). 

## Some example usage
```lua
local encoding = require "encoding"
local primitive = require "encoding.primitive"
local standard = require "encoding.standard"

-- create an encoder that outputs to file 'stream.dat'
local out = assert(io.open("stream.dat", "wb"))
local encoder = encoding.encoder(out)

-- table with a sequence of booleans encoded as 'LIST BIT'
local data = { true, false, true, false }
local mapping = standard.list(primitive.bit)
encoder:encode(mapping, data) -- encode raw data

-- table mapping strings to numbers encoded as 'MAP STREAM VARINT'
local data = {
	["John Doe"] = 25,
	["Jane Doe"] = 25,
	["Baby Doe"] = 1,
}
local mapping = standard.map(primitive.stream, primitive.varint)
encoder:encode(mapping, data) -- encode raw data

-- table containg info about a person as 'TUPLE 03 STREAM VARINT BIT'
local data = {
	"John Doe", -- name
	25, -- age
	true, -- male
}
local mapping = standard.tuple({
	{mapping = primitive.stream}, -- default value for 'key' is 1
	{mapping = primitive.varint}, -- default value for 'key' is 2
	{mapping = primitive.bit}, -- default value for 'key' is 3
})
encoder:encode(mapping, data) -- encode raw data

-- table containg fields about a person as 'TUPLE 03 STREAM VARINT BIT'
local data = {
	name = "John Doe",
	age = 25,
	male = true,
}
local mapping = standard.tuple({
	{key = "name", mapping = primitive.stream},
	{key = "age", mapping = primitive.varint},
	{key = "male", mapping = primitive.bit},
})
encoder:encode(mapping, data) -- encode raw data

-- table containing strings and nils as 'LIST UNION 02 STREAM NULL'
local data = { "A", nil, "B", nil, "C" }
local mapping = standard.list(standard.union({
    { type = "string", mapping = primitive.stream }, -- when value is a string
    { type = "nil",    mapping = primitive.null },   -- when value is nil
}))
encoder:encode(mapping, data) -- encode raw data

-- flushes any pending data and finished the encoding scope
encoder:close()
out:close()
```







