# Tool: MakeCGList.exe

The command line tool **makecglist** is used to compile CG List Tables (`.dat`) used for 'encountered' CG registration and display. It is available in many of the publicly released CatSystem2 toolsets.


## Usage

```cmd
usage: makecglist [filename]

arguments:
  filename  file name to convert (with extension)
```

### Notes

* makecglist outputs files using the input file name and `.dat` extension.

### Examples

#### Convert "cglist.txt" file
```cmd
makecglist cglist.txt
```

## See Also

### External links

* [CatSystem2 Manual: MakeCGList](http://cs2.suki.jp/manual/data/setup/mcgl.html)
* [CatSystem2 Manual: CG list table](http://cs2.suki.jp/manual/data/setup/cglist.html)
* [CatSystem2 Toolset: Download](http://cs2.suki.jp/download)


***
## Todo:

- [ ] List full usage
- [ ] List wildcard support
- [ ] List locale requirements
- [ ] List different directory support
- [ ] `\` path slashes required?
- [ ] `.txt` file extensions required?