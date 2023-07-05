# Output interpretation

Once the analysis is complete, `PhyNEST` creates two output files with extensions `.log` and `.out`. By default, these files are named as either `PhyNEST_hc` or `PhyNEST_sa`, if hill climbing or simulated annealing strategies were uesed, respectively. The output file name can be changed by a user using the optional argument `filename=""` when executing `phyne!(args)`. The `.log` file contains the output printed throughout the analysis. 

The `.out` file contains two strings of the extended Newick on line 1 and 3 (see an example below). The two strings represent identical topology, but the one on top is formatted for the `julia` package `PhyloNetworks` and `PhyloPlot` and the bottom is formatted for `DendroScope`. We provide both version to maximize interoperability.

![outfile](figures/outfile.png)

phyne creates two output files upon completion that has extension .log and .out. .log logs everything that you see on the screen during the process. 

.out contains two extended newick strings. Two networks are identical however the top one is readable by the package PhyloNetworks for downstream analysis and the bottom is readable by dendroscope for visualization.

## Visualization

See PhyloPlot for visualizing through phylonetworks.

DendroScope example.