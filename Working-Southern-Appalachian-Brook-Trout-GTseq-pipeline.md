# Reference file
1.  Go to the directory you would like to work in, on the super computer. Locate your reference file or scp it to this directory from your home computer

2.change .txt file of references to .fasta

3.index reference sequences using *BWA*

``
module load BWA/0.7.17-GCCcore-11.3.0 #load BWA to index file
bwa index half_references.fasta #run command
``
Output will yeild several files in the folder\

``
module load Bowtie2/2.4.5-GCC-11.3.0 #load bowtie2 to build reference file
bowtie2-build half_references.fasta refhalf #run command and rename the output file
``
