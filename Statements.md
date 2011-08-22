Statements (sometimes called *commands*) are executed for their effect.  Such effects can be on the values of variables, on the contents of the store, or externally visible effects such as input or output.  Statements form the body of functions, but they cannot be directly embedded into expressions.  However, we can cause a statement to be executed inside an expression by calling a function whose body (by definition) is again a statement.

We broadly distinguish six classes of statements: [variable declarations](#wiki-variable-declarations), [assignments](#wiki-assignments), [blocks](#wiki-blocks), [conditionals](#wiki-conditionals), [loops](#wiki-loops), and [returns](#wiki-returns).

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

<a name="assignments">
## Assignments
</a>

The effect of an assignment is to change the value of a variable, or the state of memory.  The simplest form of assignment, already liberally used in examples, is

```c
x = e;
```

where x is a variable and e is an expression.  The effect is to evaluate e to a value v and then assign v to x.  For an assignment to be correct, the variable x and the right-hand side e must have the same type.  This guarantees that the value of a variable always of the correct type, which is crucial when reasoning about the program.

A variable declaration with an initializer e

```c
t x = e;
```

can be decomposed into a simple declaration and an assignment:

```c
t x;
x = e;
```

Note that the expression e cannot itself mention x, because when e is evaluated x would not yet have a value.  A corresponding error message will be issued before the program is executed.

```
--> int x;
--> x = x+1;
Error: uninitialized value used
Last position: <stdio>:1.1-1.8
```

More generally, the left-hand side of an assignment can denote a *memory location*, in which case the effect of the assignment is to write a value to that location.  We call the kind of expression that denotes a location a *l-value*
(writing *lv* for short).  We enumerate by type:

<table>
<tr><th>type of <code>lv</code></th><th>l-value</th><th>assignment</th><th>effect</th></tr>
<tr><td></td><td><code>x</code></td><td><code>x = e</code></td><td>assign x the value of e</td></tr>
<tr><td><code>t[]</code></td><td><code>lv[e1]</code></td><td><code>lv[e1] = e2</code></td><td>evaluate e1 to i and set lv[i] to value of e2</td></tr>
<tr><td><code>t*</code></td><td><code>*lv</code></td><td><code>*lv = e</code></td><td>write value of e to location denoted by lv</td></tr>
<tr><td><code>struct s*</code></td><td><code>lv->f</code></td><td><code>lv->f = e</code></td><td>write value of e to field f of struct at location denoted by lv</td></tr>
<tr><td><code>struct s</code></td><td><code>lv.f</code></td><td><code>lv.f = e</code></td><td>write value of e to field f of struct lv</td></tr>
</table>

<a name="blocks">
## Blocks
</a>

A *block* is just a sequence of statements.  Because statements are part of other statements like [conditionals](#wiki-conditionals) or [loops](#wiki-loops), the sequence of statements must be surrounded by curly braces `{ ... }`.  So a block has the form `{ s1 s2 ... sn }` where s1, s2, ..., sn are statements.  As a special case, the empty block (which contains no statements and therefore has no effect) is written as `{ }`.  The body of a function definition is *always* a block of statements; defining a function g has the form:

```c
t g (t1 x1, ..., tn xn) {
 s1
 ...
 sk
}
```

where `{ s1 ... sk }` is a block.

Blocks also limit the scope of [variable declarations](#wiki-variable-declarations): is s<sub>i</sub> is a declaration, its scope is s<sub>i+1</sub> ... s<sub>k</sub>.

<a name="conditionals">
## Conditionals
</a>

Conditional statements have one of the following two forms:

```c
if (e) s1 else s2
if (e) s1             /* same as if (e) s1 else { } */
```

The second form is equivalent to the second with an empty else clause.  The condition e must be of boolean type (evaluate to either `true` or `false`).  The following illustrates some common forms of conditionals.

<a name="loops">
## Loops
</a>

<a name="returns">
## Returns
</a>

<a name="semicolons">
## Semicolons
</a>

