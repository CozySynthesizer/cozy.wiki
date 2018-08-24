## Tests

The `tests` folder contains tests written with Python's
[unittest](https://docs.python.org/3/library/unittest.html) library. Run them
with

    $ python3 -m unittest -b tests/*.py

(The `-b` flag "buffers" output so that Python only shows output from failing
tests.)

## Code Organization

The `cozy/codegen` folder implements source code generation for C++ and Java.

---

## Equality in Cozy

There are many different notions of "equality" between values and between expressions in Cozy. Developers need to know the differences.

Most values like ints have only one kind of equality. In Cozy syntax it is written with `==`, and in Python the values are also compared with `==`. However, bags and sets have _two_ kinds of equality: `==` and `===` in Cozy syntax. Double-equals equality means "contain the same elements" while triple-equals ("deep") equality means "all observable properties of these bags are the same". Expressions for `==` are constructed with [`EEq`](https://github.com/CozySynthesizer/cozy/blob/75c5027e66142bfdd934de483932bc567df64760/cozy/syntax.py#L233) while expressions for `===` are constructed with [`EDeepEq`](https://github.com/CozySynthesizer/cozy/blob/75c5027e66142bfdd934de483932bc567df64760/cozy/target_syntax.py#L24). (Note that `===` is not part of Cozy's [concrete syntax](User-Manual).) There are operators like `the` whose behavior depends on the order of elements in a bag or set; `the A` and `the B` might give different output even if `A == B`. However they will give the same output if `A === B`. In Python, the `==` operator implements Cozy triple-equals on values, while [`values_equal`](https://github.com/CozySynthesizer/cozy/blob/75c5027e66142bfdd934de483932bc567df64760/cozy/value_types.py#L189) implements Cozy double-equals.

Expressions have three different kinds of equality: [syntactic equality](https://en.wikipedia.org/wiki/Computer_algebra#Equality), [alpha equivalence](https://en.wikipedia.org/wiki/Lambda_calculus#Alpha_equivalence), and semantic equality.

 - syntactic equality means they are the same expression, right down to the names of variables
 - alpha equivalence means they are the same expression, but variables can be renamed if it doesn't affect the meaning of the expression
 - semantic equivalence means the expressions produce the same output on all inputs

e1 | e2 | syntactically equal? | alpha equivalent? | semantically equal?
-|-|-|-|-
`x` | `x` | yes | yes | yes
`argmin {x -> -x} list` | `argmin {y -> -y} list` | no | yes | yes
`argmin {x -> -x} list` | `max list` | no | no | yes
`x` | `y` | no | no | no

In Python, `==` on [`Exp`](https://github.com/CozySynthesizer/cozy/blob/75c5027e66142bfdd934de483932bc567df64760/cozy/syntax.py#L74) objects implements syntactic equality (but ignores type information). [`alpha_equivalent`](https://github.com/CozySynthesizer/cozy/blob/75c5027e66142bfdd934de483932bc567df64760/cozy/syntax_tools.py#L1226) tests for alpha equivalence (but also ignores type information). [`valid`](https://github.com/CozySynthesizer/cozy/blob/75c5027e66142bfdd934de483932bc567df64760/cozy/solver.py#L1270) can be used as a partial decision procedure for semantic equality (the task is undecidable, unfortunately). Usually this is written `valid(EDeepEq(e1, e2))`. For non-collection types, `valid(EEq(e1, e2))` accomplishes the same thing.
