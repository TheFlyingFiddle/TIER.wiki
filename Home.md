Welcome to the NAME_PLACEHOLDER wiki!
===================================

**NAME_PLACEHOLDER** is an optionally typed binary format intended for language agnostic data serialization and data exchange. It is intended to serve as an alternative to other commonly used formats such as XML, JSON and Google's Protocol Buffers. **NAME_PLACEHOLDER** is designed to be able to encode and decode a huge range of different structured and unstructured data types. This repository contains an implementation of this format for the Lua programing language (Lua 5.3). 

## Background
**NAME_PLACEHOLDER** is part of my Google summer of code 2015 project. The idea is to create a format that is well suited to evolving distributed applications. In particular applications that make use of the RPC model for communication. The hope is that with the process of having the option to include metadata information in data sent over the wire this can simplify integration. This metadata can be used to generate encoders/decoders alleviating the need of creating hand written code for encoding and decoding messages. Additionally it can be useful for finding integration problems by type checking all messages. 

## Usage
Using the format in Lua is simple. Simply require the encoding module and get to work. For example:

```lua
local encoding = require"encoding"

-- We are going to encode a simple book description. 
local book = 
{
   id       = 1234,
   title    = "Programming in Lua",
   author   = "Roberto Ierusalimschy",
   pages    = 366,
}

--Open a file and write the book information to it.
local outfile = assert(io.open("EncodingHelloWorld.dat", "wb"))
encoding.encode(outfile, book)
outfile:close()
```
The example encodes a book description into the file "EncodingHelloWorld.dat". The data is encoded using a standard dynamic mapping that is applied to all Lua object by default. (More about this under __MAKE_REF_TO_DYNAMIC__) 

```lua
--Open a file and read back the book information from it.
local infile       = assert(io.open("EncodingHelloWorld.dat", "rb"))
local book = encoding:decode(infile)
infile:close()

--Ensure that the decoded book contains the same data as the encoded book. 
assert(book.id     == 1234)
assert(book.title  == "Programming in Lua")
assert(book.author == "Roberto Ierusalimschy")
assert(book.pages  == 366)
```
A book is decoded from the "EncodingHelloWorld.dat" file. After decoding we make sure that it contains the same data as it was encoded with.

##How to get NAME_PLACEHOLDER
[Installation instructions here, none right now. Thinking that it should use a LuaRocks package]

##Tutorial and docs
The specification for NAME_PLACEHOLDER and usage documentation of the Lua implementation can be found in these wiki pages. The specification can be found _here_ and a usage tutorial for using the Lua implementation can be found _here_

##Features
* Primitive data types, integers, characters, booleans, floating point numbers and strings.
* Variable integers, the variable integer format used is Google's Protocol Buffers varint format. 
* Structured data types, unions, tuples, arrays, lists, sets, maps.
* Structured data with cyclic references. Graphs etc.
* Dynamic encoding enables a user to encode and decode any lua structure without having to specify its structure first. 
* Generation of encoders/decoders from metatype information. 
* Embedded data that can be skipped without affecting the rest of the datastream. 
* Semantic information can be added that allows values to be treated with additional semantics. For example semantic information on a string might be that it is encoded in Latin1 or UTF-8. 
* Type Checking ability on the metadata.
* Subbyte structure encoding/decoding. 
* Instream data alignment. 
* Data can be encoded with or without metatype information. Excluding metatype information will produce smaller files at the cost of loosing type checking and decoder generation ability. 
* Full Lua 5.3 support.

##Future features
* Halffloat IEEE 754 encoding support
* QUADfloat IEEE 754 encoding support
* Unique universal identifier (UUID) encoding support.
* Named record encoding/decoding support. 
* Lua 5.1/5.2 support.
* Optimized C encoding/decoding backend with Lua bindings.

##Long term project goals
* Semi automatic data conversion. That is given an encoding stream with a particular metatype provide another metatype and potential converter information and automatically convert form the first structured format to the second. 
* During the project it has been discovered that some existing binary formats could potentially be described by using the metatype information present in NAME_PLACEHOLDER. As such it would be interesting to explore what kinds of formats can be described and how the interface between them and NAME_PLACEHOLDER. 


