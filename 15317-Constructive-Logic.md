[Under construction]

## Intro

http://www.cs.cmu.edu/~crary/317-f21/schedule.html

## Natural Deduction

## Local Completeness & Local Soundness

Local soundness: elimination rules are not too strong. Or we don't get new information.

```
D     E
A     B
------- &I
  A&B         ==>R   D
 ----   &E           A
   A
```

Local completeness: elimination rules are not too weak. Or we don't lose information.

```
   D            D        D
  A&B   ==>E   A&B      A&B
              ----&E   ----&E
                A        B
                ---------- &I
                    A&B
```

Eliminations applied to the result of introductions give rise to computation in the form of a reduction.

## Curry-Howard Isomorphism

* [How80] W. A. Howard. The formulae-as-types notion of construction. In J. P. Seldin and J. R. Hindley, editors, To H. B. Curry: Essays on Combinatory Logic, Lambda Calculus and Formalism, pages 479–490. Academic Press, 1980. Hitherto unpublished note of 1969, rearranged, corrected, and annotated by Howard.
* [ML80] Per Martin-Lof. Constructive mathematics and computer programming. In Logic, Methodology and Philosophy of Science VI, pages 153–175. North-Holland, 1980.
