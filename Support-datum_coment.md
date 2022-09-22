### First step
Rewrite Reader.y in a way that R7RS describes list and dot list.
```
〈datum〉 −→ 〈simple datum〉 | 〈compound datum〉
| 〈label〉 = 〈datum〉 | 〈label〉 #
〈simple datum〉 −→ 〈boolean〉 | 〈number〉
| 〈character〉 | 〈string〉 | 〈symbol〉 | 〈bytevector〉
〈symbol〉 −→ 〈identifier〉
〈compound datum〉 −→ 〈list〉 | 〈vector〉 | 〈abbreviation〉
〈list〉 −→ (〈datum〉*) | (〈datum〉+ . 〈datum〉)
〈abbreviation〉 −→ 〈abbrev prefix〉 〈datum〉
〈abbrev prefix〉 −→ ’ | ` | , | ,@
〈vector〉 −→ #(〈datum〉*)
〈label〉 −→ # 〈uinteger 10〉
```

#### How do you express * and + in Bison grammer?
Per https://stackoverflow.com/questions/29235967/bison-one-or-more-occurrences-in-grammar-file

One or more:
```
declarations
    : declaration
    | declarations declaration
    ;
```

Zero or more:
```
declarations
    : /* empty */
    | declarations declaration
    ;
```
#### How to debug
- [parsing - How can I debug my flex/bison grammar? - Stack Overflow](https://stackoverflow.com/questions/50821203/how-can-i-debug-my-flex-bison-grammar)
##### [Debugging (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Debugging.html)
- [ ] [Algorithm (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Algorithm.html)
   - shift: push tokens to stack
   - reduce: matched a group of tokens is replaced by one token(= lhs in the grammer) in the stack.
   - reduce continues until the entire input down to a single grouping which is start symbol.
- [ ] [Counterexamples (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Counterexamples.html)
- [ ] [Graphviz (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Graphviz.html)
- [ ] [Xml (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Xml.html)
- [ ] [Debugging (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Debugging.html)