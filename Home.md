Welcome to the mongrail wiki!

# Installation

## Linux

Download the file [mongrail.linux.1.0.2.tar.gz](https://github.com/mongrail/mongrail/releases/download/v1.0.2/mongrail.linux.1.0.2.tar.gz) and unzip the archive. A folder will be created in your current directory containing the program executable files `run_mongrail.sh`, `mongrail`, `gendiplo` and example data files (in subfolder examples).

## Compiling the program

You do not need to compile the program if you were able to follow the steps above. The source code of the program (written in C) is found in the [current release](https://github.com/mongrail/mongrail/archive/refs/tags/v1.0.2.tar.gz). The pkg-config and glib-2.0 libraries must be installed prior to compiling. You'll need a C compiler installed. The program requires bcftools and tabix to be installed.

```
tar -xvzf *.tar.gz
cd mongrail*
make all
```

This will create the executable files `mongrail` and `gendiplo` in the current directory. 

# Running the program

## Getting Mongrail up and running on Mac OS X or Unix

The subfolder owl\_big (inside subfolder examples) contains an owl dataset (15 scaffolds with 10 markers each) whereas subfolder owl\_small contains a subset of the bigger owl dataset (2 scaffolds with 10 markers each). To run the smaller owl dataset type:

```
./run_mongrail.sh -A examples/small_owl/BO_phased_small.vcf.gz -B examples/small_owl/SO_phased_small.vcf.gz -i examples/small_owl/hybrids_small.vcf.gz -r 1.5
```

# Input files

The mongrail program requires three input files:

1. *phasedA* file - a Variant Call Format (VCF) file containing the phased data for population A.

2. *phasedB* file - a Variant Call Format (VCF) file containing the phased data for population B.

3. *hybrid* file - a Variant Call Format (VCF) file containing the multi-locus genotype data for hybrids.

Currently the program can handle a maximum of 10 markers per chromosome. If the VCF file contains more than 10 markers per chromosome, the program will choose the first 10 markers. 

# Required options and arguments

The mongrail program requires the following three options and arguments:

| Option | Value    | Description                    |
|--------|----------|--------------------------------|
| \-A    | filename | Population A VCF file (phased) |
| \-B    | filename | Population B VCF file (phased) |
| \-i    | filename | Hybrids VCF file               |

# Command line options

The mongrail program needs you to specify the recombination rate (in cM/Mb) to be considered for each chromosomes. If the recombination rate is same for all chromosomes, use option `-r` followed by the value. If you want to use different rates for different chromosomes, use option `-R` followed by the filename that contains the chromosome name and corresponding recombination rates. For example, each line of the input file should have the following format

`chromID rec_rate`

where `chromID` is the name of the chromosome and `rec_rate` is the corresponding recombination rate (in cM/Mb).

# Interpreting the output files

*output.txt* is a text file that contains the estimated posterior probabilities that each individual (input from the *hybrid* file) belongs to each of the six different genealogical classes. The classes are ordered as follows: a, b, c, d, e, f.

*post_prob.txt* is a text file that gives a detailed description of the estimated posterior probabilities for each individual under every chromosome. 

*output.txt* file is nothing but a summary of *post_prob.txt*. It contains the final posterior probabilities calculated over all chromosomes.
