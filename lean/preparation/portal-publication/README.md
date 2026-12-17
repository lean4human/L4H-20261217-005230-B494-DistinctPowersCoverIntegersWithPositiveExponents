# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős Problem 124 on covering large integers with distinct powers above a positive exponent cutoff

## Original statement

    Let $3\le d_1<\cdots<d_r$ be integers such that
    
    $$\sum_{i=1}^{r}\frac{1}{d_i-1}\ge 1.$$
    
    Suppose also that $\gcd(d_1,\ldots,d_r)=1$. For every integer $k\ge 1$, is every sufficiently large integer $n$ expressible using finite sets of exponents $E_i\subseteq\mathbb{Z}_{\ge k}$, one for each base, in the following form?
    
    $$n=\sum_{i=1}^{r}\sum_{j\in E_i} d_i^j$$

## Source or original work

    Burr, Erdős, Graham and Li, Complete sequences of sets of integer powers (1996), section 1, printed page 133, sufficiency direction as posed for finite sets of bases in Erdős Problem 124, second question.

## Definitions and assumptions

    An exponent may occur at most once for each base. Powers from different bases can both be selected even if their numerical values coincide. An empty exponent set contributes zero. The threshold for the sufficiently large integers may depend on the bases and the cutoff. The greatest common divisor is taken over the full set of bases.
