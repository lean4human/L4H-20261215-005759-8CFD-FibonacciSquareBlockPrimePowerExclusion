# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Excluded prime power lengths for divisible Fibonacci square sums

## Original statement

    For every prime $p\ne5$, integer $a\ge2$ and starting index $i\ge1$, is $\sum_{j=0}^{p^a-1} F_{i+j}^2$ never divisible by $p^a$?

## Source or original work

    OEIS A403235, revision fifteen, December 2026. The entry lists Ctibor O. Zizka as its author.

## Definitions and assumptions

    Let $F_0=0$, $F_1=1$ and $F_{j+2}=F_{j+1}+F_j$. A qualifying block has positive length $k$, starts at $i\ge1$ and satisfies $k\mid\sum_{j=0}^{k-1}F_{i+j}^2$.
