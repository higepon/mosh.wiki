### include
#### R7RS
```
(include 〈string1〉 〈string2〉 . . . ) syntax
(include-ci 〈string1〉 〈string2〉 . . . ) syntax
```
> effectively re-
place the include or include-ci expression with a begin
expression containing what was read from the files. 

#### How we do it in psyntax
- psyntax
  - It has ```(include <string>)```. The behaviour matches R7RS.
- We should rewrite ```(include s1 s2 ...)``` to multiple ```(include s)```.
- We should support ```(include path)``` where path="x.scm" and x.scm is locating in the same directory as the including library.

### file extention

### library cache