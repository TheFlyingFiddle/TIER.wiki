# Encoding Format

##This is no longer valid. In the coming weeks this will be updated to reflect new tags and items in the metadata. 

This document contains the full specification of the typed binary format TIER. This specification contains the purpose of the format, precise binary layout and example encodings. 

The TIER format is split into two different domains: structural data and metatype data.
The 'structural data' encoding represents an application value encoded using a set of common serial data structures. In this document this 'structural data' can be referred to as encoded value, structural data or simply data. The 'metatype data' encoding is a typing representation that describes which serial data structures are used and can contain additional semantic information about these data structures. In this document this typing information can be referred to as metadata, metatype or typing information.  

The 'metatype data' encoding is composed of a stream of special tags each tag which are small numeric values that uniquely represents a specific encoding value. These values can be primitive types, that is numbers, strings, booleans etc, data structures, such as tuples, lists, maps, unions or types that carry additional semantic or behavioral information. Each possible structural data structure has one unique valid metatype representation. There are two primary reasons for this. 

- Make it easy to check if two encoded values are structurally equivalent and can be treated as the same or automatically converted from one to another.

- Be able to dynamically generate optimized encoding implementation for each new type (metadata) found, and reuse it for other structurally compatible types.

In the remaining of this text we will describe each 'metadata' tag defined and how the 'structural' data (serial data structure) it describes is encoded and should be interpreted.

### Notation Adopted
Tag values are represented in capital letters, like VOID, BIT, VARINT. However they are only a byte containing a small number. Other values are represented in the form 'type<value>', where 'type' indicates the type of the value and 'value' a textual representation of the value. For example:

123 encoded as a Varint: varint<123>
"text" encoded as String: string<"text">
true encoded as Boolean: boolean<true>

### Structural Tags
This first set of tags are mainly used to describe the structure of the data encoded, however they can also imply a default semantic for the data. Such default semantic should be considered carefully to define how values described by these tags are mapped to the concepts of the application programming language. After the description of each tag we present a schema indicating the use of the tag and how the values encoded with them are structured in the encoded stream.

#### VOID
This tag indicates that the data encoded does not occupy any space, that is, the encoding is empty. Usually this tag is used to describe data that has only one possible value, like 'nil' in Lua.

#### BIT
This tag indicates that the data encoded occupies at least one bit and at most a whole byte. Ideally, values encoded consecutively with this tag can be combined into a single byte or a sequence of them. This packing of multiple 'bit' data in a single byte might present some difficulties in the implementation. If that's the case this tag might not be considered in the protocol.

##### Examples:
```
  Value    = true
  Metadata = BIT
  Encoded  = 0x01

  Value    = false true false true false
  Metadata = BIT BIT BIT BIT BIT
  Encoded  = 0x0A

  Value    = true false true false true false true false true
  Metadata = BIT BIT BIT BIT BIT BIT BIT BIT
  Encoded  = 0xAA 0x01
```

#### VARINT
This tag indicates that the data is a number encoded as defined by Google's Protocol Buffer Unsigned VarInt.
The VARINT tag has an implicit alignment of ALIGN 0x00. (see the ALIGN tag for details) 

##### Examples:
```
  Value    = 1
  Metadata = VARINT
  Encoded  = 0x01

  Value    = 127
  Metadata = VARINT
  Encoded  = 0x7F

  Value    = 128
  Metadata = VARINT
  Encoded  = 0x80 0x01

  Value    = 255
  Metadata = VARINT
  Encoded  = 0xFF 0x01 

  Value    = 256
  Metadata = VARINT
  Encoded  = 0x80 0x02 
```

### ALIGN
This tag indicates that the data is encoded with an alignment. The alignment is relative to the start of the stream and not absolute alignment, thus it is not guaranteed that the alignment specified with this tag is the absolute alignment. Applications must take this in-mind when creating TIER streams with alignment. It is not required to pad a stream with any particular value.

The ALIGN tag has a special relationship to the BIT tag. If a number of bits have been written that is not divisible with 8 then ALIGN will zero the remaining bits in the current byte and move the stream one byte position forward. In effect this means that during encoding some bits are simply not written to and during decoding some bits are not read. 

```
Metadata: ALIGN varint<size> type<T>
Encoded:  stream<padding> T<value>
```

#### Examples
```
  Original Stream: 0x00

  Value    = 15
  Metadata = ALIGN 0x00 VARINT
  Encoded  = 0x00 -- Original stream  
             0x0F -- value 15 aligned to 0x00 

  Value    = 15
  Metadata = ALIGN 0x04 VARINT
  Encoded  = 0x00 -- Original stream
             0x?? -- This can be any value
             0x?? 
             0x??
             0x0F -- value 15 aligned to 0x04 relative to the stream

  Value    = false true false true false true
  Metadata = BIT BIT BIT BIT BIT ALIGN 0x00 BIT
  Encoded  = 0x0A 
             0x01 -- ALIGN 0x00 increments stream byte position
```

