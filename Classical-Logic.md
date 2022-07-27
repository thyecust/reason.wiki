## Deduction

[SEP]

without quantifiers

```math
(As)  If ϕ is a member of Γ, then Γ ⊢ ϕ.
(&I)  If Γ1 ⊢ θ and Γ2 ⊢ ψ, then Γ1,Γ2 ⊢ (θ & ψ). 
(&E)  If Γ ⊢ (θ & ψ) then Γ ⊢ θ; and if Γ ⊢ (θ & ψ) then Γ ⊢ ψ.
(∨I)  If Γ ⊢ θ then Γ ⊢ (θ ∨ ψ); if Γ ⊢ ψ then Γ ⊢ (θ ∨ ψ).
(∨E)  If Γ1 ⊢ (θ ∨ ψ), Γ2,θ ⊢ ϕ and Γ3,ψ ⊢ ϕ, then Γ1,Γ2,Γ3 ⊢ ϕ. 
(→I)  If Γ,θ ⊢ ψ, then Γ ⊢ (θ→ψ). 
(→E)  If Γ1 ⊢ (θ → ψ) and Γ2 ⊢ θ, then Γ1,Γ2 ⊢ ψ.
(¬I)  If Γ1,θ ⊢ ψ and Γ2,θ ⊢ ¬ψ, then Γ1,Γ2 ⊢ ¬θ
(DNE) If Γ ⊢ ¬¬θ, then Γ ⊢ θ.
```

with quantifiers

```math
(∀E)  If Γ ⊢ ∀vθ, then Γ ⊢ θ(v|t), for any closed term t.
(∀I)  For any closed term t, if Γ ⊢ θ(v|t) then Γ ⊢ ∀vθ provided that t is not in Γ or θ. 
(∃I)  For any closed term t, if Γ ⊢ θ(v|t) then Γ ⊢ ∃vθ. 
(∃E)  For any closed term t, if Γ1 ⊢ ∃vθ and Γ2,θ(v|t) ⊢ ϕ, then Γ1,Γ2 ⊢ ϕ, provided that t does not occur in ϕ, Γ2 or θ.
```

with identity

```math
(=I)  Γ ⊢ t=t, where t is any closed term.
(=E)  For any closed terms t1 and t2, if Γ1 ⊢ t1=t2 and Γ2 ⊢ θ, then Γ1,Γ2 ⊢ θ′, where θ′ is obtained from θ by replacing one or more occurances of t1 with t2. 
```

## Natural Deduction

[G35]

without quantifiers

```math
(&I)  A     B
      -------
       A & B

(&E)  A & B       A & B
      -----      ------
        A           B

(∨I)     A          B
      -------    -------
       A ∨ B       A ∨ B

(∨E)           A     B                
              ----  ----
              ...    ...
              ----  ----
       A ∨ B   C     C
       ------------------
             C

(→I)    A
       ---
       ...
       ---
        B
     -------
      A → B

(→E)  A   A → B
     -----------
          B

(⊥E)      ⊥
         ----
          A

(¬I)      A
         ---
         ...
         ---
          ⊥
       -------
         ¬A

(¬E)   A    ¬A
      ---------
          ⊥
```

with quantifiers

```math
(∀I)    A(y)
    -----------
      ∀y.A(y)

(∀E)  ∀y.A(y)
      -------
        A(t)

(∃I)    A(t)
      --------
       ∃t.A(t)

(∃E)                 A(y)
                     ----
                     ...
                     ----
        ∃x.A(x)       B
       -------------------
                B
```

Question: what about DNE? In [G35], above rules are called NJ, an intuitionistic logic. See [G35] 5.3 "The 'law of the excluded middle' and the calculus NK".

> From the calculus NJ we obtain a complete classical calculus NK by 
including the ‘law of the excluded middle’ (_tertium non datur_), i.e.: In addition to the assumption formulae we now also allow ‘basic formulae’ of the form A ∨ ¬A, where A stands for any arbitrary formula.

> We have thus granted to the law of the excluded middle, in a purely 
external way, a special position, and we have done this because we considered that formulation the ‘most natural’. It would be perfectly feasible to  introduce a new inference figure schema, say (DNE) (a schema analogous to the one formed by Hilbert and Heyting), in place of the basic formula schema A ∨ ¬A. However, such a schema still falls outside the framework of the NJ-inference figures, because it represents a new elimination of the negation whose admissibility does not follow at all from our method of introducing the ¬-symbol by the (¬I). 


## Reference

* [SEP] https://plato.stanford.edu/entries/logic-classical/
* [G35] Gerhard Gentzen. Investigations into Logical Deduction. 1935


## See Also

- [Intuitionistic Logic](https://github.com/thyecust/reason/wiki/Intuitionistic-Logic)