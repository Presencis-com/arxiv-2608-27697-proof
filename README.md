# Proof of arXiv:2608.27697 Conjecture 12: Infinitely many sporadic integers with no triangular-number D(n) pair

A complete, self-contained Lean 4 proof of Conjecture 12 from Bagchi and Zhou-Zheng (arXiv:2608.27697), establishing that infinitely many integers n not congruent to 2 or 5 modulo 9 admit no Diophantine pair of positive triangular numbers with T_a * T_b + n = s^2. Using Fermat descent on odd divisors of x^2 - 2, the proof shows that every odd divisor of T_a or T_b for n = 2 * 7^(6t+2) (which satisfies n ≡ 8 mod 9) is ±1 modulo 8, forcing both triangular numbers to be 0 or 1 modulo 4 and contradicting the square equation modulo 4.

## Verification Details

- **Main declaration:** `Arxiv260827697.infinite_sporadic_no_triangular_pair`
- **Challenge module:** `ChallengeArxiv260827697.lean`
- **Solution module:** `SolutionArxiv260827697.lean` (implementation in `PresencisProofs/Arxiv260827697.lean`)
- **Comparator config:** `comparator.json`
- **Lean / Mathlib toolchain:** `leanprover/lean4:v4.36.0` / Mathlib `v4.36.0`
- **Axioms:** `propext`, `Classical.choice`, `Quot.sound` only (`0` `sorry`, `0` `native_decide`)
- **License:** Apache-2.0 — Scott Brown (Presencis Ltd)

## Building Locally

```bash
lake exe cache get
lake build
```
