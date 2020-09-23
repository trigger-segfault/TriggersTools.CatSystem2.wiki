# Tool: ztpack.exe

The command line tool **ztpack** is used to create and extract [[ZT Package]] (`.zt`) archive files. It is available in many of the publicly released CatSystem2 toolsets.


> *🚧 This page is a work in progress*

## Usage

```cmd
usage: ztpack [out file] [file] [file] ...

arguments:
  out file  output file name (with extension)
  file      file name or folder to pack

options:
  TODO      unpack mode
```

### Notes

* ztpack requires at least one file to pack. This is a limitation of the `.zt` format.
* ztpack *can* pack subdirectories and files (through use of wildcards), however, it *cannot* properly unpack them. Note that subdirectories are an explicitly supported part of the `.zt` format.

### Examples

#### Package "sys\_sac.zt" with ".wav" files in "sac" folder
```cmd
ztpack sys_sac.zt "..\sound\sac\*.wav"
```

<!--
```cmd
ztpack OPT? sys_sac.zt "export\sys"
```-->

## See also

* [[ZT Package]]

### External links

* [CatSystem2 Manual: ztpack](http://cs2.suki.jp/manual/data/setup/ztpack.html)
* [CatSystem2 Manual: Export file](http://cs2.suki.jp/manual/fes/code/export.html)
* [CatSystem2 Toolset: Download](http://cs2.suki.jp/download)


***
## Todo:

- [ ] List full usage (unpack usage)
- [ ] List wildcard support
- [ ] List locale requirements
- [ ] `\` path slashes required?
- [ ] `.zt` out file extension required?