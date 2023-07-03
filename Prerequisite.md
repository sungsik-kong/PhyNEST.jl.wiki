# Network inference
Function `phyne!(args)` in `PhyNEST` performs the network inference. A user is given a choice of two network space searching strategies: hill climbing and simulated annealing. To initiate the network inference, `phyne!(args)` requires three mandatory arguments:

- Starting topology (read using `readTopology`; see [here](https://github.com/sungsik-kong/PhyNEST.jl/wiki/inference))
- Sequence alignment (parsed using `readPhylip`; see [here](https://github.com/sungsik-kong/PhyNEST.jl/wiki/example-input-data))
- An outgroup

Below, we present some suggestions for executing `phyne!(arg)`. In particular, we discuss how to get a starting topology and how to select the expected number of hybridization events in the final network (i.e., the optional argument `hmax`).

## Starting topology
### Random topology

Using a random starting topology is not recommended because it is expected to take longer for finishing the analysis and potentially increase the risk of becoming stuck at the local optimum (particularly when using the hill climbing strategy). Nevertheless, this is one way to quickly initiate the network analysis. Below we specified `random_starting_topology`, a completely unresolved topology as a starting topology.

```@julia
julia> random_starting_topology=readTopology("(outgroup,species_1,species_2,species_3,species_4);")
```

### Estimated topology

A better way to select a starting topology is by estimating a species tree using virtually any reliable phylogenetic tree inference method. SVDQuartets is a good option since it also directly takes the sequence alignment as an input and can estimate the species tree very quickly.

Alternatively, a user can estimate a tree using `phyne!(args)` by setting the optional argument `hmax=0` (i.e., expected number of hybridization event). However, a starting topology still need to be specified in this case. We may have no other good option but use a random topology in this case. Below we show an example of estimating a species tree topology. 

If the goal is to estimate a network, estimating the starting topology can be further facilitated by setting the optional argument `number_of_runs` to a small value. We set it as 1 in the example below. We name the estimated topology as `estimated_starting_topology`.

```@julia
julia> random_starting_topology=readTopology("(outgroup,species_1,species_2,species_3,species_4);")
julia> estimated_starting_topology=phyne!(random_starting_topology,phylipdata,"outgroup",hmax=0,number_of_runs=1)
```

<details>
<summary> <b>Click here to see the output</b> </summary>

```@julia
julia> random_starting_topology=readTopology("(outgroup,species_1,species_2,species_3,species_4);")
julia> estimated_starting_topology=phyne!(random_starting_topology,phylipdata,"outgroup",hmax=0,number_of_runs=1)
PhyNEST: Phylogenetic Network Estimation using SiTe patterns
Analysis start: 2023-06-28 at 13:57:00
Input sequence file: sample_n5h1.phy
Number of sequences: 5
Sequence length: 1000000
Starting Topology: (outgroup,species_1,species_2,species_3,species_4);
Outgroup specified for rooting: outgroup
Number of maximum reticulation(s): 0
The maximum number of iterations for each optimization: 1000
Search algorithm selected: Hill climbing
The maximum number of steps during search: 250000
Output file store path: /Users/khaosan/Dropbox/PhyNEST.jl.wiki/example-data
The number of processors for this analysis: 1

(1/1) Searching for the best network using the hill climbing algorithm, 2023-06-28 13:57:0.101
The search terminated at step 36 and at 24th consecutive failures.
Summary of each move:
Insertion of reticulation edge: 0 proposed, 0 accepted.
Tail move of reticulation edge: 0 proposed, 0 accepted.
Head move of reticulation edge: 0 proposed, 0 accepted.
Change the direction of reticulation edge: 0 proposed, 0 accepted.
Deletion of reticulation edge: 0 proposed, 0 accepted.
Nearest-neighbor interchange (NNI): 35 proposed, 4 accepted.
On the current topology, 25 moves were made, including 1 unsuccessful moves.
Terminated although it neither reached the maximum number of steps or failures,
possibly because there was no more move to make.
(1/1) Estimated topology in this run: (outgroup:6.08464382936271,(((species_2:1.1164900075236928,species_3:1.1164900075236928):0.24378881437853406,species_1:1.3602788219022268):1.542970049485465,species_4:2.903248871387692):3.181394957975018);
(1/1) Composite likelihood of the estimated topology in this run: 4.748445058064804e6

-----Summary of the networks found
Run   Composite Likelihood    Network
1	4.74844505806e6         (outgroup:6.08464382936271,(((species_2:1.1164900075236928,species_3:1.1164900075236928):0.24378881437853406,species_1:1.3602788219022268):1.542970049485465,species_4:2.903248871387692):3.181394957975018);

-----end of analysis
PhyloNetworks.HybridNetwork, Rooted Network
8 edges
9 nodes: 5 tips, 0 hybrid nodes, 4 internal tree nodes.
tip labels: outgroup, species_2, species_3, species_1, ...
(outgroup:6.085,(((species_2:1.116,species_3:1.116):0.244,species_1:1.36):1.543,species_4:2.903):3.181);
```

</details>

Now we can use `estimated_starting_topology` as the starting topology. We are going to discuss how to interpret the result of the independent run in the following section. 

## Sequence alignment

An input sequence alignment can be parsed and stored in the `PHYLIP` object as shown [here](https://github.com/sungsik-kong/PhyNEST.jl/wiki/example-input-data). 


## Outgroup

A single outgroup needs to be specified. It must be present in both starting topology and sequence alignment. 


## Number of hybridization

By default, `phyne!(args)` assumes there is a single hybridization event in the final network. The number of hybridization events can be modified by altering the optional parameter `hmax`. While `hmax` must be specified in prior to the analysis, there is no good way to get this value in prior to the analysis. However, the upper bound of `hmax` in `PhyNEST` can be calculated using $\lfloor\frac{n-1}{2}\rfloor$, where $n$ is number of ingroup taxa.

If possible, it is recommended to conduct multiple network analysis from `hmax=1` to `hmax=x` where `x` is the upper bound of `hmax`.


- (Expected) number of hybridization events
The expected number of reticulations (`hmax`) must be specified to initiate network search. Unfortunately, there is no good way to get this value in prior to the analysis. One way to estimate `hmax` is via model selection procedure, the strategy used in `SNaQ` for example. 

First, it is important to know that there is an upper limit of reticulations that a network can have. More specifically, the level-1 networks that are considered in `PhyNEST` can have maximum $\lfloor\frac{n-1}{2}\rfloor$ reticulations, where $n$ is number of ingroup taxa. 

Then, one can conduct network estimation sequentially from $hmax=0$ to $hmax \ge \lfloor\frac{n-1}{2}\rfloor$ and observe the $\gamma$ values in each of the network. When $\gamma$ for one of the reticulations becomes highly skewed for $x$, we set $hmax=x-1$. When identifying $hmax$, observing the composite likelihood is not very helpful because it is expected to improve as the complexity of the model increases (i.e., increase in the number of reticulations).

For example, 
