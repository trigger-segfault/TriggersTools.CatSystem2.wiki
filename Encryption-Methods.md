# Encryption Methods

The methods listed below are known algorithms of encryption/decryption and obfuscation employed by CatSystem2 in one or more file types. Exposed class structures are included in many pages to facilitate the use of these algorithms in code samples.

|Entry|Topic|
|:----|:----|
|[[Beaufort cipher]]|Symmetric cipher to encrypt CatSystem2 text data.|
|[[Blowfish cipher]]|Symmetric cipher to encrypt CatSystem2 binary data.|
|[[CRC‐32/CS2\|CRC‐32]]|Modified CRC-32 checksum to convert `V_CODE`s to seeds for Mersenne Twister.|
|[[Mersenne Twister]]|Pseudo-Random number generator used to create random cipher keys.|
|[XOR cipher](https://en.wikipedia.org/wiki/XOR_cipher)|Simple encryption method of XOR'ing individual bytes or values, has various uses|

### Structures using encryption

The topics below cover formats and information CatSystem2 performs encryption *on*.

|Entry|Topic|
|:----|:----|
|[[V\_CODEs]]|Game ID strings used to generate seeds for Mersenne Twister.|
|[[Key Files]]|Verification files checked on launch by CatSystem2.|
|[[KIF Archive]]|Game archives containing all assets, and the brunt of most encryption.|
|[[CsPack Archive\|Format: CsPack Archive]]|Old game archives, using XOR encryption for file data offsets|
|[[Brute Forcing KIF Archives]]|Discussion on the possibilities of brute forcing the the filename encryption in KIF Archives, due to the simplicity of Beaufort ciphers.|

<!--
The methods listed below are known algorithms that are used for decryption in one or more file type. Exposed class structures are included to facilitate the use of these algorithms in code samples.

# Blowfish

[Blowfish](https://en.wikipedia.org/wiki/Blowfish_(cipher)) is a cipher algorithm that works in blocks of 8 bytes. The encrypted and decrypted data is always the of the same length. It is used to decrypt [[V_CODEs]] and [[KIF Archive]] entries and entry data.

**Important Note:** Setting the key for a Blowfish cipher is *much* more expensive than the decryption process. It's highly recommend you keep a copy of your seeded Blowfish class handy so that you do not need to set the key every time.

Because Blowfish works in blocks of 8 bytes, the cipher may only decrypt lengths of bytes that are divisible by 8.
* For [[KIF Archive]]s, any remaining bytes are not passed when decrypted.
* For [[V\_CODEs]], the **V\_CODE** data buffer size must be rounded up to the next 8 bytes in size.

The exposed class structure during code samples using Blowfish will look as such:

```cs
class Blowfish {
    // Constructs and initializes a blowfish cipher with the specified key
    public Blowfish(byte[] key);

    // Encrypt/Decrypt the buffer and output to the same buffer
    public void Encrypt(byte[] buffer);
    public void Decrypt(byte[] buffer);
}
```

# Mersenne Twister

[Mersenne Twister](https://en.wikipedia.org/wiki/Mersenne_Twister) is a commonly used pseudorandom number generator. It is used during decryption for [[KIF Archive]]s in two different places to generate decryption keys and unobfuscate file names. Each use of Mersenne Twister first seeds the PRNG then generates **one** `uint32` value. After this, that seeded Mersenne Twister is no longer used.

The exposed class structure during code samples using Mersenne Twister will look as such:

```cs
static class MersenneTwister {
    // Constructs and seeds a Mersenne Twister PRNG then generates one random value
    public static uint GenRand(uint seed);
}
```
-->