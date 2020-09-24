# Mersenne Twister

> *🚧 This page is a work in progress*

[Mersenne Twister](https://en.wikipedia.org/wiki/Mersenne_Twister) is an extremely common Pseudo-Random number generator used by CatSystem2 for encryption, *and in-game graphics randomization.* CatSystem2 uses a [MT19937int 1999/10/29](http://www.math.sci.hiroshima-u.ac.jp/~m-mat/MT/VERSIONS/C-LANG/991029/mt19937int.c) variant. This specific variant can be identified by the seeding operation, which performs 2 multiplications of `69069` (`0x10dcd`) on the seed for each value in the state.

## Encryption

Mersenne Twister randomization is used for generating 32-bit keys, that see use in other encryption methods, such as: [[Blowfish ciphers|Blowfish cipher]] and [[Beaufort ciphers|Beaufort cipher]].

In [[KIF Archives|KIF Archive]], Mersenne Twister is seeded and used to generate the `"__key__.dat"` entry's Offset and then Length fields, which are then seeded into Mersenne Twister again to encrypt file data with a [[Blowfish cipher|Blowfish cipher]].


## Code examples

[Mersenne Twister](https://en.wikipedia.org/wiki/Mersenne_Twister) is a commonly used pseudorandom number generator. It is used during decryption for [[KIF Archive]]s in two different places to generate decryption keys and unobfuscate file names. Each use of Mersenne Twister first seeds the PRNG then generates **one** `uint32` value. After this, that seeded Mersenne Twister is no longer used.

The exposed class structure during code samples using Mersenne Twister will look as such:

```cs
class MersenneTwister {
    // Create a new initialized Mersenne Twister instance
    public MersenneTwister(uint seed);

    // Set the seed of a Mersenne Twister instance and generate a new 32-bit integer.
    public uint SetSeed(uint seed);
    public uint GenRand();

    // Constructs and seeds a Mersenne Twister PRNG then generates one random value
    public static uint GenRand(uint seed);
}
```

## Implementation

The implementation of Mersenne Twister used by CatSystem2, is the 1999/10/29 version of `MT19937` developed by Makoto Matsumoto and Takuji Nishimura and made publicly available online below. It is very likely that these are the exact source files used in CatSystem2's code. In the assembly, there are multiple implementations of the same `Seed` functions for Real numbers and Integers, they each have their own static `mt` state fields, and there's also another Integer static implementation (identical as far as I can tell) inside the assembly. The variant of mt19937 used for real numbers is [MT19937-1 1999/10/29](http://www.math.sci.hiroshima-u.ac.jp/~m-mat/MT/VERSIONS/C-LANG/991029/mt19937-1.c), which was identified by the float64 constant `2.3283064370807974e-10`, (represented as `0x3df0000000100000` in binary).

* **Integer values:** [mt19937int.c (1999)](http://www.math.sci.hiroshima-u.ac.jp/~m-mat/MT/VERSIONS/C-LANG/991029/mt19937int.c)
* **Real numbers:** [mt19937-1.c (1999)](http://www.math.sci.hiroshima-u.ac.jp/~m-mat/MT/VERSIONS/C-LANG/991029/mt19937-1.c)
* **Integer values:** [mt19937int.c (1998)](http://www.math.sci.hiroshima-u.ac.jp/~m-mat/MT/VERSIONS/C-LANG/980409/mt19937int.c) *(never used by Cs2 directly)*
* **MT 1999/10/29:** [Source Files](http://www.math.sci.hiroshima-u.ac.jp/~m-mat/MT/VERSIONS/C-LANG/ver991029.html)


## See also

* [[KIF Archive]]
* [[Key Files]]
* [[V\_CODEs]]

### External links

* [Wikipedia: Mersenne Twister](https://en.wikipedia.org/wiki/Mersenne_Twister)
* [Makoto Matsumoto: Homepage](http://www.math.sci.hiroshima-u.ac.jp/~m-mat/eindex.html)
* [Maths.tcd: MT Untempering](https://www.maths.tcd.ie/~fionn/misc/mt.php#untempering)