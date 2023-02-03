# TEST
Welcome to the mongrail wiki!

# Installation

## Mac OS X or Unix

## Compiling the program

# Running the program

## Getting Mongrail up and running on Mac OS X or Unix

# Data file format

The mongrail program requires four input files:

1. *phasedA* file - a Variant Call Format (VCF) file containing the phased data for population A.

2. *phasedB* file - a Variant Call Format (VCF) file containing the phased data for population B.

3. *hybrid* file - a Variant Call Format (VCF) file containing the multi-locus genotype data for hybrids.

4. *chrom* file - a text file containing the name of the chromosomes along with the marker positions (in units of base pairs). Currently the program can handle a maximum of 10 markers per chromosome.

## *chrom* file format

Each line of the input file should have the following format

`chrom_id:position`

where `chrom_id` is the name of the chromosome, `position` is the position of the marker (in bp).

# Command line options

# Recommendations for running Mongrail

## Interpreting the output file

