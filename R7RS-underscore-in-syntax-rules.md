### R7RS small
- (A) Underscores also match arbitrary input elements but are
not pattern variables and so cannot be used to refer to those
elements.
- (B) If an underscore appears in the 〈pattern literal〉s
list, then that takes precedence and underscores in the
〈pattern〉 match as literals. Multiple underscores can ap-
pear in a 〈pattern〉

### Examples
(1) underscore matches the input element 'foo but '_ should not refer the element. So '_ is returned.
```
(define-syntax underscore
  (syntax-rules ()
    ((foo _) '_)))
(underscore foo) => _
```

(2)
```_``` is in 〈pattern literal〉, so ```_``` matches as literal.
```
(define-syntax underscore
  (syntax-rules (_)
    ((foo _) '_)
    ((foo x) 'other)))
(underscore foo) => 'other
(underscore _) => '_
```
```