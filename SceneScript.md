Format fully deciphered.

Decompiling not guaranteed to be fully deciphered, need to play around with custom line type values.

## File Structure

|Size in Bytes|Value|Description|
|--:|:--|:--|
|char[8]|"CatScene"|File Signature|
|int|CompressedSize|Compressed size of ScriptData|
|int|DecompressedSize|Decompressed size of ScriptData|
|byte[*CompressedSize*]|ScriptData|The contents of the scene script|

## ScriptData Structure

### Header

|Size in Bytes|Value|Description|
|--:|:--|:--|
|int|ScriptLength|Byte size of ScriptData - 16|
|int|InputCount|Number of Input Offsets|
|int|OffsetTable|Offset to String Offset Table|
|int|StringTable|Offset to String Table|

`EntryCount = (StringTable - OffsetTable) / 4`

### Input Offset Table

|Size in Bytes|Value|Description|
|--:|:--|:--|
|int|OffsetNext|Offset from Index to line after next input|
|int|Index|Index of line after input|
|*n=InputCount*||

### String Offset Table

`Position = sizeof(Header) + OffsetTable`

|Size in Bytes|Value|Description|
|--:|:--|:--|
|int|Offset|Offset of to String n|
|*n=EntryCount*|||

### String Table

`Position = sizeof(Header) + StringTable + Offsets[n]`

|Size in Bytes|Value|Description|
|--:|:--|:--|
|ushort|Type|Action performed by the line|
|*Null-terminated string*|Content|Content of the line|
|*n=EntryCount*|||