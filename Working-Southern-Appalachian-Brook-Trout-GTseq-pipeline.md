# Reference file
*Go to the directory you would like to work in, on the super computer. Locate your reference file or scp it to this directory from your home computer
*change .txt file of references to .fasta
*index reference sequences using *BWA*

``
module load BWA/0.7.17-GCCcore-11.3.0
bwa index half_references.fasta
``
Output will yeild several files in the folder
