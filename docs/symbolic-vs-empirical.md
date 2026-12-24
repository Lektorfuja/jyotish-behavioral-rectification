# Symbolic vs. Empirical Levels

This project operates on two distinct levels. Mixing them is the main source
of overclaiming.

## Symbolic level

- Statements like "Moon in Ashlesha gives penetrating focus" are **symbolic
  constructs from the Jyotish tradition**.
- They are meaningful **within the tradition** as interpretive language.
- They are **not** measured variables and **not** empirical claims.
- They belong in `charts/` files under "Key observations (interpretive)".

## Empirical level

- Statements like "behavioral notes agree with the recorded chart more often
  than with a random chart" are **empirical claims**.
- They require: a formal scoring rule, a control baseline, blinding, and
  reproducible analysis.
- They belong in notebooks and results, with numbers and confidence intervals.

## Rules

1. Never present a symbolic statement as evidence for an empirical claim.
2. Never present an empirical result as proof of a symbolic system.
3. Label every statement: `[symbolic]` or `[empirical]`.
4. In charts, keep "Key observations" explicitly marked as interpretive.
5. In results, report effect sizes and controls, not just "it matched."
