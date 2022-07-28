## Intro

_Abstract Syntax Tree_ (AST) is an ordered tree (the children of every node are ordered).

Leaves of AST are _variables_, interior nodes of AST are _operators_.

A variable is an unknown, or a place-holder, whose meaning is given by [_substitution_](#substitution).

The tree structure provides a principle of reasoning called _structural induction_.

## Sorts & Arity

ASTs are classified by _sorts_.

An _arity_ specifies the sort of an operator, and the number and sorts of its arguments. If an operator of sort `s` and arity `s1, s2, ..., sn`, we also write the sort of the operator as `(s1, s2, ..., sn)s`.  

Fix a set `S` of sorts. Fix an arity-indexed family `O` of sets of operators of each arity. Let `X = {X_s}, s ∈ S` be a sort-indexed family of disjoint finite sets `X_s` of variables of sort `s`.

The family `A[X] = {A[X]_s}, s ∈ S` of ASTs of sort `s` is the smallest family satisfying

1. A variable of sort `s` is an AST of sort `s`. In other words, if `x ∈ X_s` then `x ∈ A[X]_s`.
2. If `o` is an operator of arity `(s1, s2, ..., sn)s` and if `a1 ∈ A[X]_s1, a2 ∈ A[X]_s2, ..., an ∈ A[X]_sn` then `o(a1;a2;...;an) ∈ A[X]_s`.

Structural induction: to show `P(a)` holds for every `a ∈ A[X]`, it is enough to show

1. If `x ∈ X_s` then `P_s(x)`.
2. If `o` is an operator of arity `(s1, s2, ..., sn)s` and if `a1 ∈ A[X]_s1, a2 ∈ A[X]_s2, ..., an ∈ A[X]_sn` and if `P_s1(a1), P_s2(a2), ..., P_sn(an)` then `P_s(o(a1;a2;...;an))`.

## Substitution

Substitution gives meaning of variables.

If `a ∈ A[X,x]_s'` and `b ∈ A[X]_s` then `[b/x]a ∈ A[X]_s'` is the result of substituting `b` for every occurence of `x` in `a`. And

* `a` is called _target_ of the substitution,
* `x` is called _subject_ of the substitution.

Substitution is defined by

1. `[b/x]x = b`.
2. If `x ≠ y` then `[b/x]y = y`.
3. `[b/x]o(a1;...;an) = o([b/x]a1;...;[b/x]an)`.

Substitution is well-defined. In other words, if `a ∈ A[X,x]` then for every `b ∈ A[X]` there exists a unique `c ∈ A[X]` such that `[b/x]a = c`. You can prove it by structural induction.
