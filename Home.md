Welcome to the fun-git wiki!
Lets talk about GFF_GBK_to_FUNGISON_2.pl

This script takes 

INPUTS:
You need: 
1. A genome sequence in fasta format, e. g. : Organism_genome.fna 
2. A .gff file produced with Augustus 3.4.0  like this:
$pablo augustus --species=specie_name  Organism_genome.fna --gff3=on --stopCodonExcludedFromCDS=off > Organism_genome.gff
3. An antismash GBK file produced like this (Use the .fna and the .gff files) -> check the wrapper somewhere in this repo
$pablo  antismash --taxon fungi --fullhmmer --genefinding-gff3  Organism_genome.gff Organism_genome.fna
USE:
4.  Now just do  (assuming you have a folder with the antismash output named 'Organism_genome'
$pablo perl  GFF_GBK_to_FUNGISON_2.pl Organism_genome.gff ./Organism_genome/Organism_genome.gbk
OUTPUTS:
Organism_genome.faa = amino acid fasta file
Organism_genome.txt= Tabular features file (Rast style)