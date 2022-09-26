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

### file extension
#### Expectations
- .sls for R6RS library
- .sds for R7RS library + (include .scm R5RS library)
- .mosh.sds > .sds
  - I think I saw this pattern but don't remember.
#### How we do it?
- psyntax
  - Extensions: ```'(".sls" ".ss" ".scm")``` are supported as extension of a library file.
  - Add sds here.
  - How do we treat .scm. Now it can be in R5RS format and cause malformed library error.

### library cache
- The existing library cache system should work OK. Except ```include```. Ideally we should recreate cache when included files are newer than cache.