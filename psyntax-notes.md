### What is this?
As part of [R7RS support? · Issue #49](https://github.com/higepon/mosh/issues/49), we want to have a good understanding of how our current psyntax expander works.
### The official document
[The portable R6RS library and syntax-case system](https://conservatory.scheme.org/psyntax/r6rs-libraries/).
To run an r6rs script on your system, you'll need the following files:
- The script you want to run (say hello-world.ss).
- The host.r6rs.ss file for your platform. => we don't have one. But implemented in the backend.
- The pre-built/psyntax-host.pp file. => psyntax.scm

### psyntax entry point in Mosh
In ```VM::activateR6RSMode```, the VM loads compiled psyntax.scm. In pysntax/main.ss sexp read is executed as ```(compile-r6rs-top-level x*)```.

You can set ```isDebugExpand=true``` in ```activateR6RSMode(VM* vm, bool isDebugExpand) to see actual expanded results.

#### Example1
```
(import (rnrs))

(display "Hello, World")
=>
(begin (set! dummy (unspecified))
       (set! dummy (begin (display 'Hello, World) (void)))
       (set! mI1@mI0@dummy dummy) (void))
```

#### Example2
You can see pp is mapped to mJ198@mJ14@pp.
```
import (rnrs) (mosh pp))

(pp "Hello, World")
=>
(begin (set! dummy (unspecified))
       (set! dummy (begin (mJ198@mJ14@pp 'Hello, World) (void)))
       (set! mJ19d@mJ19c@dummy dummy) (void))
```

#### Example3
```
(import (rnrs) (srfi :176))

(display (version-alist))
=>
(begin (set! dummy (unspecified))
       (set! dummy (begin (display (mL12@mL11@version-alist)) (void))) (set! mL16@mL15@dummy dummy) (void))
```

You may wonder how ```(srfi :176)``` expanded.

### What psyntax is doing