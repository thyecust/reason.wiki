## Intro

Abstract bing tree (ABT) enriches AST with "the means to introduce new variables and symbols", called _binding_, with "a specified range of significance", called its _scope_.

ABT allows an operator to bind any finite number of variables in each argument. An argument to an operator is called an _abstractor_, and has the form `x1,...,xk.a`. The sequence of variables `x1,...,xk` are bound with the ABT `a`.

For example, `let x be a1 in a2` has the form `let(a1;x.a2)`.