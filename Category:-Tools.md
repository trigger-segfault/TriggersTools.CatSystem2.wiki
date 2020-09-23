# Category: Tools

Tools for use with CatSystem 1 and CatSystem 2.


> *🚧 This page is a work in progress*

## Standard programs

Standard programs included with CatSystem games.

|Program|Description|
|:------|:----------|
|cs.exe|CatSystem(1) Game engine binary|
|||
|cs2.exe|CatSystem2 Game engine binary. Often renamed and given icon of game, sometimes changed to `.bin` extension|
|cs2conf.exe<br>*cs2conf.dll*<br>*cs2confx.dll*|Game engine settings. Always an `.exe` underneath, even though all newer games use `.dll` extension. "cs2confx" name seen in much newer engine versions|
|BootMenu.exe|Optional launch window. (Un)Install, Launch, Config. Often renamed and given icon of game. Not always same location as "cs2.exe"|
|Install.exe<br>Uninst.exe|(Un)Installer programs. Validates registration key, performs decryption for `.int.FWP` files, and generates "key.dat"|
|emotedriver.dll|Cel-shaded character graphics "E-Mote" library. Excluded by games not "E-Mote", "cs2.exe" will not support its' functions. Games using "E-Mote" seem not to support standing character graphics, i.e. `cg Tchar,1,5,3`|

### Unrelated programs

Miscellaneous programs occasionally included with CatSystem2 games. Usually created by VN developers.

|Program|Description|
|:------|:----------|
|*Generic Launcher.exe*|Grisaia (English localization) wrapper. Changes font settings in `setup.xml` after being generated on first launch (due to bug not respecting "startup.xml" font). Hardcodes "cs2.exe" name to run|

***

## Official tools

Official tools for the CatSystem2 engine, made available in many of the publicly released CatSystem2 toolsets.

|Tool|Type|Description|
|:---|:---|:----------|
|[[ac.exe\|Tool: ac.exe]]|CMD|Compile [[ANM Animation]] (`.anm`) scripts|
|[[mc.exe\|Tool: mc.exe]]|CMD|Compile [[CST Scene]] (`.cst`) scripts|
|[[fes.exe\|Tool: fes.exe]]|CMD|Compile [[FES Screen]] (`.fes`) scripts|
|[[ztpack.exe\|Tool: ztpack.exe]]|CMD|Create and extract [[ZT Package]] (`.zt`) files|
|[[MakeInt.exe\|Tool: MakeInt.exe]]|CMD|Create [[KIF Archive]] (`.int`) files|
|[[MakeCGList.exe\|Tool: MakeCGList.exe]]|CMD|Create CG List Table (`.dat`) files|
|[[WGC.exe\|Tool: WGC.exe]]<br>*WGCConf.ini*|GUI|Create and extract [[HG‐3 Image]] (`.hg3`), [[HG‐2 Image]] (`.hg2`), and other image formats|
|[[StView.exe\|Tool: StView.exe]]<br>*StView.ini*<br>*StView.set*|GUI|Sprite viewer for [[HG‐3\|HG‐3 Image]] and [[HG‐3\|HG‐2 Image]] images. Requires extracting graphics and extensive setup in "StView.ini"|
|[[wsd.exe\|Tool: wsd.exe]]|GUI|Compile [[WSS Particle]] (`.kcs`) *(and other?)* scripts, potential for reversing [[KCS Script]] format|
|[[pcmtag.exe\|Tool: pcmtag.exe]]|GUI|Create PCM TAGs (`.tag`) for positions in audio files|


***

## User-made tools

> *🚧 (external links until section table is finished)*

* [asmodean: exkifint and hgx2bmp](http://asmodean.reverse.net/pages/exkifint.html)
* [Dodder's Closet: Kamikaze tools](http://www.doddlercon.com/main/?p=120)
* [morkt: GARbro archive browser](https://github.com/morkt/GARbro)
* [marcussacana: CatSceneEditor and Debug enabler](https://github.com/marcussacana/CatSceneEditor)
* [trigger-segfault: Grisaia Sprite Viewer](https://github.com/trigger-segfault/GrisaiaSpriteViewer)
* [trigger-segfault: Grisaia Extractor and organizer](https://github.com/trigger-segfault/GrisaiaExtractor)


***

## See also

* [[File Formats]]
* [[Debug Mode]]

### External links

* [CatSystem2 Toolset: Download](http://cs2.suki.jp/download)