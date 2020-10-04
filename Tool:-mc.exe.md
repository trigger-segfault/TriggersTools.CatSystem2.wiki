# Tool: mc.exe

The command line tool **mc** is used to compile [[CST Scene]] (`.cst`) scripts. It is available in many of the publicly released CatSystem2 toolsets.


## Usage

**Requires Japanese Locale and Shift JIS text files when non-ASCII characters are present**

```cmd
CatSystem 2 Message (scene script) compiler
usage: mc [/u] [[/x] [/l] [/d]] [file] [file] ...

arguments:
  file      file name(s) to convert (forces ".txt" extension)
  /u        update only (don't rewrite unchanged scene files)

debug arguments:
  /x        no compression
  /l        add source filename, other unknown changes
  /d        unused?
```

### Notes

* mc does not output files based on the input file name, but instead based on the ["#" labels](http://cs2.suki.jp/manual/scene/reference/unique/next.html#label) present in a given script file. Forgetting to include *or change* the "#" label is a common mistake.
* mc outputs files using the input file's label names and `.cst` extension.
* mc supports C/C++-like include statements at the top of script files, with no quotes around the filename.
* mc implicitly includes `&macro.txt` if found in the same directory. Macros are functions or statements prefixed with `%`, and behave similar to C/C++. It's untested whether macros can be defined elsewhere, or if `&macro.txt` is parsed with special behavior. mc expands (compiles away) macros, so they are never encountered in `.cst` files.
    * In the mc assembly, the name `&macro.sts` is observed, but its usage is unknown.

### Examples

#### Convert "op.txt" file
```cmd
mc op
```
*or*
```cmd
mc op.txt
```


#### Convert files with ".txt" extension
```cmd
mc *
```
*or*
```cmd
mc *.txt
```

## See Also

* [[CST Scene]]

### External links

* [CatSystem2 Manual: mc](http://cs2.suki.jp/manual/data/text/mc.html)
* [CatSystem2 Manual: "#" labels](http://cs2.suki.jp/manual/scene/reference/unique/next.html#label)
* [CatSystem2 Manual: Scene script](http://cs2.suki.jp/manual/scene/index.html)
* [CatSystem2 Toolset: Download](http://cs2.suki.jp/download)
* [marcussacana: CatSceneEditor](https://github.com/marcussacana/CatSceneEditor)
* [Dodder's Closet: Hacking the Grisaia](http://www.doddlercon.com/main/?p=171)

***
## Todo:

- [ ] List different directory support
- [ ] `\` path slashes required?