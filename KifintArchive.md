Format fully deciphered.

*This format has been fully known for a long time.*

# File Structure

|Data Type|Value|Description|
|--:|:--|:--|
|`char[4]`|"KIF"|File Signature|
|`uint32`|EntryCount|Number of entries in archive|

### Entry Table

`N = EntryCount`

|Data Type|Value|Description|
|--:|:--|:--|
|`char[64]`|FileName|Name of the entry's file or "\_\_key\_\_.dat"|
|`uint32`|Offset|The offset to the entry's data|
|`uint32`|Length|The length of the entry's data|

### EntryData Table

`Position = Entries[n].Offset`<br/>
`N = EntryCount`

|Data Type|Value|Description|
|--:|:--|:--|
|*byte[Entries[n].Length]*|Data|The raw data of the file|

# Decryption

KIFINT archives are usually not readable without decryption.

## Requirements

|Key Name|Location|
|--:|:--|
|V\_CODE2|A resource in the CatSystem2 executable|
|"\_\_key\_\_.dat"|An entry in EntryTable with this FileName|

### Key: V\_CODE2

See [[V_CODEs]] for more information on how to acquire the **V\_CODE2**.

### Key: "\_\_key\_\_.dat" Entry

The **"\_\_key\_\_.dat"** entry in the EntryTable signifies that the archive is encrypted, if it is not present, no decryption is necessary, and the **V\_CODE2** is not required either.

The **"\_\_key\_\_.dat"** entry has the same size as an Entry structure, but the values have different uses.

|Data Type|Value|Description|
|--:|:--|:--|
|`char[64]`|"\_\_key\_\_.dat"|Signifies this is the key entry|
|`uint32`|Unknown||
|`uint32`|Seed|The seed to pass to Mersenne Twister|