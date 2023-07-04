`PhyNEST` can search the network space using one of two strategies: hill climbing and simulated annealing. Briefly, hill climbing would complete the analysis quicker but has risk of becoming stuck at the local optimum whereas simulated annealing searches the network space more exhaustively but can take longer than hill climbing.

As demonstrated in [Pre-requisite](https://github.com/sungsik-kong/PhyNEST.jl/wiki/prerequisite), `phyne!(args)` requires three mandatory arguments: the starting topology, quartet site pattern frequencies stored in the `PHYLIP` object, and the outgroup. However there are multiple optional arguments that can be adjusted. Below we conduct the network analysis using either strategy and go through how to interpret the result for each independent run.

<!---
Function `phyne!(args)` is the main function of the package `PhyNEST` that conducts the network analysis. As mentioned previously, the mandatory arguments are the starting topology, quartet site pattern frequencies stored in the `PHYLIP` object, and name of the outgroup.

There are a few optional arguments, the relevant argument when using any network analysis are:

- `hmax`=1
- `maximum_number_of_steps`=250000
- `maximum_number_of_failures`=100
- `number_of_itera`=1000
- `number_of_runs`=10
- `filename`=""

phyne!(starting_topology::HybridNetwork,p::Phylip,outgroup::String;
    hmax=1::Integer,
    maximum_number_of_steps=250000::Integer,
    maximum_number_of_failures=100::Integer,
    number_of_itera=1000::Integer,
    number_of_runs=10::Integer,
    do_hill_climbing=true::Bool,
    k=10::Integer,
    cons=0.5::Float64,
    alph=0.5::Float64,
    filename=""::AbstractString
    )
--->

# Hill-climbing

Hill climbing can be selected by setting the optional argument `do_hill_climbing=true`. In `phyne!`, hill climbing is selected by default. Therefore, a network analysis using `phyne!` using the starting topology (we use a random starting topology in the example below), data, and the outgroup (that is named as "outgorup" in our data) as shown below. We decided to name our final network as `net1`.

```@julia
net1=phyne!(random_starting_topology,phylipdata,"outgroup")
```

As the analysis starts, something similar to the following is printed on screen that includes useful information about the analysis including time of the analysis onset, dataset size, selected searching strategy, and so on.

```@julia
julia> net1=phyne!(random_starting_topology,phylipdata,"outgroup")
PhyNEST: Phylogenetic Network Estimation using SiTe patterns
Analysis start: 2023-07-01 at 16:48:52
Input sequence file: sample_n5h1.phy
Number of sequences: 5
Sequence length: 1000000
Starting Topology: (outgroup,species_1,species_2,species_3,species_4);
Outgroup specified for rooting: outgroup
Number of maximum reticulation(s): 1
The maximum number of iterations for each optimization: 1000
Search algorithm selected: Hill climbing
The maximum number of steps during search: 250000
Output file store path: /Users/khaosan/Dropbox/PhyNEST.jl.wiki/example-data
The number of processors for this analysis: 1
```

Then, for each independent run, something similar to the following is printed on screen. These tell us some specific of the network search at independent run. Roughly, it summarizes how many of each network 'moves' were made during the search, the reason for terminating the search (e.g., researched maximum number of steps, researched maximum number of consecutive failures, or others), and the final network estimated at each independent run.

```@julia
(1/10) Searching for the best network using the hill climbing algorithm, 2023-07-01 16:49:1.496
The search terminated at step 87 and at 75th consecutive failures.
Summary of each move:
Insertion of reticulation edge: 4 proposed, 1 accepted.
Tail move of reticulation edge: 25 proposed, 0 accepted.
Head move of reticulation edge: 25 proposed, 0 accepted.
Change the direction of reticulation edge: 5 proposed, 0 accepted.
Deletion of reticulation edge: 0 proposed, 0 accepted.
Nearest-neighbor interchange (NNI): 27 proposed, 3 accepted.
On the current topology, 96 moves were made, including 21 unsuccessful moves.
Terminated although it neither reached the maximum number of steps or failures,
possibly because there was no more move to make.
(1/10) Estimated topology in this run: (outgroup:4.099307748692147,((((species_3:0.6316119541666688,species_2:0.6316119541666688):0.31638660078291214,(species_4:1.0000000000000006e-10)#H6:0.947998554849581::2.1857476158833815e-15):6.947399849510649e-5,species_1:0.9480680289480761):0.5673270933421422,#H6:1.5153951221902182::0.9999999999999978):2.5839126264019288);
(1/10) Composite likelihood of the estimated topology in this run: 4.79908686476507e6
```

At the end of the analysis, `phyne!` prints the network estimated at each independent run followed by the best network estimated throughout all runs. The final network is also stored in `.out` file that is created upon the completion of the anlaysis.

```@julia

-----Summary of the networks found
Run   Composite Likelihood    Network
1	4.79908686477e6         (outgroup:4.099307748692147,((((species_3:0.6316119541666688,species_2:0.6316119541666688):0.31638660078291214,(species_4:1.0000000000000006e-10)#H6:0.947998554849581::2.1857476158833815e-15):6.947399849510649e-5,species_1:0.9480680289480761):0.5673270933421422,#H6:1.5153951221902182::0.9999999999999978):2.5839126264019288);
2	4.74134463406e6         (outgroup:9.873014355923681,(species_4:4.978557302744444,((species_3:1.5703960202935816,(species_2:1.4303350626712767)#H6:0.14006095762230486::0.5246318237325145):1.4274316184507447,(species_1:1.4303350626712767,#H6:0.0::0.4753681762674855):1.5674925760730496):1.9807296640001177):4.894457053179237);
3	4.74767656888e6         (outgroup:6.587547566712631,(species_4:3.16335468187287,(#H6:1.6950791623269237::0.2300024805998422,((species_2:2.1704607574918803e-15,(species_1:2.1704607574918803e-15)#H6:0.0::0.7699975194001578):1.2775233699426514,species_3:1.2775233699426536):0.4175557923842723):1.4682755195459443):3.424192884839761);
4	4.79934812694e6         (outgroup:4.588071773551179,(#H8:1.1223574091843962::0.4545680591271708,((species_3:1.1239958623063409,(species_4:1.1239958623063409)#H8:0.0::0.5454319408728292):0.0,(species_1:0.6784288545012462,species_2:0.6784288545012462):0.4455670078050946):1.1223574091843962):2.341718502060442);
5	4.74134463406e6         (outgroup:9.873014056142255,(((species_3:1.5703953920059508,(species_2:0.0)#H6:1.5703953920059508::0.5246316139942712):1.4274321357773632,(species_1:1.4303356774878893,#H6:1.4303356774878893::0.47536838600572884):1.5674918502954247):1.9807296102992824,species_4:4.978557138082596):4.894456918059658);
6	4.74134463406e6         (outgroup:9.873013935808101,(((species_1:1.430336353730211,(species_2:0.0)#H6:1.430336353730211::0.4753686041425541):1.56749113182852,(#H6:1.5703947913279592::0.5246313958574459,species_3:1.5703947913279592):1.4274326942307718):1.9807295865914147,species_4:4.978557072150146):4.894456863657956);
7	4.80893925052e6         (outgroup:4.071258357173914,((species_2:0.6378694203368405,(species_1:0.6378694203368405)#H8:0.0::1.0):0.697848040883944,(#H8:0.697848040883944::0.0,(species_3:1.3357174612207845,species_4:1.3357174612207845):0.0):0.0):2.7355408959531293);
8	4.74846998629e6         (outgroup:6.910915745453826,((species_4:3.3556875636861974,#H8:1.9927504539207754::0.8602778203425111):3.552713678800501e-15,((species_3:1.362937109765422)#H8:0.0::0.1397221796574889,(species_1:1.3629371097654168,species_2:1.3629371097654168):5.10702591327572e-15):1.992750453920779):3.555228181767625);
9	4.74134463406e6         (outgroup:9.87301380985743,(species_4:4.978556995305276,((species_1:1.4303351997406968,(species_2:1.4303351997406968)#H6:0.0::0.4753682702546477):1.5674922440975587,(species_3:1.570395656690376,#H6:0.14006045694967928::0.5246317297453523):1.4274317871478794):1.9807295514670202):4.894456814552154);
10	4.74134463406e6         (outgroup:9.873013935808101,(((species_1:1.430336353730211,(species_2:0.0)#H6:1.430336353730211::0.4753686041425541):1.56749113182852,(species_3:1.5703947913279592,#H6:1.5703947913279592::0.5246313958574459):1.4274326942307718):1.9807295865914147,species_4:4.978557072150146):4.894456863657956);

-----end of analysis
PhyloNetworks.HybridNetwork, Rooted Network
11 edges
11 nodes: 5 tips, 1 hybrid nodes, 5 internal tree nodes.
tip labels: outgroup, species_4, species_1, species_2, ...
(outgroup:9.873,(species_4:4.979,((species_1:1.43,(species_2:1.43)#H6:0.0::0.475):1.567,(species_3:1.57,#H6:0.14::0.525):1.427):1.981):4.894);
```

# Simulated annealing

Simulated annealing can be selected as a searching strategy by setting the optional argument `do_hill_climbing=false`. Just like in hill climbing, three mandatory arguments are required: the starting topology, data, and the outgroup. 

```@julia
net1=phyne!(random_starting_topology,phylipdata,"outgroup",do_hill_climbing=false)
```

While not necessary to modify, there are a number of parameters that can be controlled using optional arguments that may influence the results. For example, the optional argument `number_of_burn_in` and the values of `alph` and `cons`. Obviously, `number_of_burn_in` controls the number of steps that are taken during the burn in process and set as 25 by default, and `alph` and `cons` values represents $\alpha$ and $c$ values control the value of $\Beta$ in the cooling schedule. $\alpha$ and $c$ must be between 0 and 1 and roughly, smaller values would result in slower cooling, which is desirable in more difficult problems, and larger values would result in faster cooling, which would complete the search more quickly. At the end of each independent run, $k$ best topologies that has been visited during the would be printed. This $k$ value can be controlled by a user. By default $k=10$.

<details>
<summary> <b>Example output</b> </summary>
  
```@julia
PhyNEST: Phylogenetic Network Estimation using SiTe patterns
Analysis start: 2023-07-01 at 16:56:26
Input sequence file: sample_n5h1.phy
Number of sequences: 5 
Sequence length: 1000000
Starting Topology: (outgroup,species_1,species_2,species_3,species_4);
Outgroup specified for rooting: outgroup
Number of maximum reticulation(s): 1
The maximum number of iterations for each optimization: 1000
Search algorithm selected: Simulated annealing
The maximum number of steps during search: 250000
Output file store path: /Users/khaosan/Dropbox/PhyNEST.jl.wiki/example-data
The number of processors for this analysis: 1

(1/10) Searching for the best network using the simulated annealing algorithm, 2023-07-01 16:56:26.756
Running 25 burn ins...
Burn in complete. At most -log likelihood value can change 334460.5637747077 at a single step.
```

</details>

At each independent run, a list of $k$ best networks will be printed.

<details>
<summary> <b>Example output</b> </summary>
  
```@julia
Showing 10 best topologies found in this run:
Rank   Composite Likelihood    Network
1	1.41045407074e6         (1:6.195575145970819,(#H6:1.2881002563610928::1.4926100354274023e-15,(5:1.3481949252801053,((3:1.0918264248336704,4:1.0918264248336704):0.24503103729578535,(2:1.3368574621294558)#H6:0.0::0.9999999999999986):0.01133746315064954):1.2767627932104433):3.5706174274802707);
2	1.41045407074e6         (1:6.195575021870366,((2:2.624957665887544,(5:1.3481948973358706,(3:1.0918264171751508,(4:1.0e-10)#H6:1.0918264170751508::1.0):0.2563684801607198):1.2767627685516734):0.0020052427574452913,#H6:2.6269629085449893::0.0):3.5686121132253765);
3	1.41045407074e6         (1:6.195575162656915,((2:2.6249577346405264,(5:1.3481949367282322,(3:1.0918264348070574,(4:1.0e-10)#H6:1.0918264347070574::1.0):0.2563685019211748):1.2767627979122942):0.05133036023135018,#H6:2.6762880947718766::0.0):3.5192870677850387);
4	1.41045407074e6         (1:6.1955751046203416,(2:2.6249577019000703,(5:1.3481949162083158,(3:1.0918264144562486,4:1.0918264144562486):0.25636850175206716):1.2767627856917545):3.5706174027202713);
5	1.42089231005e6         (1:4.6604430075836705,(#H6:1.2540250029650095::0.9007323179970405,((2:1.4126539020195648,(3:0.6437696847893324,(4:0.6437696847893324)#H6:0.0::0.09926768200295955):0.7688842172302324):0.0,5:1.4126539020195648):0.48514078573477715):2.762648319829329);
6	1.4209277277e6         (1:4.502798942260914,((3:0.7190732988974696,(4:0.7190732988974696)#H6:0.0::0.9999999999999907):0.6501746196368557,(#H6:0.6501746196368557::9.325873406851315e-15,(5:1.3692479185343254,2:1.3692479185343254):0.0):0.0):3.1335510237265884);
7	1.4209277277e6         (1:4.502799259563019,((3:0.7190733462600911,(4:0.7190733462600911)#H6:0.0::0.9999999999994471):0.650174660042353,(#H6:0.6501746600423504::5.52891066263328e-13,(5:1.3692480063024348,2:1.3692480063024348):6.661338147750939e-15):2.6645352591003757e-15):3.1335512532605745);
8	1.4209277277e6         (1:4.502799106116794,(((5:1.3692479824278694,2:1.3692479824278694):0.0,(3:0.7190733365272576,(4:1.0e-10)#H6:0.7190733364272576::0.9999999999997198):0.6501746459006118):1.370805703659883e-5,#H6:1.369261690384906::2.802202914153895e-13):3.133537415631888);
9	1.4209277277e6         (1:4.502799151147617,(#H6:0.6796474811952736::0.9999999999999993,((3:0.7190733619644721,(4:0.7190733619644721)#H6:0.0::6.661338147750939e-16):0.6501746395298197,(5:1.3692480014942918,2:1.3692480014942918):0.0):0.02947284166545394):3.104078307987871);
10	1.42291984999e6         (1:2.86047844773003,(#H6:0.2454165679195::6.582024037805734e-15,((2:0.46993873394143965,((3:0.0,4:0.0):0.46993873394143965)#H6:0.0::0.9999999999999934):0.004398154656165942,5:0.4743368885976056):0.24101841326333406):2.1451231458690905);
Speciation times for some newicks may not have updated if estimates are weird (e.g., NaN).
The search terminated at step 96 and at 75th consecutive failures and (Cooling schedule)ci=1102.2536556919686.
Summary of each move:
Insertion of reticulation edge: 1 proposed, 1 accepted.
Tail move of reticulation edge: 28 proposed, 2 accepted.
Head move of reticulation edge: 27 proposed, 2 accepted.
Change the direction of reticulation edge: 7 proposed, 0 accepted.
Deletion of reticulation edge: 0 proposed, 0 accepted.
Nearest-neighbor interchange (NNI): 32 proposed, 5 accepted.
On the current topology, 96 moves were made, including 21 unsuccessful moves.
Terminated although it neither reached the maximum number of steps or failures,
possibly because there was no more move to make.
```

</details>

Otherwise it will be same as hill climbing.

## Pararellization

Simulated annealing traverses the network space much more exhaustively than hill climbing. Unfortunately, this means that it would require longer time to complete the analysis. We recommend, if possible, to parallelize each independent run when using the simulated annealing strategy (or hill climbing as well). This can be done very simply by using the `julia` package `Distributed`:

```@julia
using Distributed
addprocs(10)
net1=phyne!(random_starting_topology,phylipdata,"outgroup",do_hill_climbing=false)
```

In the above example, we loaded the package `Distributed` (may need to install this package), launched 10 worker processes (this value would vary depending on machine), and conducted the network analysis. Note the `.log` file will be much simplified when using parallelization.