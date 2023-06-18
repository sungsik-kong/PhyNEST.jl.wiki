# Example input data

In terminal, browse to the desired working directory and clone PhyNEST github wiki by typing:

```
git clone https://github.com/sungsik-kong/PhyNEST.jl.wiki.git
```

In the working directory, a new folder named `PhyNEST.jl.wiki` that contains tutorial markdown files and other relevant files should be created. In `PhyNEST.jl.wiki/example-data`, we prepared an example data. Let's browse into that folder and see what is inside by typing:

```
cd PhyNEST.jl.wiki/example-data; ls
```

A file named `example_n5h1.phy` should be inside `example-data`. This is a simulated sequence alignment that contains five species including an outgroup (`outgroup`, `species_1`, `species_2`, `species_3`, `species_4`). The alignment is 1 million bp long composed of 4000 loci, each of which is 250 bp long. 

> Current version of `PhyNEST` requires the sequence alignment to be in **sequential PHYLIP** format (derived from Joe Felsenstein's **PHYL**ogeny **I**nference **P**ackage). 

```
3 30
Taxon1     ACCGTTTCCACAGCATTATGG
GCTCGATGA
Taxon2     CACTTCACAAATCAATATTGA
GCTAGTGCA
Taxon3     TAAGGTATTGGGCTTGGTTCG
CAGGGGACT
```

> 22

> 33

- description - 5 taxa, bp, outgroup
- simulation pipeline
- file format : phylip

## readPhylip

## readCheckPoint

## show_sp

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
