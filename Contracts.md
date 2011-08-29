One of the novel aspects of C0 is the use of *contracts*.  We use this term to refer to annotations we make in the program to express *what* a program or part of a program is supposed to accomplish, as opposed to *how* it should compute.  In various places in this tutorial we have already used contracts when introducing individual constructs.  Here we summarize some general properties and advice.

Contracts have one of the two general forms

```c0
//@anno

/*@anno1
  @anno2
  ...
  @*/
```

where the first one extends through the remainder of the line after `//@`, while the latter potentially extends over multiple lines in between `/*@` and @*/`.  The are modeled after C and C++ or Java-style [[Comments]], emphasizing that they are executed only when *coin* or cc0 are invoked with the `-d` flag.

There are four different kinds of annotations, `@requires`, `@ensures`, `@loop_invariant`, and `@assert`.