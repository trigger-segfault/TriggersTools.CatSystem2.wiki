# Brute Forcing Kifint Archive Encryption

⚠️ **WORK IN PROGRESS** ⚠️

Some knowledge about Kifint Archives as described on other pages is assumed to be known when explaining the topics on this page.

### Terms

* [[KIF Archive]]
* [[V_CODEs]]
* [[Ciphers and PRNGs]]
* CRC-32
* Mersenne Twister
* Beaufort cipher

## Overview

KIF Archives use two independent modes of encryption:

|Affects|Parameters|Post-calculations|
|:-|:-|:-|
|File Name|CRC-32 of the game's `V_CODE2` (external)|1. CRC + Index<br/>2. Mersenne Twister<br/>3. Sum of MT bytes & 0xFF<br/>4. Beaufort cipher [A-z]|
|File Data|Mersenne Twister of archive key's Length (internal)|1. Blowfish cipher

Because these two types of information are independently encrypted, you can easily perform operations or tests on just one set without running the extra calculations on the other.

***

This is not a necessary task to ever perform, but when you have an archive without the game, you may want to see what's inside.

First, were going to throw out the idea of just using a list of known V\_CODE2s, that's no fun, and isn't a foolproof solution.

BUT, if you test a known V\_CODE2 that results in 100% expected deciphered filenames, then you can save yourself from the trouble below.

### Realistic use-cases

**Mangled filenames:** Some older patches created for CatSystem2 games contain incorrectly deciphered filenames, and as such, can be unmangled through two applications of the Beaufort cipher. The resulting keys only require the same difference as that of the original two keys, so the first transform can just use a key of zero.

## Notes

* CatSystem2 treats archive file names as case-insensitive, but what about extensions?
* In the end, each Beaufort key must be a value between 0-51.
* Because of the Mersenne Twister transform requiring the entry index, you cannot reliably find the key once and have it work for every entry. However, the this allows us to determine the original key value.
* We can make many assumptions about what the resulting fileName will look like.
* There are only a handful of common file extensions per each archive type.
* The inclusion of Upper and lowercase letters simplifies things, because an extension with upper and lowercase characters is almost always unexpected.
* Numbers and other symbols are constant and unchanged in the Beaufort cipher, so they can be used to guess the original filename.

# Scoring Accuracy

There is no guaranteed solution to determining the the validity of the resulting filename, but there are many assumptions that can be worked off of in most scenarios.

## Patterns

* Comparing the extension.
* Comparing the name.
* Non alpha characters are important giveaways.

## The Biggest Hack

* Compare resulting order to alpha-numeric (win32) order of each item in the archive.

## Machine Learning

Using known sets of expected file names, extensions, and archive names as a model, Machine Learning could be a viable, *albeit over-complicated*, approach to identifying what constitutes a "correct deciphered filename."

### Properties of this Beaufort cipher

* Symmetrical transform (the same key works both ways)
* Reciprocal transform (the same algorithm works both ways)
* Reversed cipherset (input A-z -> output z-A)
* Shifted index ("AAAB" -> "ABCE", before reversing)
* More than one transformation will not obscure the text anymore.
* An even number of transforms will result in a fixed cipher index offset for all characters in the text.
* No character in Text ciphered with different keys can ever match (will fail at index 0 or match)
