# CatSystem2 Engine Versions

The `cs2.exe` executable comes with every game, it may not have the same name, or even the same extension (like `.bin`), but it must be present in order to run the game. In almost every scenario, this executable will have the same File Version Information such as executable name of `cs2.exe`, company of ARES inc. (c), etc.

The File Version Numbers, present in these executables are a helpful way to gauge what features a game makes use of, or supports. This includes handling possible changes to file formats, especially with newer versions supporting more methods of localization.


## Known Versions

Below are the known executable File Versions of existing CatSystem2 games. Development Toolsets provides for free are marked in bold. Games from different sources may have different versions or unnecessarily modified binaries.

|Version    |Source|
|:----------|:-----|
|`1.0.1.10` |**CatSystem2 Toolset v2.00**|
|`2.6.1.67` |**CatSystem2 Toolset v3.01**|
|`2.6.1.67` |The Fruit of Grisaia (Steam)|
|`2.6.1.70` |Idol Magical Girl Chiru Chiru Michiru Part 1 (Steam)|
|`2.6.1.70` |Idol Magical Girl Chiru Chiru Michiru Part 2 (Steam)|
|`2.6.1.72` |The Eden of Grisaia (Steam)|
|`2.6.1.73` |The Labyrinth of Grisaia (Steam)|
|`2.6.1.73` |The Leisure of Grisaia (Steam)|
|`2.6.1.73` |The Afterglow of Grisaia (Steam)|
|`2.6.1.73` |The Melody of Grisaia (Steam)|
|`2.6.1.73` |Himawari (Steam)|
|`2.6.1.74` |**CatSystem2 Toolset v4.01**|
|`2.6.1.76` |Newton and the Apple Tree|
|`2.6.1.76` |Nekopara Vol.3 (Steam)|
|`2.6.1.76` |Nekopara Vol.3 (JP)|
|`2.6.1.80` |ISLAND|
|`2.6.1.90` |Happiness 2 (JP)|


## Version Differences

CatSystem2 Toolset v3.01 (`2.6.1.67`) and up all contain V_CODE2 codes time encrypt [[KIF Archives|KIF Archive]]. Newer versions will usually have (at most) a higher build number: `Major.Minor.Revision.Build`. For example, NEKOPARA Vol.3 has a Version of `2.6.1.76`, *which is two revisions higher than the engine provided in the CatSystem2 toolset v4.01!*  This difference is enough for the added support of `.cstl` scenes, and leaps and bounds of improvements to localization support. The highest encountered version is `2.6.1.90` with Happiness 2, while most easily-accessible games have versions ranging between `2.6.1.67` and `2.6.1.76`

For the most part, you can run any game with slightly different engine versions, as long as they don’t depend on any newer features (when going down in revisions), or use outdated formats (when going up in revisions). For example, it's possible the added localization support in `2.6.1.76` may be problematic, as many files are now read in UTF-8 encoding. It’s unclear if the game can determine the difference.


## Modified Binaries

Encountered with Steam's distribution of *The Fruit of Grisaia*, and *NEKOPARA Vol.3*, both executables have significant differences from those obtained elsewhere like Denpasoft.

For The Fruit of Grisaia, the executable had all of its resources changed to the language ID `1033` en-US (different from translating), there's even a comment in the file version created by the tool used to modify it. This is non-standard, and not done in any future games, but it’s good to watch out for, especially when looking for specific resources with a language ID.

For NEKOPARA Vol.3, it seems the entire assembly was encrypted or obfuscated in such a way to decompiling software would fail to find more than 4 functions due to excessive use of function pointers. (It's possible this was just corrupted, but very little has been looked to into on this, it's only known that other distributions of NEKOPARA Vol.3 can be inspected normally.