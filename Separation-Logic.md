
## Semantics of Assertions

```
Store : Variable → Int
Heap : Nat → Int 
```

We use `h#h'` for `dom(h) ∩ dom(h') = ∅`.

We use `h•h'` for union with disjoint domains.

We use `(f|i↦j)` for function like `f` except `i↦j`.

We have integer expressions E and boolean expressions B, heap-independent.

```
[E]s ∈ Int
[B]s ∈ {true, false}
```

Assertions

```
s, h ⊢ false  never
s, h ⊢ emp    iff h=[]
s, h ⊢ B      iff [B]s = true
s, h ⊢ E ↦ F  iff {[E]s} = dom(h) and h([E]s)=[F]s
s, h ⊢ P → Q  iff if s, h ⊢ P then s, h ⊢ Q
s, h ⊢ ∀x.P   iff ∀v∈Int. [s|x↦v], h ⊢ P
s, h ⊢ P ∗ Q  iff ∃h0, h1. h0#h1, h0•h1 = h, s, h0 ⊢ P and s, h1 ⊢ Q
s, h ⊢ P −∗ Q iff ∀h'. if h'#h and s,h' ⊢ P then s, h•h' ⊢ Q
```

## Proof Rules

The proof rules for procedure calls, sequencing, conditionals and loops are the same as in standard Hoare logic.

We use abbreviations

```
E ↦ F0, F1, ..., Fn = E ↦ F0, E+1 ↦ F1, ..., E+n ↦ Fn
E ≐ F               = (E = F) ∧ emp
E ↦ -               = ∃y. E ↦ y
```

Small Axioms

```
{E ↦ -}         [E] := F               {E ↦ F}
{E ↦ -}         free(E)                {emp}
{x ≐ m}         x := cons(E1, ..., Ek) {x ↦ E1[m/x], ..., Ek[m/x] }
{x ≐ n}         x := E                 {x ≐ (E[n/x])}
{E ↦ n ∧ x = m} x := [E]               {x = n ∧ E[m/x] ↦ n}
```

Structural Rules

```
Frame Rule      {P}C{Q}
            ---------------   Modifies(C) ∩ Free(R) = ∅
            {P ∗ R}C{Q ∗ R}

Auxiliary Variable Elimination     {P} C {Q}
                               ----------------   x ∉ Free(C)
                               {∃x.P } C {∃x.Q}

Variable Substitution              {P} C {Q}                       {x1, ..., xk} ⊇ Free(P, C, Q), and
                                 -------------------------------   xi ∈ Modifies(C) implies Ei is a variable not free in any other Ej
                                 ({P } C {Q})[E1/x1, ..., Ek/xk]

Rule of Consequence  P'→P {P}C{Q} Q→Q'
                     -----------------
                        {P'} C {Q'}
```

## Papers

- Peter O'Hearn, John Reynolds, Hongseok Yang. [Local Reasoning about Programs that Alter Data Structures](http://www0.cs.ucl.ac.uk/staff/p.ohearn/papers/localreasoning.pdf). CSL01
- John Reynolds. [Separation Logic: A Logic for Shared Mutable Data Structures](https://www.cs.cmu.edu/~jcr/seplogic.pdf). LICS02
- Peter W. O'Hearn, Hongseok Yang, and John C. Reynolds. Separation and information hiding. POPL04
- Peter O'Hearn. [A Primer on Separation Logic](http://www0.cs.ucl.ac.uk/staff/p.ohearn/papers/Marktoberdorf11LectureNotes.pdf). Software Safety and Security; Tools for Analysis and Verification. NATO Science for
Peace and Security Series, vol 33, pp286-318, 2012

