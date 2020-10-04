# Tool: MakeCGList.exe

The command line tool **makecglist** is used to compile CG List Tables (`.dat`) used for 'encountered' CG registration and display. It is available in many of the publicly released CatSystem2 toolsets.


## Usage

```cmd
CatSystem 2 CG Registration List data creator
usage: MakeCGList <listfile> [outfile]

arguments:
  listfile  list file name to convert (with extension)
  outfile   output file name (with extension)
            (uses listfile with ".dat" if excluded)
```

### Notes

* makecglist outputs files using the input file name and `.dat` extension if outfile is excluded.

### Examples

#### Convert "cglist.txt" file to "cglist.dat"
```cmd
MakeCGList cglist.txt
```

#### Convert "list.txt" file to "cglist.dat"
```cmd
MakeCGList list.txt cglist.dat 
```

## See Also

### External links

* [CatSystem2 Manual: MakeCGList](http://cs2.suki.jp/manual/data/setup/mcgl.html)
* [CatSystem2 Manual: CG list table](http://cs2.suki.jp/manual/data/setup/cglist.html)
* [CatSystem2 Toolset: Download](http://cs2.suki.jp/download)


***
## Todo:

- [ ] List locale requirements
- [ ] List different directory support
- [ ] `\` path slashes required?