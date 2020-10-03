# Tool: mc.exe

The command line tool **mc** is used to compile [[CST Scene]] (`.cst`) scripts. It is available in many of the publicly released CatSystem2 toolsets.


## Usage

**Requires Japanese Locale and Shift JIS text files**

```cmd
usage: mc [filename]

arguments:
  filename  file name to convert (forces ".txt" extension)
```

### Notes

* mc does not output files based on the input file name, but instead based on the ["#" labels](http://cs2.suki.jp/manual/scene/reference/unique/next.html#label) present in a given script file. Forgetting to include *or change* the "#" label is a common mistake.
* mc outputs files using the input file's label names and `.cst` extension.

### Examples

#### Convert "op.txt" file
```cmd
mc op
```

#### Convert files with ".txt" extension
```cmd
mc *
```

## See Also

* [[CST Scene]]

### External links

* [CatSystem2 Manual: mc](http://cs2.suki.jp/manual/data/text/mc.html)
* [CatSystem2 Manual: "#" labels](http://cs2.suki.jp/manual/scene/reference/unique/next.html#label)
* [CatSystem2 Manual: Scene script](http://cs2.suki.jp/manual/scene/index.html)
* [CatSystem2 Toolset: Download](http://cs2.suki.jp/download)


***
## Todo:

- [ ] List full usage
- [ ] List wildcard support
- [ ] List different directory support
- [ ] `\` path slashes required?