Characters are a type to represent components of strings.  C0 uses the ancient ASCII encoding of characters, which means there are 128 different character codes (0 through 127).  We can mention characters directly in the program, using the syntax <code>`c`</code>, where `c` is a printable ASCII character or a so-called *escape sequence*.  The usual printable ASCII characters, in the lexicographic order, are

<code>&nbsp;!"#$%&amp;'()*+,-./0123456789:;&lt;=&gt;?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\\]^_`abcdefghijklmnopqrstuvwxyz{|}~</code>

where the first character is a space.  The only escape sequences you will ordinarily use are <code>\n</code> (for newline), <code>\"</code> (to include a doublequote in a string), and perhaps <code>\t</code> for a horizontal tab to align output.  Even though in the program text these look like two characters, they actually just represent a single character internally.  The complete list of [escape sequences](#wiki-escape-sequences) is shown at the end of this page.

The character <code>`\0`</code> (NUL) has a somewhat special status with respect to strings.  It cannot be used inside strings because it is considered and end-of-string character.  This is a C legacy we preserved because it does not affect typical C0 programs.  For further discussion, see [[strings]].

Characters can be compared directly for equality (`==`, `!=`) and inequality (`<`, `<=`, `>=`, `>`), using their lexicographic ordering, which is the same as the numeric ordering using their ASCII code.

<a name="wiki-library-functions">
## Library functions
</a>

We can convert between ASCII codes and integers using the pair of functions

```c0
int char_ord(char c)
  //@ensures 0 <= \result && \result < 128;
  ;
char char_chr(int n)
  //@requires 0 <= n && n < 128;
  ;
```


<a name="wiki-escape-sequences">
## Escape sequences
</a>

<table>
<tr><th>esc seq</th><th>char code</th><th>hex value</th><th>meaning</th></tr>
<tr><td><code>\0</code></td><td>NUL</td><td><code>0x00</code></td><td>end-of-string</td></tr>
<tr><td><code>\a</code></td><td>BEL</td><td><code>0x07</code></td><td>bell (alert)</td></tr>
<tr><td><code>\b</code></td><td>BS</td><td><code>0x08</code></td><td>backspace</td></tr>
<tr><td><code>\t</code></td><td>TAB</td><td><code>0x09</code></td><td>horizontal tab</td></tr>
<tr><td><code>\n</code></td><td>LF</td><td><code>0x0A</code></td><td>line feed (newline)</td></tr>
<tr><td><code>\v</code></td><td>VT</td><td><code>0x0B</code></td><td>vertical tab</td></tr>
<tr><td><code>\f</code></td><td>FF</td><td><code>0x0C</code></td><td>form feed (newpage)</td></tr>
<tr><td><code>\r</code></td><td>CR</td><td><code>0x0D</code></td><td>return</td></tr>
<tr><td><code>\'</code></td><td>'</td><td><code>0x27</code></td><td>single quote</td></tr>
<tr><td><code>\"</code></td><td>"</td><td><code>0x22</code></td><td>double quote</td></tr>
<tr><td><code>\\</code></td><td>\</td><td><code>0x5D</code></td><td>backslash</td></tr>
</table>

