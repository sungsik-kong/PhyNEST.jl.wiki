# Visualization and output interpretation

Once the analysis is complete, `PhyNEST` creates two output files with extensions `.log` and `.out`. By default, these files are named as either `PhyNEST_hc` or `PhyNEST_sa`, if hill climbing or simulated annealing strategies were used, respectively. Note the output file name can be changed to a user-desired name using the optional argument `filename=""` when running `phyne!(args)`. The `.log` file contains the output printed throughout the analysis. 

The `.out` file contains two extended Newick strings on line 1 and 3. 

![outfile](figures/outfile.png)
*image_caption*

The two strings represent identical topology, but the one on top is formatted for `PhyloNetworks` and `PhyloPlot` and the bottom is formatted for `DendroScope`. Simply, the `DendroScope` cannot recognize inheritance probabilities assigned to the hybrid node. We provide both version to maximize interoperability.

The top extended Newick string can be visualized using `PhyloPlots`. See [here](https://github.com/crsl4/PhyloNetworks.jl/wiki/SNaQ) for detailed explanation on how to do this.

In DendroScope, browse to `File>Enter Trees or Networks`. Copy and paste the bottom Newick the to prompt, and click `OK`.

![dendroscope1](figures/dendroscope1.png)

![dendroscope2](figures/dendroscope2.png)

![dendroscope3](figures/dendroscope3.png)