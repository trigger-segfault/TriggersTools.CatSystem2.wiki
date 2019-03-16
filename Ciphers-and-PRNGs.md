The methods listed below are known algorithms that are used for decryption in one or more file type. Exposed class structures are included to facilitate the use of these algorithms in code samples.

# Blowfish

[Blowfish](https://en.wikipedia.org/wiki/Blowfish_(cipher)) is a cipher algorithm that works in blocks of 8 bytes. The encrypted and decrypted data is always the of the same length. It is used to decrypt [[V_CODEs]] and [[KifintArchive]] entries and entry data.

**Important Note:** Setting the key for a Blowfish cipher is *much* more expensive than the decryption process. It's highly recommend you keep a copy of your seeded Blowfish class handy so that you do not need to set the key every time.

Because Blowfish works in blocks of 8 bytes, the cipher may only decrypt lengths of bytes that are divisible by 8.
* For [[KifintArchive]]s, any remaining bytes are not passed when decrypted.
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

[Mersenne Twister](https://en.wikipedia.org/wiki/Mersenne_Twister) is a commonly used pseudorandom number generator. It is used during decryption for [[KifintArchive]]s in two different places to generate decryption keys and unobfuscate file names. Each use of Mersenne Twister first seeds the PRNG then generates **one** `uint32` value. After this, that seeded Mersenne Twister is no longer used.

The exposed class structure during code samples using Mersenne Twister will look as such:

```cs
static class MersenneTwister {
    // Constructs and seeds a Mersenne Twister PRNG then generates one random value
    public static uint GenRand(uint seed);
}
```