#### LIST
This tag indicates that the data is encoded as a sequence of a variable number of values the same type preceded by a numeric length value. The number of bits of the numeric value is included in the metadata. If the number of bits to use is 0x00 then a varint value is used to store the length. 

```
Metadata: LIST varint<bitsize> type<T>
Encoded : varint<N> T<item1> ... T<itemN>
```

##### Examples:
```
  Value    = {1}
  Metadata = LIST 0x00 VARINT
  Encoded  = 0x01    -- varint<N=5>
             0x01    -- varint<1>

  Value    = {1}
  Metadata = LIST 0x08 VARINT
  Encoded  = 0x01    -- uint8<N=5>
             0x01    -- varint<1>


  Value    = {1,127,128,255,256}
  Metadata = LIST 0x00 VARINT
  Encoded  = 0x05      -- varint<N=5>
             0x01      -- varint<1>
             0x7F      -- varint<127>
             0x80 0x01 -- varint<128>
             0xFF 0x01 -- varint<255>
             0x80 0x02 -- varint<256>

  Value    = {true, false, true, false, true}
  Metadata = LIST 0x00 BIT
  Encoded  = 0x05    -- varint<N=5>
             0x0A    -- bit<true> bit<false> bit<true> bit<false> bit<true>

  Value    = {true, false, true, false, true}
  Metadata = LIST 0x10 BIT
  Encoded  = 0x00 0x05 -- uint16<N=5>
             0x0A      -- bit<true> bit<false> bit<true> bit<false> bit<true>
```

#### ARRAY
This tag indicates that the data is encoded as a sequence of a predefined and fixed number of values of a same type. This fixed number of values is encoded as a varint just after the tag. The type of these values must be described immediately after the varint.

```
Metadata: ARRAY varint<N> type<T>
Encoded : T<item1> ... T<itemN>
```

##### Examples:
```
  Value    = {1}
  Metadata = ARRAY 01 VARINT
  Encoded  = 01    -- varint<1>

  Value    = {1,127,128,255,256}
  Metadata = ARRAY 05 VARINT
  Encoded  = 01    -- varint<1>
             7F    -- varint<127>
             80 01 -- varint<128>
             FF 01 -- varint<255>
             80 02 -- varint<256>
```
#### TUPLE
This tag indicates that the data is encoded as a sequence of values, each of a predefined type. The number of these predefined types must be described immediately after the tag as a varint. And immediately after must be description of these types in the order the encoded data must be encoded.

```
Metadata: TUPLE varint<N> type<T1> ... type<TN>
Encoded : T1<item1> ... TN<itemN>
```

##### Examples:
```
  Value    = (true, false, 127)
  Metadata = TUPLE 03 BIT BIT VARINT
  Encoded  = 02    -- bit<true> bit<false>
             7F    -- varint<127>
```
#### UNION
This tag indicates that the data is encoded as a value from a list of predefined types. The encoded value is preceded by a numeric value indicating with which type from the list it was encoded. What kind of numeric value is used depends on a bitsize parameter that directly after the union tag. This is followed by the number of distinct types in the list of predefined types. Followed by the predefined types. It is not a requirement that Unions be lexicographically ordered. Thus unions that encode the same set of types can differ from each other and are then not compatible. Having lexicographically ordered unions might become a requirement in a future version of TIER so if possible implementers are recommended to order their unions in lexicographical order. 

```
Metadata: UNION varint<bitsize> varint<X> type<T1> ... type<TN>
Encoded : varint<X> type<TX> or uint_bitsize<X> type<TX>  # X = [0..N-1]
```

##### Examples:
```
  Value    = true (as bit)
  Metadata = UNION 0x00 02 BIT VARINT
  Encoded  = 00    -- varint<0>
             01    -- bit<true>

  Value    = 127 (as varint)
  Metadata = UNION 0x00 02 BIT VARINT
  Encoded  = 01    -- varint<1>
             7F    -- varint<127>

  Value    = empty (void)
  Metadata = UNION 0x00 02 VOID VARINT
  Encoded  = 00    -- varint<0>
```

#### TYPE and TYPEREF
TYPE tag indicates that the data encoded is a type description formed by the tags described here. TYPEREF tag does not describe an decoded data, it only indicates that the type of the encoded data was previously described in the same type description. It is followed by a varint indicating the negative offset (in bytes) to the description of the type, as zero being the byte just before the tag.

##### Examples:
```
  Value    = "union LinkedListNode { LinkedListNode, void };"
  Metadata = TYPE
  Encoded  = UNION
             02      -- varint<2>
             TYPEREF
             02      -- varint<2> # offset of two bytes before TYPEREF
             VOID
```
#### DYNAMIC
This tag indicates that the data is encoded preceded by the description of its type.

