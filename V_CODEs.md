**V\_CODE**s are two codes contained within the CatSystem2 executable resources that are used as keys for decryption and encryption.

## Resources

|Type|Name|Language|Description|
|:--|:--|:--|:---|
|KEY\_CODE|KEY|`0x0411`|Key to decrypt **V\_CODE**s|
|V\_CODE|DATA|`0x0411`|Unknown usage. Often present in `config/startup.xml`|
|V\_CODE2|DATA|`0x0411`|Used to decrypt [[Kifint]] archives|

## Decrypting

**V\_CODE**s are decrypted using the **KEY\_CODE** and [Blowfish cipher](https://en.wikipedia.org/wiki/Blowfish_(cipher)).