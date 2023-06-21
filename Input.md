

In terminal, browse to the desired working directory and clone `PhyNEST` github wiki locally by typing:

```
git clone https://github.com/sungsik-kong/PhyNEST.jl.wiki.git
```

A new folder named `PhyNEST.jl.wiki` that contains tutorial markdown and other relevant files is cloned in the working directory. Go to `PhyNEST.jl.wiki/example-data` by typing: 

```
cd PhyNEST.jl.wiki/example-data
```

Current version of `PhyNEST` requires input sequence alignment to be in **sequential PHYLIP** format (derived from Joe Felsenstein's **PHYL**ogeny **I**nference **P**ackage). See below for an example (or type `cat simple_sample.phy` in terminal if you are in `PhyNEST.jl.wiki/example-data` directory). 

```
4 30
outgroup ACCCTCGCTAGCGCTGGCTCGCGCCCGCGC
species_1 ACACTCGCTAGGGGGGGCTCGCGCTTGCGC
species_2 ACCCTCGCTAGCGCTTGCTTGCTCGCGCAC
species_3 AGCCTCGCTAGCGCTTGCTTGCTCCCGCAC
```

Multiple sequence alignment in a sequential PHYLIP format contains two sections: (1) a header (line 1) that describes the dimensions of the alignment (i.e., number of sequences and sequence length of the alignment) and (2) multiple sequence alignment itself from line 2 and onward.

<span style="color:blue">Note: </span>.The input alignment must contain *four or more* sequences. `PhyNEST` further assumes that each line in the input alignment (except for the first line) only contains sequence name and the sequence. Sequence name should *not contain any space* and the sequence name and the corresponding sequence is separated by a *single tab or a space*.
