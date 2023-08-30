Welcome to the [`PhyNEST`](https://github.com/sungsik-kong/PhyNEST.jl) (**Phy**logenetic **N**etwork **E**stimation using **S**i**T**e patterns) <span style="font-family:Papyrus; font-size:4em;">wiki</span> page! 

[`PhyNEST`](https://github.com/sungsik-kong/PhyNEST.jl) is a [`julia`](https://julialang.org) package for inferring phylogenetic networks from genomic sequence data. This page contains materials for software workshop on phylogenetic networks and reticulate evolution at:

- [Botany 2023](https://2023.botanyconference.org): [Methodological advances in reticulate evolution](https://2023.botanyconference.org/workshops.html) (Boise, ID., USA) ([Slides](slides/Kong-Botany2023-workshop.pdf))

## Documentation
Please see [here](https://sungsik-kong.github.io/PhyNEST.jl/) for detailed documentation of [`PhyNEST`](https://github.com/sungsik-kong/PhyNEST.jl).

## Topics covered

The workshop covers steps to go from parsing input sequence alignment to estimating phylogenetic networks using [`PhyNEST`](https://github.com/sungsik-kong/PhyNEST.jl). More specifically, we will walk through how to extract the quartet site pattern frequencies from the multiple sequence alignment, to use those site pattern frequencies to compute composite likelihood on a fixed topology, and to estimate the phylogenetic network that maximizes composite likelihood using two heuristics: hill climbing and simulated annealing.

## Installation

- Download, install, and open [`julia`](https://julialang.org).

    >*`julia` version >= 1.7 is recommended to use PhyNEST.*

- In [`julia`](https://julialang.org), install [`PhyNEST`](https://github.com/sungsik-kong/PhyNEST.jl). 
    - First, load [`Pkg`](https://docs.julialang.org/en/v1/stdlib/Pkg/), [`julia`](https://julialang.org)'s built-in package manager (command: `using Pkg`)
    - Then, install [`PhyNEST`](https://github.com/sungsik-kong/PhyNEST.jl) (command: `Pkg.add("PhyNEST")`)
    - Load [`PhyNEST`](https://github.com/sungsik-kong/PhyNEST.jl) (command: `using PhyNEST`)
    - Check the installed version of [`PhyNEST`](https://github.com/sungsik-kong/PhyNEST.jl) (command: `Pkg.status("PhyNEST")`), just to make sure it is successfully installed
    - Close [`julia`](https://julialang.org) (command: `exit()`)

    <!---
    > fyi: [`julia`](https://julialang.org) can be closed by typing `exit()`.
    :sweat_smile:
    ---> 

    ```@julia
    julia> using Pkg
    julia> Pkg.add("PhyNEST")
    julia> using PhyNEST
    julia> Pkg.status("PhyNEST")
        Status `~/.julia/environments/v1.7/Project.toml`
    [115de871] PhyNEST v0.1.10
    julia> exit()
    ```

- Download and install [Dendroscope](https://uni-tuebingen.de/fakultaeten/mathematisch-naturwissenschaftliche-fakultaet/fachbereiche/informatik/lehrstuehle/algorithms-in-bioinformatics/software/dendroscope/) to visualize the network.
<!---
(Alternatively, another [`julia`](https://julialang.org) package [`PhyloPlot`](https://github.com/cecileane/PhyloPlots.jl) that displays phylogenetic networks and trees can be used.)
--->

## Citation
Sungsik Kong, David Swofford, and Laura Kubatko (2022) Inference of Phylogenetic Networks from Sequence Data using Composite Likelihood. Preprint available online on *BioRxiv* at [https://doi.org/10.1101/2022.11.14.516468](https://doi.org/10.1101/2022.11.14.516468).

## Getting help
Please use [google group](https://groups.google.com/g/phynest-users) to report bugs or post questions and/or suggestions.