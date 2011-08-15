Strings, used for input and output, are sequences of [[characters]].  To mention strings in program they must be enclosed in double quotes, such as <code>"Hello World!\n"</code>.  `\n` is a newline character, written as a so-called [escape sequence](character#wiki-escape-sequence).

In C0, strings are *immutable*, which means we cannot modify a string once it has been constructed.  There are a few special cases: a string may not contain the `NUL` character `\0`, and a double quote character must be preceded by a backslash <code>\</code> so it is not mistaken for the end-of-string.  This in turn mean that a backslash itself must be preceded by a backslash, so it is not mistaken for the first character of an escape sequence.

To illustrate, we start coin with the `conio` and `string` libraries.  `conio` provides the `print` function which takes a string as an argument.  `\n`

```
% coin -l conio -l string
Coin 0.2.6 "Penny" (r2087, Fri May 27 12:10:21 EDT 2011)
Type `#help' for help or `#quit' to exit.
--> print("You have to escape backslash (\\) and doublequote (\") but not single quote (')\n");
You have to escape backslash (\) and doublequote (") but not single quote (')
--> print("Write \\\\ for \\ and \\\" for \" inside strings\n");
Write \\ for \ and \" for " inside strings
--> 
```

The C0 language does not provide any direct means of manipulating strings, but the `conio` (console input/output) and `string` libraries provides some basic functionality.

<a name="string-library">
## String library