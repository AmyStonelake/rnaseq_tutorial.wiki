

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

### Exercise

Investigate the source/explanation for over-represented sequences:
- HINT: Try BLASTing them.

---
## PRACTICAL EXERCISE 4

Assignment: Run FASTQC on one of the additional fastq files you downloaded in the previous practical exercise. 

* Hint: Remember that you stored this data in a separate working directory called ‘practice’.

Run FASTQC on the file 'hcc1395_normal_1.fastq.gz' and answer these questions by examining the output.

**Questions**
* How many total sequences are there?
* What is the range (x - y) of read lengths observed?
* What is the most common average sequence quality score?
* What does the Adaptor Content warning tell us?

Solution: When you are ready you can check your approach against the [Solutions](https://github.com/griffithlab/rnaseq_tutorial/wiki/Solutions#practical-exercise-4---data-qc)

---

Run MultiQC on your fastqc reports to generate a single summary report across all samples/replicates.

```bash

cd $RNA_HOME/data
multiqc .

```


---