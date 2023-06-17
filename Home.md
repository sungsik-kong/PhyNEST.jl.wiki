Welcome to the [`PhyNEST`](https://github.com/sungsik-kong/PhyNEST.jl) (Phylogenetic Network Estimation using SiTe patterns) wiki! This page contains materials for a software workshop on phylogenetic networks in:

- [2023 Botany](https://2023.botanyconference.org) (Boise, Idaho): [Methodological advances in reticulate evolution](https://2023.botanyconference.org/workshops.html)

# Topics covered

This page covers steps to go from a sequence alignment to estimating phylogenetic networks. More specifically, we go through extracting quartet site pattern frequencies from the alignment, using them to compute composite likelihood on a fixed topology, and estimating the topology that maximizes the composite likelihood using two heuristics (hill climbing and simulated annealing).

- Input data
- Computing quartet site pattern frequencies from the data
- Estimating phylogenetic networks using [`PhyNEST`](https://github.com/sungsik-kong/PhyNEST.jl)

# Set-up

- Download, install, and open [`julia`](https://julialang.org).

    >*Julia >= v1.7 is recommended to use PhyNEST.*

- Install the Julia package [`PhyNEST`](https://github.com/sungsik-kong/PhyNEST.jl). You can check the version of the installed `PhyNEST` by typing `Pkg.status("PhyNEST")` in `julia` prompt. `Julia` can be closed by typing `exit()`.

```@julia
julia> using Pkg
julia> Pkg.add("PhyNEST")
julia> using PhyNEST
julia> Pkg.status("PhyNEST")
julia> exit()
```

- Install [Dendroscope](https://uni-tuebingen.de/fakultaeten/mathematisch-naturwissenschaftliche-fakultaet/fachbereiche/informatik/lehrstuehle/algorithms-in-bioinformatics/software/dendroscope/) to visualize the final network.