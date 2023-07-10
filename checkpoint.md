### Save time with `readCheckPoint(arg)` for repetitive analyses

Parsing the input alignment using `readPhylip(args)` is typically efficient, however, it can take some time particularly when the input alignment size is large. Sometimes a user may would like to conduct multiple analysis using the same data; for example, when running the network analyses in different settings. In such scenarios, the `.ckp` file can be useful.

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