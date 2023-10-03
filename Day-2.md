### Taxonomic classification and profiling

activate conda environment and go to mapping folder
```
conda activate day1

cd ~/course/wdir/mapping
```

We can now explore the alignment files with samtools. Remember you can use the view function in explore the bam/sam file. try to specify the -h and -H options. Notice that samtools log commands at the bottom of the -H (print header only) option. Also, explore a bit the bam file format, and see if you can recognize any of the information in there? You can also try out the -c option which counts the number of alignments in your bamfile.

```
samtools view PRI-TJPGK-CATN-96-98.bam | head -40
```

We can now parse all our alignments for each read to a taxonomic classifier in this case we use [ngsLCA](https://github.com/miwipe/ngsLCA). But before this can be done ngsLCA assumes that the bam/sam files are sorted by readID. This can be done with the samtools suite more specifically the samtools sort command with the option -n.

```
samtools sort -n PRI-TJPGK-CATN-96-98.bam -@ 5 > PRI-TJPGK-CATN-96-98.sort.bam
```


### ngsLCA a naive least common ancestor algorithm

The ngsLCA (next generation sequence Lowest Common Ancestor algorithm) toolkit includes two modules, ngsLCA main program and ngsLCA R package. The ngsLCA main program provides a fast and flexible taxonomic classification of DNA reads aligned to reference databases containing multiple organisms. The classification builds upon the NCBI taxonomy and performs a naïve lowest common ancestor assignment for reads with multiple alignments against different references. The command line tool outputs a text file in "lca" format. Normally we would download the NCBI taxonomy dump files simultaneously with the databases e.g. RefSeq https://www.ncbi.nlm.nih.gov/refseq/ and nt to ensure overlap between versions. You can explore this after the course through guide https://github.com/miwipe/ngsLCA. In this tutorial we will use a subset of this database combined with a subset of microbial genomes from GTDB https://gtdb.ecogenomic.org/ that has been made compatible with the ncbi taxonomy. It is possible to use a set of custom reference genomes, but one needs to ensure that the accession number in the fasta header of the reference is linking to a taxid and so forth. and that all confines to the NCBI taxonomy format.

```
conda activate day2
```

Now let's call on ngsLCA
```
ngsLCA
```
this should results in ngsLCA print the version number and the command with options. Like:

-> ngslca version: 0.9 (htslib: 1.17) build(May 18 2023 23:42:00)
-> ./ngsLCA -names -nodes -acc2tax [-editdist[min/max] -simscore[low/high] -minmapq -discard] -bam

OBS., Please note that the similarity can be set as an edit distance [-editdist[min/max]], i.e., number of mismatches between the read to reference genome, or as a similarity distance [-simscore[low/high]], i.e., percentage of mismatches between the read to reference genome. Edit distance can be a number between 0-10, while the similarity score is a number between 0-1.

Please discuss in your group what could be a good set of options and note down why you have chosen these. Hint: the mapping quality of the

The ngsLCA algorithm has been implemented and is now continued inside another program we call metaDMG, so lets go to the environment 

```
conda activate metaDMG
metaDMG-cpp lca
```

Now this should print near to identical command options as the ngsLCA command. If this works let's set metaDMG lca to run. 

```
metaDMG-cpp lca -bam PRI-TJPGK-CATN-96-98.sort.bam -names ~/course/data/shared/mapping/taxonomy/names.dmp -nodes ~/course/data/shared/mapping/taxonomy/nodes.dmp -acc2tax ~/course/data/shared/mapping/taxonomy/acc2taxid.map.gz -weighttype 1 -fix_ncbi 0 -out PRI-TJPGK-CATN-96-98
```

Now make a list sorted by time and reversed to print the list of latest files created in the bottom. 

```
ls -ltrh
```

If ngsCLA has finished its run you will have a .lca and .log (and .bin which is a binary look up file) the two first files are the per-read taxonomic classification and the log which outputs error messages if any. The PRI-TJPGK-CATN-96-98.bdamage.gz and the PRI-TJPGK-CATN-96-98.stat are files created for the DNA damage estimation, and are not part of the ngsLCA output, but are generated during the metaDMG implementation of ngsLCA as we were going through the bam file anyways. 
So let's look at the log first.

```
more PRI-TJPGK-CATN-96-98.log 
```
If there were issues with finding accession numbers, from the reference genomes, that would be printed as an error here. And the read and its alignments will be ignored. 

Now lets have a look at your taxonomic profile for the sample, but zcat'ing the lca output. 

```
zcat PRI-TJPGK-CATN-96-98.lca.gz | head -40
```

This output contains per-read classification and each line is a unique read with its own classification. You can have a look at the .lca file format [here](https://github.com/miwipe/ngsLCA#the-output-file-lca-format). Now this is simple text manipulation that will allow you to parse the profile and to further plot this in R or however you usually visualize your data.

Try cutting out the species names
```
zcat PRI-TJPGK-CATN-96-98.lca.gz | cut -f 14 -d: | head -40
```

Try cutting out the taxonomic names of lowest taxonomic level each read has been classified to, sort them and count how many reads was classified to each.
```
zcat PRI-TJPGK-CATN-96-98.lca.gz | cut -f 14 -d: | sort | uniq -c
```

Do you know any of these? Let's check the rose family "Rosaceae". 

```
zcat PRI-TJPGK-CATN-96-98.lca.gz | grep 'Rosaceae' | head -10
```
Note, that the reads here are classified at different taxonomic levels.
We can also grep out the Ursidae family.

```
zcat PRI-TJPGK-CATN-96-98.lca.gz | grep 'Ursidae' | cut -f 14 -d: | sort | uniq -c

```

Do you know this family? If not perhaps try and google it? You can also use other resources like [gbif.org](gbif.org). 

Now we don't know if all these ha

### Data wrangling

At this point the data analysis moves more and more towards data wrangling (handling) in R.

The ngsLCA R package provides functionality for processing "lca" files and illustrating the taxonomic profiles. It supplies R functions for quick transformation of the "lca" files to tables in different formats after filtering, e.g., a regular tab-separated table and MEGAN compatible formats, for de-contamination if laboratory controls have been sequenced and are provided, and for splitting taxa into different kingdoms (or user-defined taxonomic groups) and taxonomic ranks. Functions are also provided for outputting heatmaps, barplots and stratplots as well as NMDS and rarefaction analysis for a quick overview of the dataset.


Therefore activate your R conda environment

conda activate r

and open the r prompt by typing and hitting enter
```
R
```

And now, load the ngsLCA library and define your working directory and name of this particular run (could be run01):

```
library(ngsLCA)
working_directory="./" #change it to the path of your lca files folder.
run_name="run01"
```

To generate a complete taxa profile by combining all input lca files (this step is required for running all other functions). It will generate a tab-separated text file (“complete_profile.txt”) into the folder named after “run_name” in the working directory, in which the first 3 columns are NCBI taxaID, taxaname, and taxa rank. Each of the following columns shows the reads abundance of an input .lca file. You can type `?ngsLCA_profile` to enter the help page for ngsLCA_profile to access an example sample metadata file.

```
ngsLCA_profile(path=working_directory,
               run=run_name,
               metadata="Desktop/project_files/sample_metadata.txt") #change it to the full path of your sample metadata.
```