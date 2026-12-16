# Counting balanced partitions with a prescribed square count

## Original statement

Fix $q>0$. For $b\ge2d$ and $0\le2s\le b$, the number of partitions of a set with $b$ vertices of each parity into edges and exactly $s$ squares is at most both $\exp(b(\log d-1+\Psi_q(s/b))+E)$ and $\exp(b(\log d-1+\gamma)-(s-\alpha b)^2/b+E)$, with $E=C_q(bd^{-1/3}+\log b)$ uniformly for large $d$.

## Source or original work

Guo, Kuang and Wang give the proof in the cited edition.

## Definitions and assumptions

A subcube of the binary cube fixes some coordinates. Its dimension counts the free coordinates. Put $n=2^{d-1}$. Write $f_D(d)$ for the number of partitions with dimensions in $D$, a single index for one allowed dimension and no index for unrestricted dimensions. $p=\sqrt3-1$, $\alpha=(1-p)/2$, $\gamma=-\log p-\alpha$, $a=n(\log d-1+\gamma)$. $\Psi_q(x)=\log(1+q/2)/2-x-(1-2x)\log(1-2x)/2-x\log q$, $0\log0=0$. Parity means parity of the coordinate sum.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

On some problems of subcube partitions

https://arxiv.org/pdf/2612.06977v1

File SHA-256: 7910b2d62731cc1805027b4c153c29045c5f75af0f08e5a6210fd5f400b5b1cb

p. 9, Proposition 3.2

Proposition 3.2 . Fix q>0 . For all sufficiently large d , every balanced set A\subseteq V(Q_{d}) with b\geq 2d vertices of each parity and every integer 0\leq s\leq\lfloor b/2\rfloor satisfy C_{d}(A,s)\leq\exp\left(b\left(\log d-1+\Psi_{q}(s/b)\right)+O_{q}(bd^{-1/3}+\log b)\right). (3.3) The error term is uniform over A and s . In particular, C_{d}(A,s)\leq\exp\left(b(\log d-1+\gamma)-\frac{(s-\alpha b)^{2}}{b}+O(bd^{-1/3}+\log b)\right), (3.4) uniformly over the same choices of A and s .
