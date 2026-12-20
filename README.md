# Hamilton cycles and toughness in P₅-free graphs

**Ao Fan and Ruifang Liu**  
School of Mathematics and Statistics, Zhengzhou University

[Read the paper (PDF, 52 pages)](./Hamilton_cycles_in_P5_free_graphs.pdf)

**Theorem 1.1.** Every 5/2-tough P₅-free graph on at least three vertices has a Hamilton cycle.

A graph is P₅-free if it contains no induced path on five vertices. It is 5/2-tough if every set of vertices whose deletion leaves *c* ≥ 2 components has size at least 5*c*/2.

P₅ is the only connected linear forest on five vertices. Combining our theorem with earlier results for the six disconnected cases gives a uniform bound in Chvátal’s toughness conjecture. For each linear forest *R* on five vertices, every 14-tough graph on at least three vertices with no induced copy of *R* has a Hamilton cycle.

## Does 3/2-toughness suffice for P₅-free graphs?

For every positive integer *k*, [Chvátal’s construction](https://doi.org/10.1016/0012-365X%2873%2990138-6) gives a split graph with toughness 3*k*/(2*k* + 1) and no Hamilton cycle. These graphs are P₅-free, and their toughness approaches 3/2 from below. Thus no constant smaller than 3/2 can suffice.

[Grimm, Johnsen and Shan](https://doi.org/10.1016/j.disc.2023.113578) proved that every 3/2-tough P₅-free graph on at least three vertices has a 2-factor, a collection of vertex-disjoint cycles covering all vertices. The question is whether one can always choose this 2-factor to be a single cycle.

## Proof idea

Let *C* be a longest cycle and let *H* be a component outside *C*. Deleting the neighbors of *H* from *C* leaves a collection of paths. Several of these paths may still lie in the same component of the remaining graph, so counting paths alone does not give a contradiction.

Proposition 2.1 (page 4) treats the paths in each component together. If we cannot rearrange them to extend *C* through *H*, we use their endpoints to find a cut within that component. Combining these cuts and counting *H* separately gives a contradiction to 5/2-toughness.
