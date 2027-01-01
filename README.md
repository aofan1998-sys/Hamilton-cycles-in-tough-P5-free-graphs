# Hamilton cycles in tough P₅-free graphs

**Ao Fan and Ruifang Liu**  
School of Mathematics and Statistics, Zhengzhou University

[Read the paper (PDF, 28 pages)](./Hamilton_cycles_in_P5_free_graphs.pdf) · [LaTeX source](./Hamilton_cycles_in_P5_free_graphs.tex)

## Main result

**Theorem 1.1.** Every 2-tough P₅-free graph of order at least three has a Hamilton cycle.

A graph is **P₅-free** if it contains no induced path on five vertices. It is **2-tough** if every vertex set $S$ whose deletion leaves $c \ge 2$ components satisfies $|S| \ge 2c$.

Of the seven linear forests on five vertices, $P_5$ is the only connected one. For each of the six disconnected linear forests $R$, earlier work established Chvátal’s toughness conjecture for $R$-free graphs. Theorem 1.1 gives a toughness bound of 2 for the remaining case.

## Proof outline

Suppose that a 2-tough P₅-free graph $G$ of order at least three has no Hamilton cycle. Let $C$ be a longest cycle in $G$, let $H$ be a component of $G-V(C)$, and let $A_0$ be the set of neighbors of $H$ on $C$. No two vertices of $A_0$ are consecutive on $C$, so $C-A_0$ consists of $|A_0|$ nonempty paths.

Several of these paths may lie in the same component of $G-A_0$. For each component $F$ of $G-A_0$ distinct from $H$, let $r(F)$ count the paths it contains. Proposition 2.1 yields a set $S_F \subseteq V(F)$ satisfying

$$
2c(F-S_F)-|S_F| \ge r(F),
$$

where $c(J)$ denotes the number of components of a graph $J$. Taking the union of $A_0$ and all the sets $S_F$ gives a vertex cut $S$. Since $H$ remains a separate component, summing the inequalities gives

$$
2c(G-S)-|S| \ge 2+\sum_{F\ne H} r(F)-|A_0|=2,
$$

contrary to 2-toughness.
