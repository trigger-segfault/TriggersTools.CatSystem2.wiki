# Tool: MakeInt.exe

The command line tool **makeint** is used to create [[KIF Archive]] (`.int`) archive files. It is available in many of the publicly released CatSystem2 toolsets.


> *🚧 This page is a work in progress*

## Usage

```cmd
usage: makeint [out file] [file] [file] ...

arguments:
  out file  output file name (with extension)
  file      file name or folder to pack
```

### Notes

* makeint generally requires the file extension to be included when using wildcard paths.
* makeint may unexpectedly include path slashes in file entry names when using wildcard paths incorrectly.
* The maximum file entry name length is 63 bytes (31 bytes with older CatSystem2 engines).

### Examples

#### Create "config.int" with ".xml" files, "nametable.csv", and "cglist.dat"
```
makeint ..\master\config.int "..\system\config\*.xml" "..\system\config\nametable.csv" "..\tool\MakeCGList\cglist.dat"
```

## See also

* [[KIF Archive]]

### External links

* [CatSystem2 Manual: Folder structure](http://cs2.suki.jp/manual/system/folder.html)
* [CatSystem2 Toolset: Download](http://cs2.suki.jp/download)


***
## Todo:

- [ ] List full usage
- [ ] List wildcard support
- [ ] List locale requirements
- [ ] `\` path slashes required?
- [ ] `.int` out file extension required?