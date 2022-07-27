## Deduction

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

## Reference

* [SEP] https://plato.stanford.edu/entries/logic-classical/