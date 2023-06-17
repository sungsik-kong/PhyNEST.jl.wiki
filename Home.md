Welcome to the PhyNEST.jl wiki! This page contains materials for a software workshop on phylogenetic networks for:
- [2023 Botany](https://2023.botanyconference.org) (Boise, Idaho): [Methodological advances in reticulate evolution](https://2023.botanyconference.org/workshops.html)

# Topics covered

This page covers steps to go from a sequence alignment to estimating phylogenetic networks. More specifically, we go through extracting quartet site pattern frequencies from the alignment, using them to compute composite likelihood on a fixed topology, and estimating the topology that maximizes the composite likelihood using two heuristics (hill climbing and simulated annealing).

- Input data
- Quartet site pattern frequencies
- Executing `PhyNEST`

# Set-up
- Download, install, and open [`Julia`](https://julialang.org).

```
To use PhyNEST.jl, Julia >= v1.7 is recommended. This package was developed in Julia 1.7.2, and has been tested for Julia >= v1.7 in OSX distributions.
```

- Install the Julia package `PhyNEST`
```@julia
using Pkg
Pkg.add("PhyNEST")
using PhyNEST
```

You can close `julia` by typing `exit()`.

- Install [Dendroscope](https://uni-tuebingen.de/fakultaeten/mathematisch-naturwissenschaftliche-fakultaet/fachbereiche/informatik/lehrstuehle/algorithms-in-bioinformatics/software/dendroscope/) to visualize the final network