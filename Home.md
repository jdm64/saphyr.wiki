## Current Todo Items

### Easy

* underscores in variable names (maybe restrict number of underscores in a row?)
* octal/hex/utf8 escape sequences in char/string literals (ex. \234 \xff \uffff )
* different but castable types in ternary operator ( cond? 0 : 4.9 )
* type aliasing (look at other languages for best syntax)
* add error if switch cases are not all the same type

### Medium

* anonymous inner union/struct ( struct s { union { int a, b; } } )
* pointers to arrays of no size (@[]int)
* line numbers in errors
* cast operator (look at other languages for best syntax)

### Hard

* constant expression folding
* column number and line snippet in errors
* constants for complex types (struct, array, vec)
* const type qualifier
* other type qualifiers (atomic, volatile). research what makes sense to add.

## Future Todo Items

### Easy

### Medium

### Hard