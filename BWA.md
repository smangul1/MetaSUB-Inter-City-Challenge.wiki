# Plasmids
```
while read line ; do echo ". /u/local/Modules/default/init/modules.sh">run_${line}.sh; echo "module load bwa" >>run_${line}.sh; echo "module load bowtie2" >>run_${line}.sh; echo "bwa mem -a /u/home/s/serghei/project/microbiome_ref/plasmids/plasmids.fasta ../data/${line}.fastq | samtools view -bS - | samtools view -b -F 4 - >${line}.bam">>run_${line}.sh;done<../samples.txt 

 ~/code/cmd/submit_QSUB_array.sh 8 1
/u/home/s/serghei/scratch/metasub/plasmids
```

# Microsporidia

```
while read line ; do echo ". /u/local/Modules/default/init/modules.sh">run_${line}.sh; echo "module load bwa" >>run_${line}.sh; echo "module load bowtie2" >>run_${line}.sh; echo "bwa mem -a /u/home/s/serghei/project/eupathdb/eupathdbFasta_cat/microsporidia/microsporidia_ConcatContigs.fa ../data/${line}.fastq | samtools view -bS - | samtools view -b -F 4 - >${line}.bam">>run_${line}.sh;done<../samples.txt 

 ~/code/cmd/submit_QSUB_array.sh 16 6
/u/home/s/serghei/scratch/metasub/microsporidia
```

#Plasmo
```

while read line ; do echo ". /u/local/Modules/default/init/modules.sh">run_${line}.sh; echo "module load bwa" >>run_${line}.sh; echo "module load bowtie2" >>run_${line}.sh; echo "bwa mem -a /u/home/s/serghei/project/eupathdb/eupathdbFasta_cat/plasmodium/plasmo_ConcatContigs.fa ../data/${line}.fastq | samtools view -bS - | samtools view -b -F 4 - >${line}.bam">>run_${line}.sh;done<../samples.txt 

```
