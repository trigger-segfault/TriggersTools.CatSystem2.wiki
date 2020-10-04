# Tool: ac.exe

The command line tool **ac** is used to compile [[ANM Animation]] (`.anm`) scripts. It is available in many of the publicly released CatSystem2 toolsets.


## Usage

```cmd
CatSystem 2 Animation Script compiler
usage: ac [file] [file] ...

arguments:
  file      file name(s) to convert (including extension)
```

### Notes

* ac outputs files using the input file name and `.anm` extension.

### Examples

#### Convert "anm\_01.txt" file
```cmd
ac anm_01.txt
```

#### Convert files with ".txt" extension
```cmd
ac *.txt
```


## See Also

* [[ANM Animation]]

### External links

* [CatSystem2 Manual: ac](http://cs2.suki.jp/manual/data/image/ac.html)
* [CatSystem2 Toolset: Download](http://cs2.suki.jp/download)


***
## Todo:

- [ ] List locale requirements
- [ ] List different directory support
- [ ] `\` path slashes required?