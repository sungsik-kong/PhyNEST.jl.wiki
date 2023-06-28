# Composite likelihood of a fixed topology

Composite likelihood refers to the formation of a likelihood function via multiplication of components for subsets of the data. It is sometimes called *pseudolikelihood* because such procedure approximates the full likelihood since the subsets may not be independent from one another. `PhyNEST` uses composite likelihood framework extending the composite likelihood function using site pattern frequencies for a phylogenetic tree proposed in [Peng et al. (2022)](doi.org/10.1093/bioinformatics/btac679) that decomposes an *n*-taxon tree into a set of quartets that includes all possible choices of four taxa. See [Kong et al. (2022)](doi.org/10.1101/2022.11.14.516468) for details.

A network topology is typically represented in an extended Newick format. Briefly, a network wih *k* hybrid nodes is written as a Newick string with *k* repeated nodes using `#` (see [Cardona et al. (2008)](doi.org/10.1186/1471-2105-9-532)). Below we demonstrate a step-by-step procedure of computing a composite likelihood of a simple 5-taxon network with a single hybridization that includes an outgroup that can be written in the extended Newick format as: 

```
(5,(4,((1,(2)#H6:::0.5),(3,#H6:::0.5))));
```

1. 






extended newick format

```@julia
```

Reading the output
branch lengths
gamma

---
# Network inference

main thing

heuristics - five moves

## Mandatory arguments
### Starting topology
random or estimated from the data

### Number of hybridization
difficult to get 

one way is do model selection

### Outgroup
rooting

Other options are explained in the following pages