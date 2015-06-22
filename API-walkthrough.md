This tutorial will give an overview of the standard TIER api. TIER is organized in a number of modules. This tutorial will focus on the `encoding` module and its submodules. 

##The encoding module
This module contains all functionality needed for simple usage of the format. With it we can encode/decode lua numbers, booleans, strings and tables. In lots of different ways. 

encoding.writer
encoding.reader

encoding.encoder
encoder:encode
encoder:close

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
















