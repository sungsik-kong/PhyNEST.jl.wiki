## Patterson's D-statistic

Patterson's *D*-statistic, also known as the ABBA-BABA test, is a commonly used statistical test to detect introgression. In short, it considers ancestral (`A`) and derived (`B`) alleles across the genomes of four taxa. Two particular allelic patterns `ABBA` and `BABA` (or `ABAB` depending on the order of the four taxa) should occur equally frequent in the absence of introgression. Significantly different frequencies of the two patterns represents the presence of introgression. See [Green et al. (2010)](https://www.science.org/doi/10.1126/science.1188021) and [Durand et al. (2011)](https://academic.oup.com/mbe/article/28/8/2239/1052492?login=true) for more information.

In `PhyNEST`, the *D*-statistic can be executed using the function `Dstat`. The mandatory input arguments are the `Phylip` object that contains the site pattern frequency information of the alignment parsed using the function `readPhylip` and the name of the outgroup taxa. Setting the optional argument `display_all=false` will only display significant results; whereas `display_all=true` will display the results for every combination of four taxa in the alignment.

```@julia
Dstat 
1. sig
2. showall
```

explain res

```@julia
save csv
```

introduce the widget weave

## HyDe

Intro

```@julia
HyDe 
1. sig
2. showall
```

explain res

mapfile

```@julia
mapfile
```

```@julia
HyDe with map
1. sig
2. showall
```

explain res

```@julia
save csv
```
