### **Introduction**
This is a follow up on the series of bioinformatics trainings that happen at Uganda Virus Research Institute facilitated by H3ABioNet. This particular one focuses on the main procedure of metagenomics NGS data  analysis. Custom scripts are used but the users should take note that, the required software is available and accessible on respective machines. It may also be necessary to change paths to main directories to fit ones file system. This can always be changed at the top of each script.

### **Getting started**
Create a directory named "MNGS2" in your home directory. This is where the analysis will be carried out. As we go on, we shall be creating sub-directories accordingly to ensure that intermediate outputs can be refered to easily whenever needed for downstream analyses. 
```{r,eval=FALSE,error=FALSE,warning=FALSE,message=FALSE,echo=TRUE}
mkdir MNGS2
```
Make a sub-directory `data` in MNGS2 and create soft(symbolic) links to the real data. 
This is helpful since in case one accidentaly deletes them, we do not lose the original data. 
<!--In addition to avoiding loss of data, the links occupy a small memory, as save some space on disk. -->
```{r,eval=FALSE,error=FALSE,warning=FALSE,message=FALSE,echo=TRUE}
mkdir MNGS2/data
ln -s "/path/to/dataset/*" "$HOME/MNGS2/data"
```
To confirm that the links have been successfully created, list the contents of the folder using the `ls` command. If the data is compressed (i.e .gz files), uncompress them using `gunzip *`

### **Quality control check**
Here we use `fastqc` [@fastqc], it is necessary that we store quality control files for easy reference. In MNGS2, create a sub-directory qcresults, this is where the fastqc results will be stored.
After that, do the quality checks;
```{r,eval=FALSE,error=FALSE,warning=FALSE,message=FALSE,echo=TRUE}
mkdir "$HOME/MNGS2/qcresults"
fastqc "$HOME/MNGS2/data/*" -o "$HOME/MNGS2/qcresults"
```
Once this is done, navigate to `qcresults` and download the ".html" files to local machine and open them in any browser. This report can be used to assess quality distribution, length distribution, GC-content, nucleotide distribution. This informs downstream analysis.

### **Data quality trimming**
We use `trim_galore` for quality and adapter trimming. Depending on the qc results, it would be necessary to change some parameters used here accordingly. This script clips off the first 16 bases of the reads from the 5' end. In addition, it removes bases with phred quality less than 25 on the 3' end of the reads. We need to store quality trimmed reads, as such, in MNGS2 directory, make a sub directory `trimmed`, Trim data using the script `trim.sh`.
```{r,eval=FALSE,error=FALSE,warning=FALSE,message=FALSE,echo=TRUE}
mkdir "$HOME/MNGS2/trimmed"
trim_galore -q 25 --length 75 --dont_gzip --clip_R1 16 --clip_R2 16 --paired sample_R1.fq sample_R2.fq -o trimmed;
```
If all goes well, trimmed reads will be available in trimmed.
Below is the details of trim.sh script, it iteratively trims all fastq files in the `fastqdir` directory. You may consider looking at the trimmed reads using `fastqc` to check the improvement made by `trim_galore`.

### **Read mapping**

#### **Bowtie for reference mapping**
Mapping to reference sequences is done using `bowtie2`. For this training, the references were indexed apriori and are available in the directory (`"$HOME/MNGS2/refs"`). First, make a directory `alignment` which will contain the alignment results. The script `align.sh` aligns reads to each of the reference sequences, converts .sam to .bam files and sorts them, index the sorted files, generates summary of mapped and unmapped reads and ultimately extracts mapped reads.

Before performing the alignment, Bowtie requires that, an index is created for the reference. In the line below, replace ref with the basename of your reference, sample_R1.fq with the forward reads and sample_R2.fq with the reverse read file.

```{r,eval=FALSE,error=FALSE,warning=FALSE,message=FALSE,echo=TRUE}
bowtie2-build -f refs/ref refs/ref
```

```{r,eval=FALSE,error=FALSE,warning=FALSE,message=FALSE,echo=TRUE}
mkdir "$HOME/MNGS2/alignment"
bowtie2 -x refs/ref -1 trimmed/sample_R1.fq -2 trimmed/sample_R2.fq -S alignement/sample.sam 
```
#### **Tanoti for reference mapping**

```{r,eval=FALSE,error=FALSE,warning=FALSE,message=FALSE,echo=TRUE}
mkdir "$HOME/MNGS2/tanoti_alignment"
bowtie2 -x refs/ref -1 trimmed/sample_R1.fq -2 trimmed/sample_R2.fq -S tanoti_alignment/sample.sam 
```
tanoti –r reference.fa –i input1.fq input2.fq -o output.sam –p 1
