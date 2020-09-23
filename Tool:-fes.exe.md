# Tool: fes.exe

The command line tool **fes** is used to compile [[FES Screen]] (`.fes`) scripts. It is available in many of the publicly released CatSystem2 toolsets.


## Usage

```cmd
usage: fes [filename]

arguments:
  filename  file name to convert (requires extension)
```

### Notes

* fes outputs files using the input file name and `.fes` extension.

### Examples

#### Convert "title.txt" file
```cmd
fes title.txt
```

#### Convert files with ".txt" extension
```cmd
fes *.txt
```

## See Also

* [[FES Screen]]

### External links

* [CatSystem2 Manual: fes](http://cs2.suki.jp/manual/data/text/fes.html)
* [CatSystem2 Manual: Screen script](http://cs2.suki.jp/manual/fes/fes.html)
* [CatSystem2 Toolset: Download](http://cs2.suki.jp/download)


***
## Todo:

- [ ] List full usage
- [ ] List wildcard support
- [ ] List locale requirements
- [ ] List different directory support
- [ ] `\` path slashes required?
- [ ] `.txt` script extensions required?