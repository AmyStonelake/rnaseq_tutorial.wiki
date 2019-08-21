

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
Now transfer the file from Biowulf to your machine (laptop). Be sure to open a new terminal window for this command, or log out of Biowulf first.
```bash
scp username@biowulf.nih.gov:/path/to/data/file.html .
```
The dot "." means "here" so you are using scp to move a file from your dir on Biowulf to "here" (your local machine).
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
Now move the file from Biowulf to your local machine using WinSCP if your are on Windows PC or the scp command you used before if your are on MacOS.
```bash
scp username@biowulf.nih.gov:/path/to/data/file.html .
```
---