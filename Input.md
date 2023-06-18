

In terminal, browse to the desired working directory and clone PhyNEST github wiki by typing:

```
git clone https://github.com/sungsik-kong/PhyNEST.jl.wiki.git
```

In the working directory, a new folder named `PhyNEST.jl.wiki` that contains tutorial markdown files and other relevant files should be created. In `PhyNEST.jl.wiki/example-data`, we prepared a number of example datasets. Let's browse into that folder and see what is inside by typing:

```
cd PhyNEST.jl.wiki/example-data; ls
```

Current version of `PhyNEST` requires the sequence alignment to be in **sequential PHYLIP** format (derived from Joe Felsenstein's **PHYL**ogeny **I**nference **P**ackage). See below for an example (or type `cat simple_sample.phy` in terminal). 

```
4 30
outgroup ACCCTCGCTAGCGCTGGCTCGCGCCCGCGC
species_1 ACACTCGCTAGGGGGGGCTCGCGCTTGCGC
species_2 ACCCTCGCTAGCGCTTGCTTGCTCGCGCAC
species_3 AGCCTCGCTAGCGCTTGCTTGCTCCCGCAC
```

Input data must contain four or more sequences. `PhyNEST` further assumes that each line in input data (except for the first line) only contains sequence name and the sequence, sequence name does not contain any space, and the sequence name and the corresponding sequence is separated by a single tab or a space.

---
# Example input data

A file named `example_n5h1.phy` is located in the folder `example-data`. This is a simulated sequence alignment that contains five species including an outgroup (`outgroup`, `species_1`, `species_2`, `species_3`, `species_4`). The alignment is 1 million base pairs (bp) long, composed of 4000 loci, each of which is 250 bp long. 

Open `julia` and load `PhyNEST` using:

```@julia
julia> using PhyNEST
```

Let's run function `greet()` to make sure `PhyNEST` is loaded properly.

```@julia
julia> greet()
Thank you for using PhyNEST: Phylogenetic Network Estimation using SiTe patterns (current time: 2023-06-18T14:59:14.416).
Please report bugs or make suggestions to https://groups.google.com/g/phynest-users.
If you conduct an analysis using PhyNEST, please cite:
Sungsik Kong, David Swofford, and Laura Kubatko (2022) Inference of Phylogenetic Networks from Sequence Data using Composite Likelihood.
Preprint available online on BioRxiv at https://doi.org/10.1101/2022.11.14.516468.
```

## Parsing DNA alignment

The alignment is parsed and summarized into observed quartet site pattern frequencies using the function `readPhylip("filename")`. The name of the PHYLIP alignment (in this case "example_n5h1.phy") must be specified. 

There are a few optional arguments. 

- The progress can be visualized with `showProgress` option that takes a boolean argument (set as false in this example for brevity). 

- Another Boolean option `checkpoint` creates the `.ckp` file. If `checkpoint=true`, a checkpoint file should appear in the working directory once the parsing the alignment is complete. The `.ckp` file will have the same name as the alignment file. 

- Finally, the Boolean option `writecsv` creates a `.csv` file upon completion that contains all observed quartet site pattern frequencies extracted from the data. The `.csv` file is named as `sitePatternCounts_filename.csv`. Information in this file can be useful for other analysis that uses quartet site pattern frequencies, for example, Patterson's *D*-statistic.

Below, we parse the example PHYLIP alignment "sample_n5h1.phy", allow showing the progress, and create `.ckp` file upon completion.

```@julia
julia> phylipdata = readPhylip("sample_n5h1.phy", showProgress=true, checkpoint=true, writecsv=true)
Progress: 100%[==================================================] Time: 0:00:22
A [.csv] file is saved as sitePatternCounts_sample_n5h1.phy.csv in the current working directory.
Summary of Phylip File
Parsing the file [sample_n5h1.phy] took 24.338 seconds.
Number of taxa: 5
Species names: ["outgroup", "species_4", "species_3", "species_1", "species_2"]
Alignment length (b.p): 1000000
Site patterns frequencies for 120 quartets computed and stored.
Try `show_sp()` function to see all quartet site patterns.
```

Now, we have parsed the PHYLIP alignment and summarized it into observed quartet site pattern frequencies and named the object as `phylipdata`. But what does this mean?

## Visualizing observed quartet site pattern frequencies

The observed quartet site pattern frequencies can be presented in a tabular format using the function `show_sp()`. It creates a DataFrame object that is 


## readCheckPoint

## writecsv



---

# Empirical input data

Describe empirical data


## provide tasks
- a
- b
- c

## Run 
<details>
<summary> <b>hide and show code upon click</b> </summary>
  
  hide and show code upon click
  
  ```@julia
    hello
  ```
</details>

## answer Qeustions
q1. what is the spf of aabb for a quartet xyzk.
q2. 
q3.