```
Metadata: DYNAMIC
Encoded : type<T> T<value>
```

##### Examples:
```
  Value    = true (as bit)
  Metadata = DYNAMIC
  Encoded  = BIT          -- type
             01           -- bit<true>

  Value    = 127 (as varint)
  Metadata = DYNAMIC
  Encoded  = VARINT       -- type
             7F           -- varint<127>

  Value    = {1,127,128,255,256} (as list of varint)
  Metadata = DYNAMIC
  Encoded  = LIST VARINT  -- type
             05           -- varint<N=5>
             01           -- varint<1>
             7F           -- varint<127>
             80 01        -- varint<128>
             FF 01        -- varint<255>
             80 02        -- varint<256>
```

#### OBJECT
This tag indicates that the encoded data has a unique identity of its own (selfness) associated with it in this stream. As a result of this, the same value might appear again the stream and shall be decoded as a the same value and not another value with the identical contents (copy of it). After the tag there must be the description of the type of the data encoded.

The value is encoded as a varint indicating if the value is encoded for the very first time in the stream (varint is 0) or if the value is reappearing. In the latter case the varint is a negative offset to the first byte of the first (and only) serialization of the value.

```
Metadata: OBJECT type<T>
Encoded : varint<offset> (offset == 0 ? T<value> : <empty>)
```

##### Examples:
```
  Value    = A=(1,B) B=(2,C) C=(3,A)
  Metadata = OBJECT TUPLE 02 VARINT TYPEREF 04
  Encoded  = 00    -- varint<0>   # offset zero, value follows
             01    -- varint<1>   # 1st value of tuple 'A'
             00    -- varint<0>   # offset zero, value follows
             02    -- varint<2>   # 1st value of tuple 'B'
             00    -- varint<0>   # offset zero, value follows
             03    -- varint<3>   # 1st value of tuple 'C'
             06    -- varint<6>   # offset of six bytes before
```

#### EMBEDDED
This tag indicates that the data is encoded preceded by a varint containing the size of the encoded representation of the data. Data encoded this way can be ignored or partially decoded without compromising the decoding of the remainder of the stream. The tag is followed by the description of the type of the data encoded.

```
Metadata: EMBEDDED type<T>
Encoded : varint<length> T<value>
```

##### Examples:
```
  Value    = {1,127,128,255,256}
  Metadata = EMBEDDED LIST VARINT
  Encoded  = 09    -- varint<9>   # encoded length
             05    -- varint<N=5>
             01    -- varint<1>
             7F    -- varint<127>
             80 01 -- varint<128>
             FF 01 -- varint<255>
             80 02 -- varint<256>
```


### Semantic Tags
The second set of tags are the ones used to associate additional semantics to the type. This additional semantic might indicate a language or application specific concept (like a class) that shall realize the decoded value. For example we shall describe a two new types with structure 'tag<list> tag<varint>' but one must describe a table of Lua containing integer numbers and the other 'userdata' of Lua containing a C array of 'long'. This additional semantic should be described in each type representation. To do such we will use the tags described in this section.

#### SEMANTIC
This tag indicates that the data encoded is associated with additional semantics indicated by a id encoded as stream encoded just after the tag. The actual type of the encoded type is described after this stream.

```
Metadata: SEMANTIC stream<ID> type<T>
Encoded : T<value>
```  

[Non-Standard Tags]

All tag values larger than 127 (varint of 2 bytes) indicates that the data encoded is associated with additional semantics indicated by the tag value. The actual type of the encoded type is described after this stream.

The purpose of this tag is similar to 'tag<semantic>' but are inteded for domain-specific extentions to this specification.

Metadata: varint< N>127 > type<T>
Encoded : T<value>

### Abbreviation Tags
Some value semantics are very common in programming languages in general. Therefore we define some abbreviation for usual semantics associated with common structure used to represent them.

#### NULL
Value associated with the null semantics. Some languages differ between a null value and absence of value (void), therefore this additional tag might be useful to make this distinction.

  NULL = VOID

#### BYTE
A tag to indicate an integer encoded in binary form in a pack of 8 bits.

  BYTE = ARRAY 08 BIT # intepreted as an octet instead of a array of bits.

#### CHAR, WCHAR
Tags to indicate characters encoded in a single (ASCII) or two bytes (UTF-16) using the native charset of the platform.

  CHAR  = BYTE          # interpreted as character
  WCHAR = ARRAY 02 BYTE # interpreted as wide-character of two-bytes

#### STREAM, STRING, WSTRING
Tags to indicate byte streams and strings of simple or wide characters.

  STREAM  = LIST BYTE
  STRING  = LIST CHAR
  WSTRING = LIST WCHAR 

