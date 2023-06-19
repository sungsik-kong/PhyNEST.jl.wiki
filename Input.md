

In terminal, browse to the desired working directory and clone PhyNEST github wiki locally by typing:

```
git clone https://github.com/sungsik-kong/PhyNEST.jl.wiki.git
```

A new folder named `PhyNEST.jl.wiki` that contains tutorial markdown files and other relevant files is created in the working directory. Browse into `PhyNEST.jl.wiki/example-data` by typing: 

```
cd PhyNEST.jl.wiki/example-data
```

Current version of `PhyNEST` requires input sequence alignment to be in **sequential PHYLIP** format (derived from Joe Felsenstein's **PHYL**ogeny **I**nference **P**ackage). See below for an example (or type `cat simple_sample.phy` in terminal). 

```
4 30
outgroup ACCCTCGCTAGCGCTGGCTCGCGCCCGCGC
species_1 ACACTCGCTAGGGGGGGCTCGCGCTTGCGC
species_2 ACCCTCGCTAGCGCTTGCTTGCTCGCGCAC
species_3 AGCCTCGCTAGCGCTTGCTTGCTCCCGCAC
```

Multiple sequence alignment in a sequential PHYLIP format contains two sections: (1) A header (line 1) describing the dimensions of the alignment (i.e., number of sequences and sequence length) and (2) (line 2 and onward) multiple sequence alignment itself.

Input data must contain four or more sequences. `PhyNEST` further assumes that each line in input data (except for the first line) only contains sequence name and the sequence, sequence name does not contain any space, and the sequence name and the corresponding sequence is separated by a single tab or a space.

---
# Example input data

A file named `example_n5h1.phy` is located in the folder `example-data`. This is a simulated sequence alignment that contains five species including an outgroup (`outgroup`, `species_1`, `species_2`, `species_3`, `species_4`). The alignment is 1 million base pairs (bp) long, composed of 4000 loci, each of which is 250 bp long. 

Open `julia` and load `PhyNEST` using:

```@julia
julia> using PhyNEST
```

Let's run function `greet()` to make sure `PhyNEST` is loaded properly. `greet()` also prints Google Group address to report bugs and make suggestions as well as citation information.

```@julia
julia> greet()
Thank you for using PhyNEST: Phylogenetic Network Estimation using SiTe patterns (current time: 2023-06-18T14:59:14.416).
Please report bugs or make suggestions to https://groups.google.com/g/phynest-users.
If you conduct an analysis using PhyNEST, please cite:
Sungsik Kong, David Swofford, and Laura Kubatko (2022) Inference of Phylogenetic Networks from Sequence Data using Composite Likelihood.
Preprint available online on BioRxiv at https://doi.org/10.1101/2022.11.14.516468.
```

## Parsing DNA alignment

Using the function `readPhylip("filename")`, the alignment is parsed and creates a `PHYLIP` object that contains observed quartet site pattern frequencies along with other relevant information. The name of the sequence alignment (in this case "example_n5h1.phy") must be specified. 

There are a few optional arguments. 

- Progress can be visualized with `showProgress` option that takes a boolean argument (set as false in this example for brevity). 

- A boolean option `checkpoint` creates the `.ckp` file. If `checkpoint=true`, `.ckp` file should appear in the working directory once the parsing the alignment is complete. The `.ckp` file will have the same name as the alignment file. 

- Finally, the Boolean option `writecsv` creates a `.csv` file upon completion that contains all observed quartet site pattern frequencies extracted from the data. By default, the `.csv` file is named as `sitePatternCounts_filename.csv`, but a user can also modify this using `csvname` option. Information in the `.csv` file can be useful for other analysis that uses quartet site pattern frequencies, for example, Patterson's *D*-statistic.

Below, we parse the example PHYLIP alignment "sample_n5h1.phy", disallow showing the progress, create `.ckp` and `.csv` files upon completion. We modify name of the `.csv` file as `sample_n5h1.csv`. This will take about half a minute.

```@julia
julia> phylipdata = readPhylip("sample_n5h1.phy", showProgress=false, checkpoint=true, writecsv=true, csvname="sample_n5h1.csv")
A [.csv] file is saved as sample_n5h1.csv.csv in the current working directory.
Summary of Phylip File
Parsing the file [sample_n5h1.phy] took 26.123 seconds.
Number of taxa: 5
Species names: ["outgroup", "species_4", "species_3", "species_1", "species_2"]
Alignment length (b.p): 1000000
Site patterns frequencies for 120 quartets computed and stored.
Try `show_sp()` function to see all quartet site patterns.
```

Now, we have parsed the PHYLIP alignment and summarized it into observed quartet site pattern frequencies and named the object as `phylipdata`. But what does this mean?

## Visualizing observed quartet site pattern frequencies

The observed quartet site pattern frequencies can be presented in a tabular format using the function `show_sp()`. The mandatory argument is the PHYLIP object (see above). This function presents *n* x *m* DataFrame object where *n* = (*k* choose 4) x 24 (*k* = number of sequences) and *m* = 20. Note *m* is composed of four columns that represents each species in a quartet plus 15 possible site pattern in a quartet.

Below shows the case if we want to present `phylipdata` that contains the observed quartet site pattern frequencies from `sample_n5h1.phy`:

```@julia
julia> df=show_sp(phylipdata)
120×19 DataFrame
 Row │ i          j          k          l          AAAA    AAAB    AABA    AABB   AABC   ABAA    ABAB   ABAC   ABBA   BAAA    ABBC   CABC   BACA   BCAA   ABCD
     │ Any        Any        Any        Any        Int64   Int64   Int64   Int64  Int64  Int64   Int64  Int64  Int64  Int64   Int64  Int64  Int64  Int64  Int64
─────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
   1 │ outgroup   species_4  species_3  species_1  731034   29756   29697  18168   1757   45126   2573   1399   2611  122101   3466   1405   3447   7203    257
   2 │ outgroup   species_4  species_3  species_2  736589   24201   24366  23742   1514   45895   2022   1181   2064  123279   2835   1144   2828   8129    211
   3 │ outgroup   species_4  species_1  species_2  736477   24254   24478  23703   1500   45938   2069   1135   2069  123249   2803   1096   2811   8209    209
   4 │ outgroup   species_3  species_1  species_2  757451   18709   25033   8005    690   24964   8057    692   1991  143031   2450    619   4062   4125    121
   5 │ species_4  species_3  species_1  species_2  832577   20558   27291   7836    706   27149   7852    716   1427   67905   1165    640   2009   2109     60
   6 │ outgroup   species_4  species_1  species_3  731034   29697   29756  18168   1757   45126   2611   1405   2573  122101   3447   1399   3466   7203    257
   7 │ outgroup   species_3  species_4  species_1  731034   29756   45126   2573   1399   29697  18168   1757   2611  122101   3466   1405   7203   3447    257
   8 │ outgroup   species_3  species_1  species_4  731034   45126   29756   2573   1399   29697   2611   1405  18168  122101   7203   1757   3466   3447    257
   9 │ outgroup   species_1  species_4  species_3  731034   29697   45126   2611   1405   29756  18168   1757   2573  122101   3447   1399   7203   3466    257
  10 │ outgroup   species_1  species_3  species_4  731034   45126   29697   2611   1405   29756   2573   1399  18168  122101   7203   1757   3447   3466    257
  11 │ species_4  outgroup   species_3  species_1  731034   29756   29697  18168   1757  122101   2611   3466   2573   45126   1399   3447   1405   7203    257
  12 │ species_4  outgroup   species_1  species_3  731034   29697   29756  18168   1757  122101   2573   3447   2611   45126   1405   3466   1399   7203    257
  13 │ species_4  species_3  outgroup   species_1  731034   29756  122101   2611   3466   29697  18168   1757   2573   45126   1399   3447   7203   1405    257
  14 │ species_4  species_3  species_1  outgroup   731034  122101   29756   2611   3466   29697   2573   3447  18168   45126   7203   1757   1399   1405    257
  15 │ species_4  species_1  outgroup   species_3  731034   29697  122101   2573   3447   29756  18168   1757   2611   45126   1405   3466   7203   1399    257
  16 │ species_4  species_1  species_3  outgroup   731034  122101   29697   2573   3447   29756   2611   3466  18168   45126   7203   1757   1405   1399    257
  17 │ species_3  outgroup   species_4  species_1  731034   29756   45126   2573   1399  122101   2611   3466  18168   29697   1757   7203   1405   3447    257
  18 │ species_3  outgroup   species_1  species_4  731034   45126   29756   2573   1399  122101  18168   7203   2611   29697   1405   3466   1757   3447    257
  19 │ species_3  species_4  outgroup   species_1  731034   29756  122101   2611   3466   45126   2573   1399  18168   29697   1757   7203   3447   1405    257
  ⋮  │     ⋮          ⋮          ⋮          ⋮        ⋮       ⋮       ⋮       ⋮      ⋮      ⋮       ⋮      ⋮      ⋮      ⋮       ⋮      ⋮      ⋮      ⋮      ⋮
 103 │ species_3  species_4  species_1  species_2  832577   20558   27291   7836    706   67905   1427   1165   7852   27149    716   2009    640   2109     60
 104 │ species_3  species_4  species_2  species_1  832577   27291   20558   7836    706   67905   7852   2009   1427   27149    640   1165    716   2109     60
 105 │ species_3  species_1  species_4  species_2  832577   20558   67905   1427   1165   27291   7836    706   7852   27149    716   2009   2109    640     60
 106 │ species_3  species_1  species_2  species_4  832577   67905   20558   1427   1165   27291   7852   2009   7836   27149   2109    706    716    640     60
 107 │ species_3  species_2  species_4  species_1  832577   27291   67905   7852   2009   20558   7836    706   1427   27149    640   1165   2109    716     60
 108 │ species_3  species_2  species_1  species_4  832577   67905   27291   7852   2009   20558   1427   1165   7836   27149   2109    706    640    716     60
 109 │ species_1  species_4  species_3  species_2  832577   20558   27149   7852    716   67905   1427   1165   7836   27291    706   2109    640   2009     60
 110 │ species_1  species_4  species_2  species_3  832577   27149   20558   7852    716   67905   7836   2109   1427   27291    640   1165    706   2009     60
 111 │ species_1  species_3  species_4  species_2  832577   20558   67905   1427   1165   27149   7852    716   7836   27291    706   2109   2009    640     60
 112 │ species_1  species_3  species_2  species_4  832577   67905   20558   1427   1165   27149   7836   2109   7852   27291   2009    716    706    640     60
 113 │ species_1  species_2  species_4  species_3  832577   27149   67905   7836   2109   20558   7852    716   1427   27291    640   1165   2009    706     60
 114 │ species_1  species_2  species_3  species_4  832577   67905   27149   7836   2109   20558   1427   1165   7852   27291   2009    716    640    706     60
 115 │ species_2  species_4  species_3  species_1  832577   27291   27149   1427    640   67905   7852   2009   7836   20558    706   2109    716   1165     60
 116 │ species_2  species_4  species_1  species_3  832577   27149   27291   1427    640   67905   7836   2109   7852   20558    716   2009    706   1165     60
 117 │ species_2  species_3  species_4  species_1  832577   27291   67905   7852   2009   27149   1427    640   7836   20558    706   2109   1165    716     60
 118 │ species_2  species_3  species_1  species_4  832577   67905   27291   7852   2009   27149   7836   2109   1427   20558   1165    640    706    716     60
 119 │ species_2  species_1  species_4  species_3  832577   27149   67905   7836   2109   27291   1427    640   7852   20558    716   2009   1165    706     60
 120 │ species_2  species_1  species_3  species_4  832577   67905   27149   7836   2109   27291   7852   2009   1427   20558   1165    640    716    706     60
                                                                                                                                                 83 rows omitted
```

Typically, *n* is large and `julia` will show truncated version. For example, 83 rows were omitted in the above DataFrame. One can use the function `show(df, allrows=true)` in `julia` package `CSV` to see the entire rows. Alternatively, one can use the option `writecsv=true` when using `readPhylip()`. 

row

column

site patterns

## Save time when repeating with `readCheckPoint`


```@julia
julia> @time phylipdata=readCheckPoint("sample_n5h1.phy.ckp")
  0.001698 seconds (5.84 k allocations: 490.103 KiB)
Summary of Phylip File
Parsing the file [sample_n5h1.phy] took 26.123 seconds.
Number of taxa: 5
Species names: ["outgroup", "species_4", "species_3", "species_1", "species_2"]
Alignment length (b.p): 1000000
Site patterns frequencies for 120 quartets computed and stored.
Try `show_sp()` function to see all quartet site patterns.
```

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
