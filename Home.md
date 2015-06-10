## Current Todo Items

### Easy

* underscores in variable names (maybe restrict number of underscores in a row?)
* octal/hex/utf8 escape sequences in char/string literals (ex. \234 \xff \uffff )
* different but castable types in ternary operator ( cond? 0 : 4.9 )
* type aliasing (look at other languages for best syntax)
* add error if switch cases are not all the same type

### Medium

* make a real auto type instead of null. fix issue where error building type is an auto type
* anonymous inner union/struct ( struct s { union { int a, b; } } )
* pointers to arrays of no size (@[]int)
* line numbers in errors
* cast operator (look at other languages for best syntax)
* multi-level break/redo/continue with negative numbers is a parse error
* alignof operator

### Hard

* constant expression folding
* column number and line snippet in errors
* constants for complex types (struct, array, vec)
* const type qualifier
** string literals should return const pointer
* other type qualifiers (atomic, volatile). research what makes sense to add.
* function default arguments
* File imports, build system with many files
* dynamic size array using llvm push/pop stack and alloca type, size

## Future Grand Ideas

* smart/unique pointers

> ^^int a; // smart pointer
>
> ^int b;  // unique pointer

* function overloading

> overload sum {
>
>   int sum_i(int a, int b) { }
>
>   int sum_l(int64 a, int64 b) { }
>
> }

* operator overloading

> \#[oper(+)]  // attribute
>
> MyType add(MyType other) {}

* object orientated programming with classes (user defined name mangling)
* Macros/Mixins like the c preprocessor but handled by the compiler
