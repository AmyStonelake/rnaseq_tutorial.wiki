1-vi. Pre-Alignment QC

You can use FastQC to get a sense of your data quality before alignment:

http://www.bioinformatics.babraham.ac.uk/projects/fastqc/
Video Tutorial here:

http://www.youtube.com/watch?v=bz93ReOv87Y
Try to run FastQC on your fastq files:

cd $RNA_HOME/data
fastqc *.fastq.gz
Then, go to the following url in your browser:

http://YOUR_DNS_NAME/workspace/rnaseq/data/
Note, you must replace YOUR_DNS_NAME with your own amazon instance DNS (e.g., ec2-54-187-159-113.us-west-2.compute.amazonaws.com))
Click on any of the *_fastqc.html files to view the FastQC report
Exercise

Investigate the source/explanation for over-represented sequences:

HINT: Try BLASTing them.