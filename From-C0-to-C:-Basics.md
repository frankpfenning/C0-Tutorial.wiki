C0 is a safe subset of C. As we coded C0 programs, we wrote [[contracts|Contracts#wiki-contracts]], we compiled with `-d` flag to make sure we catch any bugs before they become big headaches and huge time wasters. Transitioning from C0 to C can be a rocky road, unless you are very careful and do some planning ahead. But we need to warn you, no matter how much you prepare, there is no way to completely avoid many of C's nuances. They may include weird interpretations, implementation-dependent behavior and undefined program behavior. This tutorial will cover some of the basic ideas of transitioning from C0 to C programming. This guide is **only intended** for those who are familiar with C0 and now want to make a transition to C programming language. A good resource for learning C is the book titled "[The C Programming Language](http://en.wikipedia.org/wiki/The_C_Programming_Language)" by Brian Kernighan and Dennis Ritchie, who originally designed and implemented the C language. They were also involved with co-designing the Unix operating system. The C language and an UNIX operating system are closely intertwined.

## Quick Tutorial
We have organized this tutorial in such a way, that you can [quickly](#wiki-quick-guide) find some helpful ideas when transitioning from C0 to C. In particular we briefly introduce some familiar C0 concepts such as [arrays](#wiki-arrays), [integers](#wiki-integers), [booleans](#wiki-booleans), [pointers](#wiki-pointers), [structs](#wiki-structs) and [strings](#wiki-strings) and then move on to introduce some things that are in C but were not covered in C0. The list includes, [function pointers](#wiki-function_pointers), [generic data types](#wiki-generics), [C macros](#wiki-c-macros), [header files](#wiki-header-files), [C preprocessing](#wiki-pre-processor), [separate compilation](#wiki-separate-compilation) and [C standard IO](#wiki-standard-io). We recommend that you start with this [quick guide](#wiki-quick-guide) that explains familiar C0 constructs and how they look in C as well as some of the [constructs in C](#wiki-new-things) that you have not seen so far in C0. 

## Detailed Section
We have also developed a detailed section that cover more material and show more examples to explain C concepts in [some detail](#wiki-some-depth).  We also include extra concepts such as [file IO](#wiki-file-io)that can be useful in upstream courses. If you would like to start with the table of content of the detailed section [click here](#wiki-toc) 

<a name="wiki-quick-guide">
## A Quick Tutorial
Lets take a look at some of the familiar C0 constructs and how they look like in C.
<a name="wiki-arrays">
### Arrays
An array is an aggregate data structure that contains data elements of the same type (we call arrays homogeneous data structures). In C0, we define arrays of type `t` as `t[]`. So we can have integer arrays as `int[]` or boolean arrays as `bool[]`. We allocated arrays in C0 as follows.

```c0
int[] A = alloc_array(int, 10);
```

In C, arrays that are explicitly allocated on the heap are indistinguishable from pointers. C does not know how long your array is or even what type of data it holds.  In other words, it is the programmer's responsibility rather than the compiler's to track this information. So the C0 code above can be converted to C as follows.

```c
int* A = calloc(10, sizeof(int));  <--- include <stdlib.h> to access calloc 
or
int* A = xcalloc(10, sizeof(int)); <--- a safe version of calloc is xcalloc (validates A != NULL)
                                   <--- include <xalloc.h> 
```

`calloc` is a function that is included in the C standard library <stdlib.h> with the prototype 
```c
void* calloc (size_t num, size_t size);  <--- size_t is defined in stddef.h as an unsigned int  
```

`calloc` takes the number of elements as the first argument and the size of each element (in bytes) as the second argument and returns a memory block of total size (num&times;size) bytes (initialized to 0). The `sizeof` operator, which is implementation dependent, returns the number of bytes necessary to hold the data type. We note that `sizeof(int)` can return 32, 64 or even 128. The function `calloc` returns a `void*` (pointer to data of arbitrary type), an address that holds the starting location of a memory block of (num&times;size) bytes. It is possible that calloc may return a `NULL` pointer if it is not able to allocate the requested heap-allocated memory. We can avoid testing for `NULL` pointers by using xcalloc instead (included in the CMU-based `xalloc` library). The following code allocates an array of 10 integers and initializes the all elements to zero.

```c
int* A = xcalloc(10, sizeof(int));
```
 
`A` here is just a pointer to a block of memory. Why is its type `int` important then?  For one, the compiler can produce a warning or error if you are trying to use it inconsistently.  Second, when we dereference the array `A` as `A[i]`, then it needs to calculate the address of element `i` in the array based on the size of each element.

In C0, arrays are always heap-allocated. But in C, we can also allocate arrays on the stack. A stack-allocated array `A` of type `t` has the form

```c
t A[constant_expression];
```

constant-expression must be an integral expression and must have a value > 0. The type t can be any standard type such `int` or `char`, a struct, or even another array.

Stack-allocated arrays are fixed in size and are discarded when variable `A` goes out of scope. You can read more about stack-allocated and heap-allocated arrays in the section on [Declaring, Initializing and Accessing C arrays](#wiki-declare-initialize).

<a name="wiki-integers">
### Integers
Integer are a fundamental data type in all programming languages. There are infinitely many integers and a ﬁnite subrange of them can be represented directly in computers. In C0, we use 32-bit signed integers, and all C0 integers obey the rules of modular arithmetic. However in C, there are **signed** and **unsigned** integers. Integers can be typed as `short int`, `int`, or `long int` indicating allocation of different memory sizes, an implementation dependent detail. Integers of different sizes can be converted to each other. Even a character (type `char`) can be treated as an integer (type `int`). This provides a great deal of flexibility in managing data types in your code, but it may also introduce some strange behavior. 

**Signed versus unsigned integers**<br>
Any integer declared as an `int` is by default a signed integer. Signed integers in C may not obey the laws of modular arithematic. But unsigned integers are always positive or zero and obeys the laws of modular arithmetic. If int's are represented by 32-bits, then unsigned int's range from 0 to 2<sup>32</sup>-1. Integers can be cast between types, but we must be careful in doing so. For example, a long int can be casted to an int as

```c
long int x = 83748572718389549;   /*initialize x to some large value*/;
int y = (int)x;  /* cast long int x to an int y */
```

Depending on the implementation (int, long and short can be the same size), this may truncate or extend the data from one type to another. So for example, we can do the following.

```c
int x = 256;
char ch = (char)x;
```

In this case, assuming `sizeof(char)` is 1, then `ch` will contain only the lowest order byte of `x`.  You can also cast signed data types to unsigned types and vice versa.

We can convert between signed and unsigned integers. For example,

```c
int x = -10;
unsigned int y = (unsigned int)x;
```

In this case, -10 will be converted to an unsigned integer by adding `UINT_MAX + 1` where `UINT_MAX` is defined in the header file `<limits.h>`.  It is the maximal value that can be stored in an unsigned integer.

We can also mix expressions that contains signed and unsigned ints. For example,

```c
unsigned int x = 45;
int y = -56;
int z = x + y;
unsigned int uz = x + y;
```

In the case of expression `x + y`, the signed integer `y` is converted to an unsigned integer before adding `x` and `y` in the unsigned mode. The result is then converted back to signed or unsigned type based on expression on the left hand side (`int z` or `unsigned int uz`).

<a name="wiki-booleans">
### Booleans

In C0, we used the type `bool`. But there is no data type bool in C. Instead we can use the library `<stdbool.h>` to have access to a defined type `bool` and constants `true` and `false`.  Internally, these are just integers, where `true` is `1` and `false` is `0`.  Boolean operations interpret all non-zero values as true and zero as false.  For example even if x and y are integers, we can still do the following. 

```c
x&y    <---  bitwise operator & is applied to x and y and returns 0 (false) or some non-zero value
x&&y   <---  logical operator && is applied to x and y and returns 0 or 1. 
```

Therefore using constructs such as

```c
while (x&y) {...}    <--- this loop can run for ever unless x&y=0 
while (x&&y) {...}   <--- this loop can run for ever unless x=0 or y=0
while (1) {...}      <--- this is an infinite loop unless you break
while (0) {...}      <--- this loop never runs
```

are all legal, but may not be what you want.

<a name="wiki-pointers">
### Pointers<br>
In C0 and C, pointers are defined the same way. A pointer is an address in memory. A pointer to a data type `t` is defined as `t*`. For example, in C and Co we can define a pointer to an integer as 

```c
int* ptr;   <--- define pointer in C and C0
```

One difference you find in C is that, you can use the unary address-of operator (&) to find the address of any data location. For example, consider the following C code.

```c
int x = 10;
int* ptr = &x;
printf("The value of x is %d and the address of x is %p\n", x, ptr);
```

The output shows the value of x and the address of x. The unary & operator when applied to the operand x (&x) gives the address of where the operand x is stored in memory. Even pointer variables have addresses. Consider the following code where we print the address of the pointer variable ptr.

```c
int x = 10;
int* ptr = &x;
printf("The address of the ptr is &ptr = %x\n", &ptr);
```

**Validating pointers**<br>
pointers must be validated by testing for NULL pointer. When calling calloc or malloc (from stdlib.h) we always need to perform NULL checks as follows. 

```c
int* ptr = calloc(10,sizeof(int));
if (ptr != NULL) {...}
```

But you can avoid NULL checks by using the CMU-based (not standard C) library `xalloc.h` that contains the `xcalloc` and `xmalloc` functions.

A pointer can be dereferenced only if it is not null. Even then, you may dereference an illegal block of memory and can cause the program to display undefined behavior. For example, consider this code.

```c
char ch = 'a';
int* ptr = (int*)&ch;  
*ptr = 1000;
```

What is the problem here? The char ch is allocated only the sizeof(char) bytes. But as we dereference the ptr, we dereference sizeof(int) bytes, an illegal access of memory that we may not get a warning about.

<a name="wiki-structs">
### structs<br>
A struct is just an aggregate type, consisting of several data elements stored together of potentially different types. Compare this to arrays, which is an aggregate of elements of the same type. Structs must be explicitly declared. We use very similar syntax in C and C0 to declare structs. For example, a struct representing a point in two-dimensional space (such as the location of a pixel in an image), could be declared in C and C0 as

```c0
struct point {
 int x;
 int y;
};
```

The expression `sizeof(struct point)` returns the number of bytes necessary to hold a `struct point` data type. As we work with pointers and structs in C, we must be very careful. For example, `sizeof(struct point)` returns the total number of bytes necessary to hold the x and y fields in the struct. But `sizeof(struct point*)` only returns the bytes necessary to hold an address. It is also important to note that

```c
sizeof(t*)
```

always returns the same value regardless of type t. That is, sizeof(int*) and sizeof(char*) and sizeof(bool*) for are all the same value.

<a name="wiki-strings">
### Strings

In C and C0, string is a sequence of characters. In C0, strings are immutable, which means we cannot modify a string once it has been constructed. However in C, strings are mutable. Also C strings are NUL (`'\0'`) terminated. Here is an example of C0 and C strings.

```c
string s ="me";                    <--- C0 code

char* s = malloc(strlen("me")+1);  <--- C code
strcpy(s, "me");
```

In C0, memory was implicitly allocated to hold the sequence of characters `"me"` (plus any overhead) and the string s was initialized to `"me"`. In C, we had to explicitly allocate the string of length `"me"` (equals to 2) plus 1 extra character for the `NUL` char. The behavior of the program is undefined if less memory is allocated or `NUL` character missing. We also note that the `strcpy` function included in the `<string.h>` library will add the NUL character to end of the string `"me"`. You can read more about [C strings](#wiki-c-strings) later in this tutorial.

<a name="wiki-new-things">
# Not in C0, but in C

There are many things you will learn about C programming in the future. For the purpose of this tutorial we will discuss few things such as [function pointers](#wiki-function-pointers), [generic data types](#wiki-generic-data), [C macros](#wiki-c-macros), [header files](#wiki-header-files), [C pre_processor](#wiki-pre-processor), [standard IO](#wiki-standard-io), [detecting memory leaks](#wiki-using-valgrind), and [separate compilation](#wiki-separate-compilation) that were not covered in C0.

<a name="wiki-function_pointers">
## Function pointers

Function is itself is not a variable. But we can define pointers to functions, we call **function pointers**. The function pointers can be stored in arrays, passed to other functions and can be returned from other functions. A notation to declare the type of a function pointer is somewhat opaque. For example, a declaration such as

```c
int (*fn)(int x, int y);
```

actually declares a function pointer `fn`. The main confusion here is where the actual function pointer is placed in the declaration. Unlike declaring other pointers (eg: int* ptr) where the pointer variable ptr is placed at the end, in the above declaration, the pointer variable is actually placed in the middle.

### Getting function pointers

We don't allocate space for function pointers like we do for pointers to integers or structs; instead, we use the address-of operation to get the address of an existing function. To use the function pointer declared above, we need an actual function with the same signature. For example, we can consider a simple sum function as

```c
int sum(int x, int y) {return x+y;}
```

and use function pointer defined above as

```
*fn = &sum;   
```

Since fn is a function pointer, we dereference the pointer as `(*fn)`.

### Using function pointers

Having access to function pointers in C makes it possible to do elegant things such as passing a function as an argument to another function. A good example of passing a function pointer to another function is the qsort function. The qsort function prototype defined as

```c
void qsort(void *base, size_t nmemb, size_t size, int(*compar)(const void *a, const void *b)); 
```

takes a pointer to a compare function as its fourth argument. Here is an example of a compare function that can be used with qsort above.

```c
int intcompare(const void* a, const void* b){
    int x = *((int*)a);   <--- cast void* to int* before dereference
    int y = *((int*)b);   <--- cast void* to int* before dereference
    return (x-y);
}
```

The intcompare function returns positive, zero or negative value based on content stored at a and b. The qsort function can then be used as follows.

```c
int A[3] = {4,1,3};   <---- define a stack-allocated array of size 3 and initializes elements
qsort(A, 3, sizeof(int), &intcompare);  <--- calls the qsort function on array A
```

More details about how to use function pointer are given in the section on [Function Pointers](#wiki-function-pointers). 

<a name="wiki-generics">
## Generic data types in C

A useful feature of C is the ability to define a pointer to an arbitrary type. We call this `void*`. Defining a pointer to an arbitrary type allows us to develop generic C libraries without having to bind data to any particular type. The type `void*` can also be used for multiple purposes.
Here we define a stack-allocated array of pointers and initialize each element to point to an array of ints.

```c
#define n 3
int A[n]={3,1,2};
void* ptr[n];
for (int i=0; i<n; i++) {ptr[i]=&A[i];}
```
Now if we need to print the content of array A using the indirect references in ptr array, we must do the following.

```c
for (int i=0; i<n; i++) {
  printf ("%d ", *((int*)ptr[i]));
}
```
Since we can **never dereference** a void*, we cast the pointer to an int* before dereferencing as an int. 
A longer discussion on [Generic Data Types in C](#wiki-generic-data) is given later.

<a name="wiki-c-macros">
## C macros

A macro allows us to define expressions that is replaced by a text during pre-compilation process. A generic form of a macro substitution is
```
#define name replacement_text
```

Here is an example.
```c
#define size 10
```

allows us to use size throughout our program. But size is actually replaced by 10 after the pre-processing stage. This accomplishes two things. One, it makes the code more readable. The second is that, because it is a just a text replacement, there is no overhead associated with macro substitutions (unlike defining a constant or variable). We can do other interesting things with macro substitutions. For example we can define a C macro for C0 alloc function as follow,

```c
#define alloc(t) (xcalloc(1,sizeof(t)))
```

This allows us to use C0 construct alloc in our C code without having to convert all alloc statements to calloc since compiler will take care of that during pre-preprocessing stage. Similarly, we can use a macro substitution for C0 function alloc_array as

```c
#define alloc_array(t,n) (xcalloc(n,sizeof(t)))
```

In both cases, after the pre-processing stage, any code with alloc(t) will be replaced by the corresponding macro definition. For example, here is how alloc looks in your C0 code and after conversion to xalloc in C code.

```
int* ptr = alloc(int);                <--- C0 code

int* ptr = (xcalloc(1,sizeof(int)));  <--- C code after macro substitution
```

C macros are a great way to improve the readability and manageability of your code.

<a name="wiki-header-files">
## header files
C has a rich collection of header files that can be included with your code. Here are some of the header files that may be of use.

```
#include <assert.h>     <--- useful for debugging programs
#include <stdio.h>      <--- include functions such as printf and scanf for IO
#include <stdlib.h>     <--- includes malloc, calloc, rand etc
#include <math.h>       <--- common math functions such as abs, sqrt
#include <string.h>     <--- string processing functions strlen, strcpy, strcmp
#include <stdbool.h>    <--- bool type that represents TRUE(1) and FALSE(0)
#include <limits.h>     <--- limits of data types INT_MAX, INT_MIN, CHAR_MAX etc
#include <time.h>       <--- time functions such as clock, difftime, time
```

You can also develop your own header files such as stack.h that can be included in your code as follows
```
#include "stack.h"
```


<a name="wiki-pre-processor">
## C pre_processing
A pre processor performs some important functions. Among them are macro substitutions, conditional compilations and inclusion of header files. The pre_processor directives begin with # and syntax of these lines are independent of the rest of the code. They can appear anywhere and have an effect that last until the end of the compilation unit. Here are some examples of pre_processor directives.

```c
#include <stdlib.h>    <--- includes the standard library functions
#include "mylib.h"     <--- a header file of a library you have developed

#define max(x,y) ((x)>(y)?(x):(y))   <-- defines a function macro

#ifndef STACK_H       <--- avoids multiple inclusion of code
#define STACK_H
  ....
#endif
```

<a name="wiki-separate-compilation">
## header files and separate compilation
Unlike in C0, your C code can be separated into two units. A C header file (.h) may contain variables,  function prototypes and other identifiers. For example, stack.h file may define the interface to our stack library. Our stack.h header file may look like,

```c
#ifndef STACK_H
#define STACK_H
stack stack_new(int n);
void stack_push(stack s, elem x);
elem stack_pop(stack s);
bool stack_empty(stack s);
bool stack_full(stack s);
#endif
```

We only define function prototypes and leave the implementation details to the file stack.c. One advantage of having a header file is that, you can provide a client the header file so code can be compiled without having the actual library code in stack.c available. For example, a function can include

```c
#include "stack.h"
void foo(){
   //uses functions in stack.h
}
```
So foo can be separately compiled without having access to stack.c or main.c as follows.
```c
gcc -Wall -Wextra -std=c99 -pedantic -Werror -c foo.c 
```
This generates the file foo.o and when foo is all debugged, we can combine the stack library (compiled into its object code file stack.o) with the main program to create the executable a.out as follows.
```c
gcc -Wall -Wextra -std=c99 -pedantic -Werror -c stack.o foo.o main.c 
```

<a name="wiki-standard-io">
## Standard IO
In C0, the conio library contained functions for performing basic console input and output. First we will show how to do the same in C. lets consider all the print functions we used in C0. Here are the C0 functions used to write to standard output (stdout)

```c
void print(string s); /* print s to standard output */  <--- in C0
void println(string s); /* print s with trailing newline */
void printint(int i); /* print i to standard output */
void printbool(bool b); /* print b to standard output */
void printchar(char c); /* print c to standard output */
```

All of the above functions are now replaced by printf function given by the following prototype.
```c
int printf (const char* format, ... );
```

Where the format is a string(char*) and three dots(...) indicates variable number of arguments. For example, a signed integer x can be printed in C0 and C as follows.

```c
printint(x);     <--- in C0

printf("%d",x);  <--- in C
```
In the latter, x is printed as a signed decimal integer format %d. There are many other ways printf can be used as shown below.

```c
printf("%d\n",x);  <--- print x and then a newline
printf("%s", s);   <--- print s as a string
printf("%c", 65);  <--- print ASCII 65 as character A
printf("%u", x);   <--- print x as an unsigned integer
printf("%x", 65);  <--- print 65 in hexadecimal
printf("%s + %d", "me", 65);  <--- prints the string "me + 65"
```
Reading from standard input (stdin)
C provides the function scanf for reading from standard input. The scanf function prototype is given as
```c
int scanf (const char* format, ... );
```
Here is an example of reading a signed integer in C
```c
int x;
scanf("%d",&x);
```
Note that the second argument in scanf is the address of x. Since static memory for x is already assigned by the previous statement this works.
**Caution:**Forgetting to write & in scanf will cause to program to display undefined behavior.
 
Here is another example of reading into a string.
 
```c
string s = readline(); <--- reads a string in C0

scanf("%s",s);         <--- reads into C string s (char*)
```
**Caution:** Unlike in C0, we need to have memory pre-allocated for reading into s. If no memory or insufficient memory is allocated for s, the program can have undefined behavior. These statements in C also can cause "buffer overflow" a serious vulnerability exploited by hackers. We provide more about input/output in the section on [File I/O](#wiki-file-io). 
