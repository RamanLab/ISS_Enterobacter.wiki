# Welcome to the wiki page of the Repo!
***


For this article we mainly have three objectives

1. Analysis of _Enterobacter bugandensis_ genomes

We listed all the Enterobacter bugandensis genomes present in NCBI using Entrez Direct (EDirect)

```bash
esearch -query '"Enterobacter bugandensis"[ORGN] AND (latest[filter] AND all[filter] NOT anomalous[filter])' -db assembly | esummary | xtract -pattern DocumentSummary -def "NA" -element AssemblyAccession > E_bugandensis_accessions.txt
```

Then the genomes (including the outgroup) were downloaded using bit package (https://github.com/AstrobioMike/bit) and then unzip it

```bash
# Download the genomes using bit package
bit-dl-ncbi-assemblies -w E_bugandensis_accessions.txt -j 100 -f fasta
# Unzipping uisng gunzip
gunzip *.gz
```

Further we calculate Average Nucleotide Identity (ANI) to ensure taxonomic identification and relatedness of the genomes using FastANI (https://github.com/ParBLiSS/FastANI)

```bash
# Compiled all the genomes 
realpath *.fa > query_file.txt 
# Running fastANI
fastANi -q GCF_900324475.1.fa --rl /path/to/query_file.txt -o output.txt
```

We used GToTree (https://github.com/AstrobioMike/GToTree) to construct the phylogenetic tree of the _E. bugandensis_ genomes with keeping _Xenorhabdus nematophila_ as an outgroup

```bash
# Compiled all the genomes (including outgroup)
ls *.fa > fasta_files.txt                                                                                                                                                                                
# Running GToTree
GToTree -f fasta_files.txt -H Gammaproteobacteria -t -L Species,Strain -j 100 -o GToTree
```

