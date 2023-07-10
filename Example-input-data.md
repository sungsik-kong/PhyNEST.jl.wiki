An example PHYLIP sequence alignment is located in `PhyNEST.jl.wiki/example-data` with the file name `example_n5h1.phy`. This is a simulated dataset that contains five sequences, including an outgroup. Each sequence represents a discrete species and are named as `outgroup`, `species_1`, `species_2`, `species_3`, and `species_4`. The alignment is 1 million base pairs (bp) long, composed of 4000 loci, each of which is 250 bp long. 

Take a look at the first line of the alignment by trying:
```
$PhyNEST.jl.wiki/example-data % head -n1 sample_n5h1.phy
5 1000000
```


Open `julia` and load `PhyNEST` by typing:

```@julia
julia> using PhyNEST
```

Let's execute function `greet()` to make sure `PhyNEST` is loaded correctly. `greet()` prints out the web address for Google group where users can report bugs and make suggestions, as well as citation information for `PhyNEST`.

```@julia
julia> greet()
```

<details>
<summary> <b>Click here to see the output</b> </summary>

```@julia
julia> using PhyNEST
Thank you for using PhyNEST: Phylogenetic Network Estimation using SiTe patterns (current time: 2023-06-18T14:59:14.416).
Please report bugs or make suggestions to https://groups.google.com/g/phynest-users.
If you conduct an analysis using PhyNEST, please cite:
Sungsik Kong, David Swofford, and Laura Kubatko (2022) Inference of Phylogenetic Networks from Sequence Data using Composite Likelihood.
Preprint available online on BioRxiv at https://doi.org/10.1101/2022.11.14.516468.
```

</details>

## Parsing DNA alignment

Function `readPhylip(args)` parses the input alignment and creates a `Phylip` object that contains observed site pattern frequencies for every quartet (i.e., combination of four taxa or sequences) from the data along with other relevant information. 

What goes to `args`:

- The name of the sequence alignment in parenthesis must be provided (e.g., `readPhylip("example_n5h1.phy")` for the example alignment.)

There are a few optional arguments:

- The boolean argument `showProgress` visualizes the process of data parsing and estimated remaining time. `showProgress=true` by default.

- The boolean argument `checkpoint` creates a `.ckp` file in the working directory upon the completion of the data parsing. This file will have the same name as the input alignment file with an extension `.ckp`. By default, `checkpoint=false`.

- The boolean argument `writecsv` creates a `.csv` file in the working directory upon the completion of the data parsing. This `.csv` file contains observed site pattern frequencies extracted from the data for every quartet. `writecsv=false` by default.

- `csvname` allows users to change the name of the `.csv` file created when `writecsv=true`. Desired name can be specified in the parenthesis. If `csvname` is not specified, the output `.csv` file will have the same name as the input alignment file with a prefix `sitePatternCounts_` by default.

Below we use the function `readPhylip(args)` to parse the input alignment `sample_n5h1.phy`. We will name the `Phylip` object as `phylipdata`. Using the optional arguments, we disallow visualizing the progress, and create `.ckp` and `.csv` file upon completion, where the `.csv` file will have the name `sample_n5h1.csv`. This should take less than a minute.


```@julia
julia> phylipdata = readPhylip("sample_n5h1.phy", showProgress=false, checkpoint=true, writecsv=true, csvname="sample_n5h1")
```

<details>
<summary> <b>Click here to see the output</b> </summary>

```@julia
julia> phylipdata = readPhylip("sample_n5h1.phy", showProgress=false, checkpoint=true, writecsv=true, csvname="sample_n5h1")
A [.csv] file is saved as sample_n5h1.csv.csv in the current working directory.
Summary of Phylip File
Parsing the file [sample_n5h1.phy] took 26.123 seconds.
Number of taxa: 5
Species names: ["outgroup", "species_4", "species_3", "species_1", "species_2"]
Alignment length (b.p): 1000000
Site patterns frequencies for 120 quartets computed and stored.
Try `show_sp()` function to see all quartet site patterns.
```

</details>

Now, we have parsed the input sequence alignment and computed observed quartet site pattern frequencies. But what does this mean?

## Visualizing observed quartet site pattern frequencies

The observed quartet site pattern frequencies can be presented in a tabular format using the function `show_sp(arg)`. The only mandatory `arg` is the `Phylip` objected created using `readPhylip(args)`. The output is *n* x *m* `DataFrame` object where *n* = (*k* choose 4) x 24 and *m* = 19. *k* = number of sequences. *m* is composed of four columns that represents each taxa in a quartet plus 15 possible site patterns in a quartet. Below shows the output of `show_sp(phylipdata)` that contains all quartet site pattern frequencies parsed from `sample_n5h1.phy`:

```@julia
julia> df=show_sp(phylipdata)
```

<details>
<summary> <b>Click here to see the output</b> </summary>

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

</details>

Typically, *n* is large and `show_sp(arg)` will print the truncated table. For example, 83 rows are omitted in the above example. The truncated table is sufficient when quickly checking if `readPhylip(args)` has completed properly. However, the full table may be needed if a user plans to conduct other analysis using quartet site pattern frequencies like Patterson's *D*-statistic, for instance.

To see the complete table, however, one can use the function `show(df, allrows=true)` using `julia` package `CSV`. Alternatively, the complete table can be stored locally if `writecsv=true` when using `readPhylip(args)`

Ech site pattern frequency has the heading (i.e., AAAA, AAAB, AABA ...). At a given site in an alignment, any one of four nucleotides can be assigned to a taxon. This results in 256 possible quartet site patterns, which can be generalized into 15 patterns as shown in [Chifman and Kubatko (2015)](https://www.sciencedirect.com/science/article/abs/pii/S0022519315001095).

An integer under the column `AAAA` represents the number of sites where the four taxa in interest had identical nucleotide (i.e., AAAA, CCCC, GGGG, or TTTT). Similarly, the integer under the column `AAAB` represents the number of sites where the first three taxon in the quartet of interest shared the same nucleotide that is different from the nucleotide observed in the fourth taxa (i.e., AAAC, AAAT, AAAG, CCCA, CCCT, CCCG, etc.). Thus, the sum of the 15 integers in a row is equal to the length of the alignment.

## Save time with `readCheckPoint` for repeating analysis

Parsing the input alignment using `readPhylip(args)` is typically efficient, however it can take a while particularly when the input alignment size is large. Sometimes a user may would like to conduct multiple analysis using the same data, for example, when running the network analysis in various settings. Here, a `.ckp` file can be useful.

A `.ckp` file, that is optionally created while parsing the input sequence alignment using `readPhylip(args)`, contains information stored in the `Phylip` object. Using the function `readCheckpoint(arg)`, we can back-transform the `.ckp` file to the `Phylip` object. Below example shows that it only takes 0.001698 seconds to backt-ransform the `sample_n5h1.phy.ckp` into the `Phylip` object, which originally took 26.123 seconds using `readPhylip(args)`.

```@julia
julia> @time phylipdata=readCheckPoint("sample_n5h1.phy.ckp")
```

<details>
<summary> <b>Click here to see the output</b> </summary>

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

</details>
