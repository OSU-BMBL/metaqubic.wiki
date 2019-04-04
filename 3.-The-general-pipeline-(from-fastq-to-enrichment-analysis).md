The general pipeline of MetaQUBIC includes three parts (five codes) to process the raw sample fastq files and results in a functional enriched blocks file contains bicluster information.\
Five more advanced executions can be reached in [4. Advance executions] section in user's preferance.


First, go to the folder where you just unpacked the zip data:
```{r,engine='bash',eval=FALSE}
cd /your/folder/path/metaqubic/ 
```
Here, we put all three folders in the same root folder, so that we can easily use the same relative path in the following example. The three folders are:

&emsp;master - the metaQUBIC package folder.\
&emsp;data - contains input data files like  reference, annotation, fastq, et al. (See Input data preparation)\
&emsp;results - where all output files will be stored.(See Input data preparation)

### 3.1 Part 1 - Gene mapping and catalog construction
<i><b>Description:</i></b>
\
In the first part, the DNA and RNA sequencing data (fastq) of Sample001 are loaded and mapped to the IGC pan_metagenome reference (IGC_ref.fa). We integrated a parallel structure so that 10 mapping processes will be carried on at the same time to save running time. Three files of alignment result files (.sam, .bam, coverage.txt) will be stored in the ./results/align_out/Sample001/ folder, and one sample catalog in the ./results/cat/ folder.
\
<i><b>Input:</i></b>
\
Folder containing fastq files, reference fasta file (IGC_ref.fa)
\
<i><b>Output:</i></b>
\
sam file (Sample001_DNA.sam,Sample001_RNA.sam), bam file (Sample001_DNA.bam, Sample001_RNA.bam), coverage summary (Sample001_DNA.coverage, Sample001_RNA.coverage), sample catalog (Sample001.cat)
\
<i><b>Argument:</i></b>
```{r,engine='bash',eval=FALSE}
./master/runmeta --mapping -s ./meta_data/data/samples/ -ref ./meta_data/data/ref/IGC_ref.fa -o1 ./meta_data/results/align_out/ -o2 ./meta_data/results/cat/
```


### 3.2 Part 2 - hGEM generation and filtering
<b>Part 2.1</b>\
<i><b>hGEM generation (matrix update):</i></b>
\
<i><b>Input:</i></b>
\
sample catalog (Sample001.cat), three hGEM of 735 sample (DNA_735_hGEM.txt, RNA_735_hGEM.txt, RDRPK_735_hGEM.txt)
\
<i><b>Output:</i></b>
\
three updated hGEM (DNA_hGEM.txt, RNA_hGEM.txt, RDRPK_hGEM.txt)
\
<i><b>Argument:</i></b>
```{r,engine='bash',eval=FALSE}
./master/runmeta --CatToMat -i ./meta_data/results/cat/ -m ./meta_data/data/735_hGEM/ -o ./meta_data/results/hGEM/
```
<b>Part 2.2</b>\
<i><b>gene normalization and filtering:</i></b>
\
<i><b>Input:</i></b>
\
three updated hGEM (DNA_hGEM.txt, RNA_hGEM.txt, RDRPK_hGEM.txt)
\
<i><b>Output:</i></b>
\
three filtered hGEM (DNA_hGEM_filt.txt, RNA_hGEM_filt.txt, RDRPK_hGEM_filt.txt), summary file (hGEM_filt.summary)
\
<i><b>Argument:</i></b>
```{r,engine='bash',eval=FALSE}
./master/runmeta --filtering -i ./meta_data/results/hGEM/ -minTPM 1 -NominTPM 2 -o ./meta_data/results/hGEM_filt/
```

### 3.3 Part 3 - Biclustering and enrichment analyses
<b>Part 3.1</b>\
<i><b>Biclustering</i></b>
\
<i><b>Input:</i></b>
\
The filtered RD-RPK hGEM (RDRPK_hGEM_filt.txt)
\
<i><b>Output:</i></b>
\
biclusters (.blocks)
\
<i><b>Argument:</i></b>
```{r,engine='bash',eval=FALSE}
./master/runmeta --biclustering -i ./meta_data/results/hGEM_filt/ -o ./meta_data/results/bic/ --QUBIC -c 1 -f 0.8 -o 100 
```
<b>Part 3.2</b>\
<i><b>functional enrichment:</i></b>
\
<i><b>Input:</i></b>
\
.blocks file, annotation file (KEGG_ann.txt)
\
<i><b>Output:</i></b>
\
enriched blocks file (.blocks), summary file (hGEM_enrichment.summary)
\
<i><b>Argument:</i></b>
```{r,engine='bash',eval=FALSE}
./master/runmeta --enrichment -i ./meta_data/results/bic -g ./meta_data/data/annotation/KEGG_ann.txt -o ./meta_data/results/enrich_out/
```
Note: the conditional annotations have not been provided by the author, thus, we omit the conditional enrichment here. 

***