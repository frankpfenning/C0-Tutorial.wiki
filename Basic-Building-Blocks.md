The basic building blocks of C0 program are types, [expressions](#Expressions), statements, functions, and libraries. We first review them in general before going into more detail on each.

## Types

C0 has a very stringent type system. Every variable has a unique type, every function takes arguments of fixed types and returns a result of a fixed type, and (with one exception) every expression of the language has a unique type. This greatly aids reasoning about programs, one of the main purposes C0 was designed for.

The following are the basic types of C0:

* `int`. This is the basic numeric type, with integers in the range from -2<sup>31</sup> to 2<sup>31</sup>-1. See [[Ints]].
* `bool`. This is the type of booleans, containing only truth values true and false. They are used pervasively in conditionals, loops, and annotations. See [[Booleans]].
* `char`. This is the type of ASCII characters, written as 'c'. For details, see [[Characters]].
* `string`. This is the type of strings, which are written as `"this is a string!"`. See [[Strings]].
* `t[]` (arrays). For any type `t`, there is a type `t[]` for arrays whose elements have type `t`. Arrays must be explicitly allocated with a fixed size; array accesses (reads and writes) are checked to be in bounds. See [[Arrays]].
* `t*` (pointers). For any type `t`, there is a type `t*` for pointers to a value of type `t`. Pointers are either null or the result of explicit allocation. Dereferencing a pointer to obtain the stored value will explicitly check that the pointer is not null. See [[Pointers]].
* `struct s` (structs). We can declare structs (also known as records) to have multiple fields of arbitrary types. We write `struct s` for the type of structs with name `s`.  Structs must be explicitly allocated. Functions do not pass structs directly, but only pointers to structs or arrays of structs. See [[Structs]].

## Expressions 

Expressions in C0 have a unique type.  They are evaluated to return a value of the given type; what happens with this value depends on where the expression occurs in a program.  In the simplest scenario, we are in the [[coin]] interpreter so the value of an expression is simply printed back.  For example


## Example Program

```c
int fact(int x)
//@requires x >= 0;
{
  if (x == 0)
    return 1;
  else  
    return x * fact(x-1);
}
```
