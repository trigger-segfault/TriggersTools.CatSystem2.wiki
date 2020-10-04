# CatSystem 1 + 2 Documentation Wiki

<!-- ![Cs2Icon](https://i.imgur.com/GGlRNQr.png) -->

<p align="center"><img alt="CatSystem2 Demo Title" src="https://i.imgur.com/MrFFLZK.png"></p>

**TriggersTools.CatSystem2** is a library designed to make working with CatSystem 2 file formats quick and easy. This wiki, however, is aimed at information on the CatSystem 1 + 2 engines in general like: File Specifications, undocumented functionality, localization, patching, and so on.

<img align="left" src="https://i.imgur.com/JNtMQIy.png" alt="CatSystem 1 icon, featuring a cat and the text CatSystem"/> **CatSystem 1**, (abbreviated **Cs** with no '1'), is Japanese visual novel engine for Windows.<br>
It's first and last VN releases appeared in 1999 through 2002. It was developed by **Usagi Club**, who later formed into **Cat Works Team**. The engine is used for other semi-VN gameplay types, like common drop down puzzle games. The final releases on this engine were a joint effort with **Windmill**.

<img align="left" src="https://i.imgur.com/GGlRNQr.png" alt="CatSystem 2 icon, featuring Manju and the text CS2"/> **CatSystem 2**, (abbreviated **Cs2**), is a Japanese visual novel game engine for Windows (and other systems: PSVita, Android, Switch).<br>
Its first VN release appeared in 2004. It is developed by **Windmill** (ARES inc.), who presumably had fully absorbed **Cat Works Team** by this time.</sup><br>
CatSystem 2's mascot character is **Manju**: ![Manju :3](https://i.imgur.com/X6YJhQR.png) who appears on the Cs2 program icon.

<!--Previously the engine **CatSystem 1**, (abbreviated **Cs**, and without the 1) appeared in the late 90's, and was primarily written by the Cat Works Team. In the team's final VN releases, Cat Works Team collaborated with Windmill, which is when the shift to the new **CatSystem 2** engine was observed.-->

***

> *🔦 __The Wiki Home and sidebar Table of Contents is outdated__*<br>
> *Many new and completed Wiki pages __still__ have no links leading to them.*<br>
> *Use the __Pages List__ in the sidebar for a complete look at the Wiki and latest information.*

***


## Wiki main pages

* **[[General Info]]** - Important information to known before working with CatSystem 2
* **[[File Formats]]** - File specifications and decryption
* **[[Encryption Methods]]** - In-depth explanation on CatSystem 2 encryption
* **[[Decompiling]]** - Decompiling `.anm`, `.cst`, and `.fes` scripts into compilable text files
* **[[Localization]]** - Hurdles when translating Cs2 games
* **[[Debug Mode]]** - Activating and using in-game Cs2 debugging tools
* **[[Shift JIS]]** - Notes on the Japanese character encoding used by CatSystem 1 + 2
* **[[Tools and Programs|Category: Tools]]** - Comprehensive list of known tools for CatSystem 1 + 2, and individual pages documenting them
* **[[Engine Transplants]]** - Ongoing study of modifying game internals with newer Cs2 engine versions, for localization and compatibility

### Games tested against

> *🚧 This list needs updating, at least 20 different samples of CatSystem 1 + 2 games and trials have been inspected since*

This is a list of all games that have been involved in testing of the CatSystem 2 library, which helps improve knowledge of the file formats and other functionality.

**This list is in dire need of expansion outside of Grisaia games and the Cs2 Toolset.**

* **[Cs2 Toolset v4.01](http://cs2.suki.jp/download)** - `.hg3` images, `.cst` scripts, `.fes` scripts, Debug Mode
* **[Grisaia no Kajitsu](https://vndb.org/v5154)** - `.hg3` images, [Msg. RNG](https://youtu.be/oS6jlOWyQA8), [Spr. Viewer](https://github.com/trigger-death/GrisaiaSpriteViewer)
* **[Grisaia no Meikyuu](https://vndb.org/v7723)** - `.hg3` images, `.cst` scripts, Debug Mode, [Msg. RNG](https://youtu.be/oS6jlOWyQA8), [Spr. Viewer](https://github.com/trigger-death/GrisaiaSpriteViewer)
* **[All Grisaias (not PT)](https://vndb.org/v5154)** - `.hg3` images, [Spr. Viewer](https://github.com/trigger-death/GrisaiaSpriteViewer)

## Helpful resources

* **[Windmill Wikipedia](https://en.wikipedia.org/wiki/Windmill_(company))**
* **[Hacking the Grisaia](http://www.doddlercon.com/main/?p=171)** - Localization

### Useful projects

* **[morkt/GARbro > CatSystem](https://github.com/morkt/GARbro/tree/master/ArcFormats/CatSystem)** - Visual Novels resource browser
* **[marcussacana/CatSceneEditor](https://github.com/marcussacana/CatSceneEditor)** - Scene Editor and Debug Patcher
* **[Inori/FuckGalEngine > CatSystem2](https://github.com/Inori/FuckGalEngine/tree/master/CatSystem2)**
* **[regomne/chinesize > CatSystem2](https://github.com/regomne/chinesize/tree/master/CatSystem2)**
* **[trigger-segfault/GrisaiaExtractor](https://github.com/trigger-segfault/GrisaiaExtractor)**
* **[trigger-segfault/GrisaiaSpriteViewer](https://github.com/trigger-segfault/GrisaiaSpriteViewer)**
* **[trigger-segfault/catsystem-py](https://github.com/trigger-segfault/catsystem-py)** - development from TriggersTools.CatSystem2 has migrated here
* **[Dodder's Kamikaze tools](http://www.doddlercon.com/main/?p=120)** - Localization tools
* **[Dodder's Hacking the Grisaia](http://www.doddlercon.com/main/?p=171)** - Localization tools
* **[asmodean's exkifint & hgx2bmp](http://asmodean.reverse.net/pages/exkifint.html)**

### Japanese links ![🇯🇵](https://i.imgur.com/A5zE07w.png)

If you cannot read Japanese, then it is recommended to view these links with Google Chrome. You may also use Google Translate's webpage translation service, but Google Chrome is faster and has the ability to turn on and off translations. It's important to note that when viewing the translated CatSystem 2 manual, whitespace will not always be correct. You should turn off and on translations to compare how the whitespace should actually be when reading the manual's codeblocks.

* **[Windmill Wikipedia](https://ja.wikipedia.org/wiki/%E3%81%86%E3%81%84%E3%82%93%E3%81%A9%E3%81%BF%E3%82%8B)**
* **[CatSystem2 Wikipedia](https://ja.wikipedia.org/wiki/CatSystem2)**
* **[Windmill Homepage (18+)](http://windmill.suki.jp/index.html)**
* **[CatSystem2 Homepage](http://cs2.suki.jp/)**
* **[CatSystem2 Manual](http://cs2.suki.jp/manual/)**
* **[CatSystem2 Download](http://cs2.suki.jp/download)**