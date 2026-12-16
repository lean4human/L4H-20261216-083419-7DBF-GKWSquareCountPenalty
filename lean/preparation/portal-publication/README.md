# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Counting balanced partitions with a prescribed square count

## Original statement

    Fix $q>0$. For $b\ge2d$ and $0\le2s\le b$, the number of partitions of a set with $b$ vertices of each parity into edges and exactly $s$ squares is at most both $\exp(b(\log d-1+\Psi_q(s/b))+E)$ and $\exp(b(\log d-1+\gamma)-(s-\alpha b)^2/b+E)$, with $E=C_q(bd^{-1/3}+\log b)$ uniformly for large $d$.

## Source or original work

    Guo, Kuang and Wang give the proof in the cited edition.

## Definitions and assumptions

    A subcube of the binary cube fixes some coordinates. Its dimension counts the free coordinates. Put $n=2^{d-1}$. Write $f_D(d)$ for the number of partitions with dimensions in $D$, a single index for one allowed dimension and no index for unrestricted dimensions. $p=\sqrt3-1$, $\alpha=(1-p)/2$, $\gamma=-\log p-\alpha$, $a=n(\log d-1+\gamma)$. $\Psi_q(x)=\log(1+q/2)/2-x-(1-2x)\log(1-2x)/2-x\log q$, $0\log0=0$. Parity means parity of the coordinate sum.
