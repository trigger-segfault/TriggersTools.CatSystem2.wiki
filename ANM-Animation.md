Format somewhat deciphered except for 1 unknown 4-byte value and 20 zero-bytes after the header.

# File Structure

|Data Type|Value|Description|
|--:|:--|:--|
|`char[4]`|"ANM”|File Signature|
|`uint32`|Unknown||
|`uint32`|LineCount|Number of lines in animation script|
|`byte[20]`|Unknown|Seems to always be zeros|

## AnimationLine Table

These always immediately precede the previous AnimationLine’s Parameters.

`N = LineCount`

|Data Type|Value|Description|
|--:|:--|:--|
|`uint32`|Type|Action performed by the line|

### AnimationLine Parameter Table

These always immediately precede each AnimationLine.

`N = 8`

|Data Type|Value|Description|
|--:|:--|:--|
|`bool32`|IsVariable|True if Value is the index of a variable|
|`uint32`|Value|Value of parameter or index of Variable|

## LineTypes

At the time of writing, every line type is known, as their names were ripped from the ac.exe binary file and then tested via compiling.

Every command after `if` is undocumented and untested, for the `ifx` family of commands, [var] and [value] may be in the opposite order.

`x = command name`<br/>
`[x] = required parameter`<br/>
`(x) = optional parameter`

|Command|Val|Description|
|:--|:--|:--|
|[ID] [min] (max)|`0`|Display image Id for range of frames|
|set [var] [min] (max)|`1`|Set variable from range of values|
|loop [var] [label]|`2`|Jump to label if variable-- > 0|
|jump [label]|`3`|Jump to label|
|if [var] [label]|`4`|Jump to label if variable > 0|
|ife [var] [value] [label]|`5`|Jump to label if variable == value|
|ifn [var] [value] [label]|`6`|Jump to label if variable != value|
|ifg [var] [value] [label]|`7`|Jump to label if variable > value|
|ifs [var] [value] [label]|`8`|Jump to label if variable < value|
|ifge [var] [value] [label]|`9`|Jump to label if variable >= value|
|ifse [var] [value] [label]|`10`|Jump to label if variable <= value|
|max [param]|`11`|Unknown functionality|
|blend [param]|`12`|Unknown functionality|
|disp [bool]|`13`|Set visibility of image?|
|pos [x] [y]|`14`|Set position of image?|
|wait [min] [max]|`15`|Wait for range of frames?|
|add [var] [value]|`16`|Add value to variable?|
|sub [var] [value]|`17`|Subtract value from variable?|

## About Compiled Parameters

If a command has an optional parameter, this parameter will **always** be present whether or not it was specified. In the case of (max), it’s value will be the same as [min].

Command parameters that ask for a variable do not set the IsVariable flag in the parameter normally. In fact, it’s possible to pass a variable in its place (with @) and the variable’s value will be the index of the variable. (This is untested!)

Labels in animation scripts get converted to the index of the first command after the label when compiled. A label at the beginning of the file will have a value of 0 in the parameter.

All AnimationLines have 8 parameters no matter the number of parameters the LineType requires, any parameters after the total count will be ignored.

## About Script Parameters

The three types of parameter are:
* `14` (a number)
* `@5` (a variable)
* `label` (a label name)

Each parameter type can be used for any paremeter of any command. If a label is used for a parameter not asking for a label, then the result will be a parameter with its value set to the label index. (Which is what happens even with parameters asking for labels.)