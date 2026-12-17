# The Erdős, Hajnal and Moon formula for clique saturation

## Original statement

For $n\ge k\ge2$, $\operatorname{sat}(K_n,K_k)=\binom n2-\binom{n-k+2}2$.

## Source or original work

Erdős, Hajnal and Moon proved this formula. The survey states and proves the numerical equality with subtraction.

## Definitions and assumptions

For a finite simple graph with edge set $E$, a spanning edge set $F$ is saturated for a family $\mathcal C$ of forbidden edge sets if it contains none of them but adding any one missing host edge creates one. Write $\operatorname{sat}$ for the fewest edges in such an $F$. Use the complete graph on $n$ vertices. Each $k$-subset contributes its set of all pairs to $\mathcal C$.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Saturation in the Hypercube

https://web.archive.org/web/20260615233059id_/https://openproblemgarden.org/op/saturation_in_the_hypercube

File SHA-256: aedef6b6262ed8bf21410e315ec896aab5bf647105d0ead0f8c8cd32c9a0b50d

Open Problem Garden, node 60002, Discussion, complete graphs with subtraction

For $ n\geq k\geq2 $ we have $ \text{sat}(K_n,K_k) = \binom{n}{2} = \binom{n-k+2}{2} $.
