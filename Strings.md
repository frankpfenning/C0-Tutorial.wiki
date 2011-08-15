Strings, used for input and output, are sequences of [[characters]].  To mention strings in program they must be enclosed in double quotes, such as <code>"Hello World!\n"</code>.  `\n` is a newline character, written as a so-called [escape sequence](characters#wiki-escape-sequences).  There is an empty string, written as `""` which consists of 0 characters.

In C0, strings are *immutable*, which means we cannot modify a string once it has been constructed.  There are a few special cases: a string may not contain the `NUL` character `\0`, and a double quote character must be preceded by a backslash <code>\</code> so it is not mistaken for the end-of-string.  This in turn mean that a backslash itself must be preceded by a backslash, so it is not mistaken for the first character of an escape sequence.

To illustrate, we start coin with the `conio` and `string` libraries by invoking it with two `-l` specifications.  `conio` provides the `print` function which takes a string as an argument.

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

<a name="conio-library">
## Conio Library
</a>

The `conio` library is included in C0 source files with `#use <conio>` at the top, or with `-l conio` when invoking *coin*.  It provides the following functions related to strings.
<table>
<tr><td><code>void print(string s);</code></td><td>print s to standard output (console)</td></tr>
<tr><td><code>void println(string s);</code></td><td>print s to standard output followed by a newline</td></tr>
<tr><td><code>string readline();</code></td><td>read a line from standard input (console) and return it <emph>without</emph> the trailing newline character</td></tr>
</table>

<a name="string-library">
## String Library
</a>

The `string` library has a few simple primitives for manipulating strings.  In addition, it provides a general and efficient way to convert between character arrays and strings.  Here are some of the salient functions; you should consult the library specification for more.

```c
int string_length(string s);  /* number of characters in s */
string string_join(string a, string b);  /* concatenate a and b */
string string_sub(string a, int start, int end)  /* substring a[start..end) */
  //@requires 0 <= start && start <= end && end <= string_length(a);
  ;

/* lexicographic comparison; less than (-1), equal (0), greater than (1) */
int string_compare(string a, string b)
  //@ensures -1 <= \result && \result <= 1;
  ;

string string_fromint(int i);
string string_frombool(bool b);
string string_fromchar(char c)
  //@requires c != '\0';
  ;
```

Finally, the general conversions between strings and character arrays.  In deference to the C conventions, a character array we would like to treat as a string has to have the `NUL` character (`\0`), which is not included in string itself but is seen to terminate it.  This means that a character array will hold one more character than the string.  This is a common source of errors in C programming, so you have to remind yourself of this.

```c
char[] string_to_chararray(string s)  /* characters of s, adding a trailing '\0' */
  //@ensures \length(\result) == string_length(s) + 1;
  ;

string string_from_chararray(char[] A) /* characters of A up to (but not including) '\0' */
  //@ensures string_length(\result) <= \length(A) - 1;
  ;
```
