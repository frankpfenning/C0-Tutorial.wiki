Let's work through the process of reasoning about the loop invariant of an exponentiation (or power) function.

## Specification

Exponentiation for nonnegative exponents is naturally defined as repeated multiplication: <tt>b<sup>0</sup> = 1</tt>, and <tt>b<sup>e+1</sup> = b * b<sup>e</sup></tt>. We can write this definition directly as a recursive function `POW(b,e)` that computes <tt>b<sup>e</tt>.

```c0
/* pow1.c0 */

int POW(int b, int e) 
//@requires e >= 0;
{
  if (e == 0) { return 1; } 
  else { return b * POW(b, e); }
}
```

This will be our specification function. The important lemmas about this function are that if `e == 0` implies that `POW(b,e) == 1` and that `e > 0` implies that `POW(b,e) == b * POW(b,e-1)`. 

## Implementation

Our objective is to use this specification function to establish the correctness of a function `pow` that performs exponentiation using a `while` loop.

```c0
/* pow2.c0 */

/* 1  */ int pow(int x, int y) 
/* 2  */ //@requires y >= 0;
/* 3  */ //@ensures \result == POW(x,y);
/* 4  */ {
/* 5  */   int accum = 1;
/* 6  */   int b = x;    
/* 7  */   int e = y;    
/* 8  */   while (e > 0)                 
/* 9  */     //@loop_invariant e >= 0;
/* 10 */     //@loop_invariant r * POW(b,e) == POW(x,y);
/* 11 */     {
/* 12 */       accum = accum * b;
/* 13 */       e = e - 1;
/* 14 */     }
/* 15 */   //@assert e == 0;
/* 16 */   return accum;
/* 17 */ }
```

Recall that a loop invariant is a condition that is true immediately before a loop condition is tested, both before you enter the loop and at the end of each iteration (if the loop runs).

Let's show that this function does return the correct result given its precondition (requires) and its loop invariants. For a function with one loop, this is a four part process. The first three parts establish <i>partial correctness</i>; the fourth part establishes <i>termination</i>.

### Part 1: Show that the loop invariants hold before the loop condition is tested for the first time.

Just before the loop condition is tested for the first time, we know that `r == 1`, `b == x`, `e == y`, and `y >= 0`. 

Looking at the first invariant, we need to show `r * pow(b,e) == pow(x,y)`. We prove this by transforming the left side into the right side using what we know to be true about the values of variables and mathematical identities.

```text
r * pow(b,e) == 1 * pow(x,y)    (by substitution)	
1 * pow(x,y) == pow(x,y)        (1 * x = x (multiplicative identity))
```

The second invariant we need to show is `e >= 0`. For this proof we use the information we know about `y` from the precondition.

```text
y >= 0  (line 2)
e >= 0  (line 7)
```

### Part 2: If the loop invariants hold at the start of an iteration, show that they hold at the end of that iteration. 

For this `preservation` property, we consider only one iteration or pass through the loop, not the entire execution of the loop.



