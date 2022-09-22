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
   - [x] [Lookahead (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Lookahead.html)
     - lookahead token is stored in yychar.
   - [x] [Shift/Reduce (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Shift_002fReduce.html)
      - if shift/reduce conflicts, the parse chooses shift. eg) if ```expr then stmt else``` vs  ```if expr then```
   - [ ] [Precedence (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Precedence.html)
     - [x] [Why Precedence (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Why-Precedence.html)
     - [x] [Using Precedence (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Using-Precedence.html)
       - Use %left  or %right to let the parser know your choice.
     - [x] [Precedence Only (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Precedence-Only.html)
     - [x] [Precedence Examples (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Precedence-Examples.html)
     - [x] [How Precedence (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/How-Precedence.html)
     - [x] [Non Operators (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Non-Operators.html)
   - [x] [Contextual Precedence (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Contextual-Precedence.html)
     - ```%prec```
   - [x] [Parser States (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Parser-States.html)
   - [x] [Reduce/Reduce (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Reduce_002fReduce.html)
     - reduce/reduce conflict. Bison chooses to use the rule that appears first in the grammer file.
     - __REREAD THIS__
   - [x] [Mysterious Conflicts (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Mysterious-Conflicts.html)
     - __REREAD THIS__
   - [ ] [Tuning LR (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Tuning-LR.html)
   - [ ] [Generalized LR Parsing (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Generalized-LR-Parsing.html)
   - [ ] [Memory Management (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Memory-Management.html)
- [x] [Counterexamples (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Counterexamples.html)
- [x] [Graphviz (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Graphviz.html)
- [x] [Xml (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Xml.html)
- [x] [Debugging (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Debugging.html)
  - [x] [Tracing (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Tracing.html)
    - [x] [Enabling Traces (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Enabling-Traces.html)
    - [x] [Mfcalc Traces (Bison 3.8.1)](https://www.gnu.org/software/bison/manual/html_node/Mfcalc-Traces.html)
      - [x] Might be useful later.