A *struct* aggregates data of different type.  Structs must be declared so that the compiler can check that its components are used at the correct types.  For example,

```c
struct person {
  int id;
  string name;
  int age;
};
```

declares `struct person` to a type whose values are tuples consisting of an `id` (of type `int`), a `name` (represented as a string), and an `age` (again, an `int`).  `id`, `name`, and `age` are called the *fields* of the struct.

The C0 programming language does not provide any explicit notation for values of type `struct s`.  Such values are *large* and cannot be held directly in a variable.  Instead, they must be in allocated memory.  For example, trying to declare a variable of struct type will fail:

```
% coin struct.c0
Coin 0.2.7 "Penny" (r2209M, Thu Aug 18 14:07:47 EDT 2011)
Type `#help' for help or `#quit' to exit.
--> struct person p;
<stdio>:1.1-1.16:error:type struct person not small
cannot pass or store structs in variables directly
use struct person*
--> 
```

Instead, the variable must be a *pointer to* a struct, which at some point should be allocated in memory before we access it.

```
--> struct person* p;
--> p = alloc(struct person);
p is 0xFFAFFF80 (struct person*)
--> 
```

Note that `struct person*` should be read as `(struct person)*`, although the latter is not legal syntax.  Once we have a pointer to a struct, we can read its component values value using the `p -> f` notation, where p is a pointer to a struct s and f is a valid field for a struct s.

```
--> p->id;
0 (int)
--> p->name;
"" (string)
--> p->age;
0 (int)
-->
```

We see that each field has been initialized to the default value of the given type.  We can explicitly write the fields of a struct by using this notation on the left-hand side of an assignment.

```
--> p->id = 15122;
p->id is 15122 (int)
--> p->name = "Cap'n Crunch";
p->name is "Cap\'n Crunch" (string)
--> p->age = 48;
p->age is 48 (int)
--> 
```

<a name="type-definitions">
## Type Definitions
</a>

Because structs cannot be held directly in variables (must be in memory), they occur only at memory addresses of array elements, pointers, or possibly as parts of other structs.  By far the most common case is the use of pointers to structs, like `struct person *` in the example above.  Because this is an awkward phrase, it is common to define a new type which is a synonym for a pointer to a struct.  We do this with a `typedef t a;` definition, where t is an arbitrary type, and a is its new name.  Rephrasing the example above:

```
/* file struct.c0 */
struct person {
  int id;
  string name;
  int age;
};
typedef struct person* person;
```

Now we can use `person` as a shorthand for `struct person*`.

```
% coin struct.c0 
Coin 0.2.7 "Penny" (r2209M, Thu Aug 18 14:07:47 EDT 2011)
Type `#help' for help or `#quit' to exit.
--> person p;
--> p = alloc(struct person);
p is 0xFFAFFF80 (struct person*)
--> p->id = 15122;
p->id is 15122 (int)
--> 
```

C0 does not get confused, because a *type name* `person` is distinct from a *struct name* `person`.  A struct name can only appear right after `struct` and forms a type, while a type name by itself stands for a type.

<a name="recursive-structs">
## Recursive Structs
</a>

A very common case in the implementation of data structures are *recursive structs*, which are a particular form of *recursive types* in programming languages in general.  The following states that a list has a `data` and a `next` field, where the `next` field points to another list.

```c
struct list {
  int data;
  struct list* next;
};
```

This is a description of the structure of a data structure, it is not code that actually runs.  But the question arises is how we can ever "get of the ground" to start a list.  Here is where the default element of type `t*`, the `NULL` pointer comes in.  We exploit this to indicate the end of the list (or, if you well, an empty list).
