# Tool: pcmtag.exe

The graphical interface tool **pcmtag** used to create PCM TAGS (`.tag`) that point towards one or more sample position in an audio file of the same name. It is available in many of the publicly released CatSystem2 toolsets.


> *🚧 This page has not been started yet*

## Usage

### Notes

* The entered path of the audio file **must** use `\` path slashes.
* The behavior of searching for the input audio file (and outputting the `.tag` file is confusing.
    * The default directory search is ".\sound\tag", paths relative to the "pcmtag.exe" work too, but it will then attempt to output the tag file at ".\sound\tag\<working\relative\path>".
    * Using ".." for parent directories disables this behavior for some reason, and results in the tag file being saved in the same folder as the audio file.
* Failure to save the tag file will still clear the 'Modified' program flag. Meaning the Save button is disabled until another change is made.

## See also

### External links

* [CatSystem2 Manual: pcmtag](http://cs2.suki.jp/manual/data/text/pcmtag.html)
* [CatSystem2 Toolset: Download](http://cs2.suki.jp/download)


***
## Todo:

- [ ] Add page content
- [ ] Add images
- [ ] Add UI translation
- [ ] List locale requirements