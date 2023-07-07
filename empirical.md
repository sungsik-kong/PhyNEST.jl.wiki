The evidence of hybridization among primates has increased with growing fossil evidence and genomic dataset. [Vanderpool et al., 2020](https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.3000954) explore hybridization among primate deeper in evolutionary time. Using $\Delta$-test (similar to the *D*-statistic, but using gene trees), the authors detected six introgression events, all of which occurred among the species that belong to Papionini. The putative introgression events are shown below (Figure 4 in the original study). The authors mention that the phylogenetic networks analyses using `PhyloNet` and `SNaQ` failed and gave ambiguous results, respectively.

<img src="figures/journal.pbio.3000954.g004.PNG" width=500px class="center">"

(Callithrix_jacchus,(((Cercocebus_atys,Mandrillus_leucophaeus),(Papio_anubis,Theropithecus_gelada)),(Macaca_nemestrina,(Macaca_fascicularis,Macaca_mulatta))));

In this page, we are going to estimate a phylogenetic network using the data from [Vanderpool et al., 2020](https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.3000954) that contains eight sequences from eight species (including an outgroup), with an alignment length of 1,761,114 bp. We selected *Callithrix_jacchus* as an outgroup as it is still in Haplorrhini like all ingroup species but belongs to different group Platyrrhini. The sequence alignment is stored in `exaple-data` folder with filename `Vanderpool2020.phy`.
## Tasks
Please do the following tasks:

- Move to the working directory that contains the sequence alignment
- Read in the alignment `Vanderpool2020.phy` and save `.ckp` file
  * <details>
    <summary> <b>See example code click</b> </summary>
            
      ```@julia
        data=readPhylip("Vanderpool2020.phy",checkpoint=true)
      ```
    </details>

- Set the starting topology using the Newick provided above.
  * <details>
    <summary> <b>See example code click</b> </summary>
      
      ```@julia
        topology0=readTopology("(Callithrix_jacchus,(((Cercocebus_atys,Mandrillus_leucophaeus),(Papio_anubis,Theropithecus_gelada)),(Macaca_nemestrina,(Macaca_fascicularis,Macaca_mulatta))));")
      ```
    </details>

- Compute the composite likelihood of the starting topology given the data
  * <details>
    <summary> <b>See example code click</b> </summary>
      
      ```@julia
        stat,topology_01=do_optimization(topology0,data))
      ```
    </details>

- Run 1 independent run using hill climbing assuming `hmax=1`.
  * <details>
    <summary> <b>See example code</b> </summary>
            
      ```@julia
        net0=phyne!(topology0,data,"Callithrix_jacchus",do_hill_climbing=true,hmax=1)
      ```
    </details>

- Visualize the output file using DendroScope
