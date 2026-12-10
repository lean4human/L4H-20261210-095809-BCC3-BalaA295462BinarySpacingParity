# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Peter Bala’s binary spacing conjecture for the parity of OEIS A295462

## Original statement

    For each integer $n\ge 0$, let
    
    $$a(n)=\frac{(15n)!\,(2n)!}{(10n)!\,(6n)!\,n!}.$$
    
    Prove that $a(n)$ is a natural number and that it is odd if and only if any two successive $1$ bits in the binary expansion of $n$ have at least three $0$ bits between them. Equivalently, the odd terms are exactly those whose indices belong to OEIS A048718.

## Source or original work

    Peter Bala, parity conjecture in The On-Line Encyclopedia of Integer Sequences, A295462, REFERENCES (%D), 23 August 2026. Related note by Bala, A295462(n) is divisible by 6*n+1 and 10*n+1 (2026), pp. 1–3, proves the two divisibility assertions.

## Definitions and assumptions

    Interpret the quotient in $\mathbb{Q}$. Take the least significant binary position to be $0$. The spacing condition is satisfied when there are fewer than two $1$ bits.
