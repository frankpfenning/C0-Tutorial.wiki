Statements (sometimes called *commands*) are executed for their effect.  Such effects can be on the values of variables, on the contents of the store, or externally visible effects such as input or output.  Statements form the body of functions, but they cannot be directly embedded into expressions.  However, we can cause a statement to be executed inside an expression by calling a function whose body (by definition) is again a statement.

We broadly distinguish six classes of statements: [variable declarations](#wiki-variable-declarations), [assignments](#wiki-assignments), [conditionals](#wiki-conditionals), [loops](#wiki-loops), [blocks](#wiki-blocks), and [returns](#wiki-returns).

<a name="variable-declarations">
## Variable Declarations
</a>

Variables in C0 must be declared with their type.  This serves as unambiguous documentation as to the values the variable may hold and enables the compiler to issue an error message should a variable be used incorrectly.  There are two forms of variable declarations

```c
t x;      /* uninitialized variable */
t x = e;  /* initialized variable */
```

where `t` is a type, `x` is a variable, and `e` is an expression.  Variables also have a definitive scope, and they can only be used within that scope.  The scope extends from the statement immediately following the declaration until the end of the current [block](#wiki-blocks) of statements.  Here is a simple example, computing the factorial function.

```c
/* file fact.c0 */
int factorial(int n)
//@requires n >= 0;
{
  int result = 1;      /* line 1 */
  int i = 1;           /* line 2 */
  while (i <= n) {     /* line 3 */
    result = result*i; /* line 4 */
    i = i+1;           /* line 5 */
  }
  return result;       /* line 6 */
}
```

The body of the function is a block of four statements: two declarations (`result`, `i`), a while-loop, and a return statement.  The scope of variable `result` is lines 2-6; the scope if `i` is lines 3-6.  The following function would be an error:


```c
/* file fact-e1.c0 */
int factorial(int n)
//@requires n >= 0;
{
  int result = 1;      /* line 1 */
  while (i <= n) {     /* line 2; reference to undeclared variable */
    int i = 1;         /* line 3 */
    result = result*i; /* line 4 */
    i = i+1;           /* line 5 */
  }
  return result;       /* line 6 */
}
```

This is because the reference to `i` in line 2 is *out of scope* since it comes before the declaration of `i`.  The error message just notes an undeclared variable:

```
% coin fact-e1.c0
fact-e1.c0:5.10-5.11:error:undeclared variable `i'
Unable to load files, exiting...
```

Because it is a frequent source of error in an imperative language, we disallow that a variable is redeclared in its scope, even it would be with the same type as before.  For example:

```
/* file fact-e2.c0 */

int factorial(int n)
//@requires n >= 0;
{
  int result = 1;
  int i = 1;
  while (i <= n) {
    int i = 1;
    result = result*i;
    i = i+1;
  }
  return result;
}
```

The error message indicates that the variable cannot be "doubly declared":

```
% coin fact-e2.c0
fact-e2.c0:7.5-7.14:error:variable `i' doubly declared
Unable to load files, exiting...
```

This is allowed, however, as long as the scopes of the two variables do not overlap.  For the following example, we clarify that in a for-loop (see [loop](#wiki-loops)), the scope of the variable declared in the initializer extends through the body of the loop.

