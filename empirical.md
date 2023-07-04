The evidence of hybridization among primates has increased with growing fossil evidence and genomic dataset. [Vanderpool et al., 2020](https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.3000954) aims to explore hybridization among primate deeper in evolutionary time. Using $\Delta$-test (similar to the *D*-statistics, but using gene trees), the authors ietected six introgression events, all of which occurred among th Papionini (see the figure below (Figure 4 of the original study)). The authors reported that estimating phylogenetic networks using PhyloNet failed and SNaQ gave ambiguous results.

![fishy](figures/journal.pbio.3000954.g004.PNG)

In this page, we are going to estimate a phylogenetic network using the data from [Vanderpool et al., 2020](https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.3000954) that contains eight sequences from eight species (including an outgroup), with an alignment length of 1,761,114 bp. We selected *Callithrix_jacchus* as an outgroup as it is still in Haplorrhini like all ingroup species but belongs to different group Platyrrhini. The sequence alignment is stored in `exaple-data` folder with filename `Vanderpool2020.phy`.
## Tasks
Please do the following tasks:

- Read in the alignment and name it 
  - store it as .ckp file
- Set the starting topology as the species tree above plus an outgroup
- Run 1 independent runs using hill climbing
  - hmax=1
- Visualize the output file using DendroScope

## Run 
<details>
<summary> <b>hide and show code upon click</b> </summary>
  
  hide and show code upon click
  
  ```@julia
    hello
  ```
</details>
