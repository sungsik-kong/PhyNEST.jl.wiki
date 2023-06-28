# Composite likelihood of a fixed topology

Composite likelihood refers to the formation of a likelihood function via multiplication of components for subsets of the data. It is sometimes called *pseudolikelihood* because such procedure approximates the full likelihood since the subsets may not be independent from one another. `PhyNEST` uses composite likelihood framework extending the composite likelihood function using site pattern frequencies for a phylogenetic tree proposed in [Peng et al. (2022)](doi.org/10.1093/bioinformatics/btac679) that decomposes an *n*-taxon tree into a set of quartets that includes all possible choices of four taxa. See [Kong et al. (2022)](doi.org/10.1101/2022.11.14.516468) for details.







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