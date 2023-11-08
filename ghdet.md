## Background
`GHDet` (Global Hybridization Detection using Phylogenetic Invariants) is a method that can detect if there is any hybridization event given a set of taxa. This method is originally implemented in a python package [`pyghdet`](https://pypi.org/project/pyghdet/) (Pythonic Global Hybridization Detection). Current implentation in `PhyNEST` uses the p-values computed for all triplets (whether or not the significance was found) in `HyDe` using the argument `display_all=true`.

## GHDet using HyDe output
```@julia
julia> p=readPhylip("sample_n5h1.txt")

Progress:
0+---------------+100%
  ***************complete
Summary of Phylip File
Parsing the file [sample_n5h1.txt] took 24.609 seconds.
Number of taxa: 5
Species names: ["5", "4", "3", "1", "2"]
Alignment length (b.p): 1000000
Site patterns frequencies for 120 quartets computed and stored.
Try `show_sp()` function to see all quartet site patterns.

julia> df=HyDe(p,"5",display_all=true)
24×11 DataFrame
 Row │ outgroup  P1      Hybrid  P2      AABB   ABAB   ABBA   Gamma         Zs ⋯
     │ String    String  String  String  Int64  Int64  Int64  Float64       Fl ⋯
─────┼──────────────────────────────────────────────────────────────────────────
   1 │ 5         4       3       1       18168   2573   2611    0.00243076     ⋯
   2 │ 5         4       3       2       23742   2022   2064    0.00192997
   3 │ 5         4       1       2       23703   2069   2069    0.0         -9
   4 │ 5         3       1       2        8005   8057   1991    0.9915
   5 │ 5         4       1       3       18168   2611   2573   -0.00244861  -9 ⋯
   6 │ 5         3       4       1        2573  18168   2611    0.49939
   7 │ 5         3       1       4        2573   2611  18168    1.00245
   8 │ 5         1       4       3        2611  18168   2573    0.50061
  ⋮  │    ⋮        ⋮       ⋮       ⋮       ⋮      ⋮      ⋮         ⋮           ⋱
  17 │ 5         1       2       4        2069   2069  23703  NaN              ⋯
  18 │ 5         2       4       1        2069  23703   2069    0.5
  19 │ 5         2       1       4        2069   2069  23703  NaN
  20 │ 5         3       2       1        8005   1991   8057    0.502152
  21 │ 5         1       3       2        8057   8005   1991    1.00872     -9 ⋯
  22 │ 5         1       2       3        8057   1991   8005    0.497848
  23 │ 5         2       3       1        1991   8005   8057   -0.00872191
  24 │ 5         2       1       3        1991   8057   8005    0.00849951
                                                    3 columns and 8 rows omitted

julia> df.Pvalue
24-element Vector{Float64}:
 0.29860882294243085
 0.25537619913254717
 1.0
 0.6598547446090592
 1.0
 1.0
 0.7009442940031406
 1.0
 0.29860882294243085
 1.0
 ⋮
 1.0
 1.0
 0.49999999949999996
 1.0
 0.49999999949999996
 0.0
 1.0
 0.0
 0.6585592875609465
 0.6598547446090592

julia> PhyNEST.cct(df.Pvalue)
1.2000000000000008e-16

julia> PhyNEST.cmc(df.Pvalue)
1.9999999999999998e-17
```

## Interpretation


## Citation
If you use `GHDet`, please cite:

Md Rejuan Haque and Laura Kubatko (2022) A global test of hybrid ancestry from genome-scale data. Preprint available online on *BioRxiv* at [https://doi.org/10.1101/2023.02.24.529943](https://doi.org/10.1101/2023.02.24.529943).
