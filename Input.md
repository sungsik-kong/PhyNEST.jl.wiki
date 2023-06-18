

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

Open `julia` and load `PhyNEST.jl` using:

```@julia
julia> using PhyNEST
```

## Parsing DNA alignment
The alignment is parsed with the function `readPhylip()`. The progress can be visualized with `showProgress` option that takes a boolean argument (set as false in this example for brevity). In the following command, we also set `checkpoint` option as true to create the `.ckp` file. Once the parsing the alignment is complete, a checkpoint file `example_n5h1.phy.ckp` should appear in the directory. The `.ckp` file will have the same name as the alignment file.

```@julia


```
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
