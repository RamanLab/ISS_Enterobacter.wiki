# Welcome to the wiki page of the Repo!
***


For this article we mainly have three objectives

1. Analysis of _Enterobacter bugandensis_ genomes

We listed all the Enterobacter bugandensis genomes present in NCBI using Entrez Direct (EDirect)

`esearch -query '"Enterobacter bugandensis"[ORGN] AND (latest[filter] AND all[filter] NOT anomalous[filter])' -db assembly | esummary | xtract -pattern DocumentSummary -def "NA" -element AssemblyAccession > E_bugandensis_accessions.txt`

Then the genomes were downloaded using bit package (https://github.com/AstrobioMike/bit)

`bit-dl-ncbi-assemblies -w E_bugandensis_accessions.txt -j 100 -f fasta`


