There are two ways to run C0 programs.  We can use the [coin](#wiki-coin) *interactive interpreter*, which evaluates expressions or executes statements after a program has been loaded, and [cc0](#wiki-cc0), a *compiler* which produces an executable binary.  The two share a lot of infrastructure.

If you are a student at Carnegie Mellon University, you should familiarize yourself with the Andrew environment and refer to the instructions for [running C0 on Andrew](http://www.andrew.cmu.edu/course/15-122/recitations/recitation01.html) on how to set up your environment.

<a name="wiki-coin">
## Coin
</a>

*Coin* is an interactive interpreter which is useful for small explorations and testing.  Once you have set up your environment, you should be able to invoke *coin* from the Unix shell, whose prompt with indicate with `% `.  If you just want to test expressions, you need to give it no arguments, but its utility is limited since you cannot defined any new functions.

```coin
% coin
Coin 0.2.6 "Penny" (r2087, Fri May 27 12:10:21 EDT 2011)
Type `#help' for help or `#quit' to exit.
--> 4 * 13;
52 (int)
--> #quit
Goodbye!
```

Coin's prompt is `-->` to accept a statement, and `...` when it has not yet parsed a complete statement and expects more input.  Coin exploits the fact that an expression, by itself, counts as a statement in C0.  For example:

```coin
--> 4 *
... 23;
92 (int)
--> 
```

More typically, you have written a file or several files with functions you'd like to test.  You should supply the names of these files when you invoke *coin*.  They will be processed in the order they are given, which is important because functions must be declared or defined before they are used.  Here is a simple example of an exponential function which is not a built-in operator in C0.

```c0
/* file exp.c0 */
int exp(int b, int e)
//@requires e >= 0;
{
  if (e == 0)
    return 1;
  else
    return b * exp(b, e-1);
}
```

In order to experiment with this function, we pass the filename to *coin*.

```coin
$ coin exp.c0
Coin 0.2.6 "Penny" (r2087, Fri May 27 12:10:21 EDT 2011)
Type `#help' for help or `#quit' to exit.
--> exp(-2,3);
-8 (int)
--> 
```

We can see a list of all function with the `#functions` *coin* directive, and `#help` to see a list of all directives.

```coin
--> #functions
int exp(int b, int e);
--> #help
Coin - the C0 interpreter.

Being in the Coin interpreter is like being inside of a C0 function. You can
declare and assign to variables (for instance, by typing `int x = 5;' and
then `x++;' or `x /= 2;') and you can see the value of variables and
expressions (for instance, by typing `true || false;').

Remember: every statement or expression must end with a semicolon `;'.

The following special "pragmas" allow you to pass commands to Coin.
  #functions       - List all available functions
  #help            - Display this message
  #locals          - Display the contents of all declared local variables
  #structs         - List the fields of all available structs
  #quit            - Exit the interpreter
  #reload          - Reload libraries and files; clear local variables

--> 
```

Generally, it is best to run coin with the `-d` flag which checks adherence to all [[contracts]] while running your programs.  We strongly recommend this as the default, since it helps you test your programs and find bugs early.  For example, the exponential function does not work correctly when the exponent is negative because the result may not be an integer.  In the code we accounted for this with the contract `//@requires e >= 0;'.

```c0
/* file exp.c0 */
int exp(int b, int e)
//@requires e >= 0;
{
  if (e == 0)
    return 1;
  else
    return b * exp(b, e-1);
}
```

When you invoke *coin* (or the [*cc0*](#wiki0-cc0) compiler), providing the `-d` flag will ensure that whenever the `exp` function is called, it is checked that the argument e is indeed greater or equal to 0.  Otherwise, an error message is issued.

```coin
% coin -d exp.c0
Coin 0.2.6 "Penny" (r2087, Fri May 27 12:10:21 EDT 2011)
Type `#help' for help or `#quit' to exit.
--> exp(2,-3);
exp.c0:2.4-2.19: @requires annotation failed

Last position: exp.c0:1-7.26
               exp from <stdio>:1.1-1.9
--> 
```

If you forgot the `-d` flag, contracts are **not** checked and spurious computation may result.  In this example, we can see that a negative exponent will lead to a succession of calls to `exp` with larger and larger negative numbers, in effect never terminating.  This masks the fact that the error is in the call, and not in the program.

```
$ coin exp.c0
Coin 0.2.6 "Penny" (r2087, Fri May 27 12:10:21 EDT 2011)
Type `#help' for help or `#quit' to exit.
--> exp(2,-3);
^C
KeyboardInterrupt
Last position: exp.c0:7.12-7.26
               exp from exp.c0:7.16-7.26
                  (and 456972 similar)
               exp from <stdio>:1.1-1.9
--> 
```

Here we typed `control-c` on the keyboard in order to interrupt the execution.  We see that we have made 456972 recursive called to `exp` when execution was stopped.