#### UINT16, UINT32, UINT64
A tag to indicate an integer encoded in binary form in multiple bytes using the native endianess of the platform.

  UINT16 = ARRAY 02 BYTE # interpreted as unsigned integer
  UINT32 = ARRAY 04 BYTE # interpreted as unsigned integer
  UINT64 = ARRAY 08 BYTE # interpreted as unsigned integer

#### SINT16, SINT32, SINT64
A tag to indicate a signed integer encoded in binary form (two's complement) in multiple bytes using the native endianess of the platform.

  SINT16 = ARRAY 02 BYTE # interpreted as signed integer
  SINT32 = ARRAY 04 BYTE # interpreted as signed integer
  SINT64 = ARRAY 08 BYTE # interpreted as signed integer

#### VARINTZZ
A tag to indicate a varint Zig-Zag as described by Google's Protocol Buffers.

  VARINTZZ = VARINT # interpreted as varint zig-zag

#### SIMPLE, DOUBLE, QUAD
A tag to indicate a real number encoded as in floating-point format defined by IEEE 754 using the native endianess of the platform.

  SIMPLE = ARRAY 04 byte # IEEE 754 simple-precision
  DOUBLE = ARRAY 08 byte # IEEE 754 double-precision
  QUAD   = ARRAY 10 byte # IEEE 754 quadruple-precision

#### TIME, DATE
Some good format to represent time and dates?

  TIME = ???
  DATE = ???

#### SET
A tag do indicate a list of values without repetition and where order is irrelevant.
  SET type<T> = LIST type<T>

#### MAP
A tag do indicate a map of values of one type to values of another type, which is described as a list of pairs containing a mapped value to its related value. The mapped values does not repeat and the order of the pairs are irrelevant.

  MAP type<K> type <T> = LIST TUPLE 02 type<K> type <T>


##Stream Representation
Disclaimer: Subject to change.

To get an understanding of how the encoded format looks in a bytestream we will show an example. Here we use a stream containing 3 diffrent messages. 

 1. MetaA: LIST VARINT - List of integers
 2. MetaB: TUPLE 02 STRING STRING - Tuple consisting of two strings.
 3. MetaC: MAP STRING VARINT      - Map from string to integer

When encoding this in a stream the stream will look as follows. 

```
[MetaA][List of varints data][MetaB][Tuple of strings][MetaC][map from strings to ints]
```
Each message is disconnected from the preceding message. That is each message is in it's own scope. This scope affects all OJBECT and TYPEREF tags. It is not possible to share objects or type information between messages. In the case where this is prefereable all messages that share typing information and/objects should be packed together into a single message and sent as such. To do that simply pack the messages into a tuple. This would look as what follows.

MetaD: Tuple 03 MetaA MetaB MetaC 

Having this joined type the message stream is transforms to the following: 

````
[MetaD][List of varints][tuple of strings][map from string to int]
````
##Structural and Semantically compatable
We make a distinction between structural compatability and semanticall compatability. It is possible for a message to be structurally compatable but not semantically compatable and vice verse. To highlight what is meant by structural and semantically compatable messages a few examples are given:

 A. [Tuple 02 INT32 INT32][0 1] 
 B. [Tuple 02 INT32 INT32][2 2]
 C. [Tuple 02 SEMANTIC "x" INT32 SEMANTIC "y" INT32][0 1]
 D. [Tuple 03 INT32 INT32 INT32][0 1 2]

Looking at these messages they have the following compatability. A is structurally compatable with B and C, however it is only semanticaly compatible with C. B is simmilar to A. C is structurally compatable with A and B but not semantically equivalent. D is neither structurally compatable nor semantically compatible with A,B or C.

Looksing at the examples it's clear that for two message to be both structurally and semantically compatible they must have the exact same metadata. This has some nice properties, typechecking between two messages can be performed by doing a singe memcmp between the metadata in the messages. 

Data that is structurally but not semanticaly compatible can at this time not be used together. However it could possibly be usefull to be able to perform a sort of casting between metadata that only differs in semantical compatability. Follows is an example of this:

Application A:
MetaA0: SEMANTIC "sorted" LIST VARINT

Application B:
MetaB0: SEMANTIC "sorted" LIST VARINT

Application C:
MetaC0: LIST VARINT


Lets assume that application A,B and C are nodes in a distrubuted network. They communicate using messages using their respective meta message data. Application A and B process the incomming data with the assuption that it will be sorted. Hence the semantic "sorted" tag. However application C can process any list sorted or not. One could make the case that when MetaA0 or MetaB0 are sent to application C that application C should simply be able to ignore the semantic "sorted" tag and process the list sent. This is essentialy a form of upcasting. A tag without semantics can be seen as a more general interpretation and one could argue that upcasting should be allowed. Currently no implicit upcasting is planned to be implemented but in the future there is the possibility of an explicit casting mechanism. 




















  


