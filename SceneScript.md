Format fully deciphered, no unknown values!

Decompiling not guaranteed to be fully deciphered, need to play around with custom line type values.

# File Structure

|Data Type|Value|Description|
|--:|:--|:--|
|`char[8]`|"CatScene"|File Signature|
|`int`|CompressedSize|Compressed size of ScriptData|
|`int`|DecompressedSize|Decompressed size of ScriptData|
|*byte[CompressedSize]*|ScriptData|The contents of the scene script|

## ScriptData Structure

### Header

|Data Type|Value|Description|
|--:|:--|:--|
|`int`|ScriptLength|Size of ScriptData excluding `sizeof(Header)`|
|`int`|InputCount|Number of Input Offsets|
|`int`|OffsetTable|Offset to String Offset Table|
|`int`|StringTable|Offset to String Table|

`EntryCount = (StringTable - OffsetTable) / 4`

### Input Offset Table

`N = InputCount`

|Data Type|Value|Description|
|--:|:--|:--|
|`int`|OffsetNext|Offset from Index to line after next input|
|`int`|Index|Index of line after input|

### String Offset Table

`Position = sizeof(Header) + OffsetTable`<br/>
`N = EntryCount`

|Data Type|Value|Description|
|--:|:--|:--|
|`int`|Offset|Offset of to String n|

### String Table

`Position = sizeof(Header) + StringTable + Offsets[n]`<br/>
`N = EntryCount`

|Data Type|Value|Description|
|--:|:--|:--|
|`ushort`|Type|Action performed by the line|
|*null-terminated string*|Content|Content of the line|