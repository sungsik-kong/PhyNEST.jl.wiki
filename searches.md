`PhyNEST` can search the network space using one of two strategies: hill-climbing and simulated annealing. Hill climbing is a straight forward heuristic strategy that traverses the network space by strictly allowing upward movement. It is relatively efficient and reasonable well performing strategy, however, one should keep in mind that it has risk of becoming stuck at the local optimum.

# Hill-climbing

Function `phyne!(args)` is the main function of the package `PhyNEST` that conducts the network analysis. As mentioned previously, the mandatory arguments are the starting topology, quartet site pattern frequencies stored in the `PHYLIP` object, and name of the outgroup.

Network searching strategies can be selected using the boolean option `do_hill_climbing`. Obviously, when  `do_hill_climbing=true`, the network space is being searched using the hill-climbing and if `do_hill_climbing=false`, the network space is being searched using the simulated annealing strategy.

There are a few optional arguments, some of which are relevant when using hill climbing approach and some are for 

phyne!(starting_topology::HybridNetwork,p::Phylip,outgroup::String;
    hmax=1::Integer,
    maximum_number_of_steps=250000::Integer,
    maximum_number_of_failures=100::Integer,
    number_of_itera=1000::Integer,
    number_of_runs=10::Integer,
    do_hill_climbing=true::Bool,
    number_of_burn_in=25::Integer,
    k=10::Integer,
    cons=0.5::Float64,
    alph=0.5::Float64,
    filename=""::AbstractString
    )




## Simulated annealing
