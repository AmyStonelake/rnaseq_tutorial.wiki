

# 1. FastQC

You can use FastQC to get a sense of your data quality before alignment:
* http://www.bioinformatics.babraham.ac.uk/projects/fastqc/

Video Tutorial here: 
* http://www.youtube.com/watch?v=bz93ReOv87Y

Try to run FastQC on your fastq files. Go to your RNA_DATA_DIR. Move all the fastq files into a new dir called fastq_dir Then, go to the fastq_dir, load the fastqc module, and run fastqc on all your .fastq.gz files. (The files do not need to be gunzipped for fastqc to work.)

```bash
cd RNA_DATA_DIR
mkdir fastq_dir
mv *.fastq.gz fastq_dir
cd fastq_dir
module load fastqc
fastqc *.fastq.gz

```
scp username@biowulf.nih.gov:/path/to/data/file.html .
### Exercise

Investigate the source/explanation for over-represented sequences:
- HINT: Try BLASTing them.

---
## PRACTICAL EXERCISE 
**Questions**
* How many total sequences are there?
* What is the range (x - y) of read lengths observed?
* What is the most common average sequence quality score?
* What does the Adaptor Content warning tell us?


---
# 2. MultiQC

Learn more about MultiQC here:
* https://multiqc.info

Run MultiQC on your fastqc reports to generate a single summary report across all samples/replicates.

```bash

cd RNA_DATA_DIR/fastq_dir
mkdir /fastqc_data
mv *_fastqc.zip fastqc_data
module load multiqc
multiqc .

```
scp username@biowulf.nih.gov:/path/to/data/file.html .

---