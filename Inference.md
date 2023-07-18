## Composite likelihood of a fixed topology

`PhyNEST` extends the composite likelihood (sometimes referred to as *pseudolikelihood*) function for trees proposed in [Peng et al. (2022)](https://doi.org/10.1093/bioinformatics/btac679) and see [Kong et al. (2022)](https://www.biorxiv.org/content/10.1101/2022.11.14.516468v1) for details. Below, we demonstrate obtaining the composite likelihood of a fixed topology by optimizing a set of relevant parameters (i.e., node ages $\tau$, inheritance probability $\gamma$, and population size parameter $\theta$).

<!---
Briefly, an *n*-taxon phylogenetic network is decomposed into a set of quartets (and quarnets) that includes all possible choices of four taxa. 

Composite likelihood refers to the formation of a likelihood function via multiplication of components for subsets of the data. It is sometimes called *pseudolikelihood* because such procedure approximates the full likelihood since the subsets may not be independent from one another. `PhyNEST` extends the composite likelihood function using site pattern frequencies for a phylogenetic tree proposed in [Peng et al. (2022)](doi.org/10.1093/bioinformatics/btac679) that decomposes an *n*-taxon tree into a set of quartets that includes all possible choices of four taxa. See [Kong et al. (2022)](doi.org/10.1101/2022.11.14.516468) for details.

we need to specify a topology. A network topology is typically represented in an extended Newick format. Briefly, a network wih *k* hybrid nodes is written as a Newick string with *k* repeated nodes using `#` (see [Cardona et al. (2008)](doi.org/10.1186/1471-2105-9-532)), followed by label of the reticulation node that can have three values: branch length:bootstrap support:inheritance probability. 
--->



We are going to assume the input sequence alignment data has been parsed following [Parsing input data](https://github.com/sungsik-kong/PhyNEST.jl/wiki/parsing) page. Now, the topology that we are interested in should be specified in a Newick (for trees) or an extended Newick (for networks) format using the function [`readTopology(args)`](https://crsl4.github.io/PhyloNetworks.jl/latest/lib/public/#PhyloNetworks.readTopology). Note the names of taxa in the tree must also be present in the input alignment. Below, we specify a simple five taxon network with a single hybridization and name it as `topology_0`: 

```@julia 
julia> topology_0=readTopology("(outgroup,(species_4,((species_1,(species_2)#H6:::0.5),(species_3,#H6:::0.5))));")
```

<code>
julia> topology_0=readTopology("(outgroup,(species_4,((species_1,(species_2)#H6:::0.5),(species_3,#H6:::0.5))));")
</code>

<details>
<summary> <b>Click here to see the output</b> </summary>

   ```@julia
   julia> topology_0=readTopology("(outgroup,(species_4,((species_1,(species_2)#H6:::0.5),(species_3,#H6:::0.5))));")
   PhyloNetworks.HybridNetwork, Rooted Network
   11 edges
   11 nodes: 5 tips, 1 hybrid nodes, 5 internal tree nodes.
   tip labels: outgroup, species_4, species_1, species_2, ...
   (outgroup,(species_4,((species_1,(species_2)#H6:::0.5),(species_3,#H6:::0.5))));
   ```

</details>

Now we are ready to compute the composite likelihood of the network `topology_0` given the data. We assume that the alignment `sample_n5h1.phy` has been parsed and named `phylip_data`. With these two arguments, we use the function `do_optimization(args)`. 
<!---
There are two mandatory arguments, which are the topology and the data. There are several optional arguments, however we will keep things as simple as possible for this tutorial. 
--->

`do_optimization` returns two things: some specific result from the optimization procedure and the topology with updated parameters. For this tutorial, we are going to name these outputs as `stats` and `topology_1`, respectively. An example command is shown below.

```@julia
julia> stats,topology_1=do_optimization(topology_0,phylipdata)
```

<details>
<summary> <b>Click here to see the output</b> </summary>

   ```@julia
   julia> stats,topology_1=do_optimization(topology_0,phylipdata)
   ( * Status: success

   * Candidate solution
      Final objective value:     4.741345e+06

   * Found with
      Algorithm:     BFGS

   * Convergence measures
      |x - x'|               = 5.55e-16 ≰ 0.0e+00
      |x - x'|/|x'|          = 1.21e-16 ≰ 0.0e+00
      |f(x) - f(x')|         = 0.00e+00 ≤ 0.0e+00
      |f(x) - f(x')|/|f(x')| = 0.00e+00 ≤ 0.0e+00
      |g(x)|                 = 1.45e-02 ≰ 1.0e-08

   * Work counters
      Seconds run:   0  (vs limit Inf)
      Iterations:    38
      f(x) calls:    120
      ∇f(x) calls:   39
   , PhyloNetworks.HybridNetwork, Rooted Network
   11 edges
   11 nodes: 5 tips, 1 hybrid nodes, 5 internal tree nodes.
   tip labels: outgroup, species_4, species_1, species_2, ...
   (outgroup:9.873,(species_4:4.979,((species_1:1.43,(species_2:1.43)#H6:0.0::0.475):1.567,(species_3:1.57,#H6:0.14::0.525):1.427):1.981):4.894);
   )
   ```

</details>

The `stats` portion of `do_optimization` outputs may not be interest for the majority of users. However, it contains some useful information. The composite likelihood score, for instance which stored in `stats.minimum`. See below for an example and if you are interested learn more, see [here](http://julianlsolvers.github.io/Optim.jl/v0.9.3/user/minimization/) for other information stored in `stats`.

```@julia
julia> stats.minimum
4.7413446340573225e6
```

