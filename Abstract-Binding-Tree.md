## Intro

Abstract bing tree (ABT) enriches AST with "the means to introduce new variables and symbols", called _binding_, with "a specified range of significance", called its _scope_.

ABT allows an operator to bind any finite number of variables in each argument. An argument to an operator is called an _abstractor_, and has the form `x1,...,xk.a`. The sequence of variables `x1,...,xk` are bound with the ABT `a`.

For example, `let x be a1 in a2` has the form `let(a1;x.a2)`.

## Generalized Arity

An operator of sort `s` with n arguments of _valence_ `v1,...,vn` has generalized arity `(v1,...,vn)s`. A valence `v` has the form `s1,...,sk.s`, which specifies the sort of an argument, and the number and sorts of the variables bound within it.

To give a well-formed definition of ABT, we need _fresh renaming_. Fresh renamings are bijections between sequences of variables. We write `ρ^(a)` (rho hat of a) for the result of replacing each occurence of `xi` in `a` by `ρ(xi)`, its fresh counterpart.

x&#x036F;

a⃗

<p>a&#x20d0;</p>

<span style="font-family: 'Lucida Console';">foo</span>