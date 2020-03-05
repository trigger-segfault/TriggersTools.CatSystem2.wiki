# Brute Forcing Kifint Archive Encryption

Some knowledge about Kifint Archives as described on other pages is assumed to be known when explaining the topics on this page.

### Terms

* [[KIF Archive]]
* [[V_CODEs]]
* [[Ciphers and PRNGs]]
* CRC-32
* Mersenne Twister
* Beaufort cipher

## Overview

This is not a necessary task to ever perform, but when you have an archive without the game, you may want to see what's inside.

First, were going to throw out the idea of just using a list of known V\_CODE2s, that's no fun, and isn't a foolproof solution.

BUT, if you test a known V\_CODE2 that results in 100% expected deciphered filenames, then you can save yourself from the trouble below.

## Notes

* CatSystem2 treats archive file names as case-insensitive, but what about extensions?
* In the end, each Beaufort key must be a value between 0-51.
* Because of the Mersenne Twister transform requiring the entry index, you cannot reliably find the key once and have it work for every entry. However, the this allows us to determine the original key value.
* We can make many assumptions about what the resulting fileName will look like.
* There are only a handful of common file extensions per each archive type.
* The inclusion of Upper and lowercase letters simplifies things, because an extension with upper and lowercase characters is almost always unexpected.
* Numbers and other symbols are constant and unchanged in the Beaufort cipher, so they can be used to guess the original filename.

## Machine Learning

Using known sets of expected file names, extensions, and archive names as a model, Machine Learning could be a viable, *albeit over-complicated*, approach to identifying what constitutes a "correct deciphered filename."