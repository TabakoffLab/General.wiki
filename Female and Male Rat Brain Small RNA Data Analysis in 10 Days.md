Small RNA-seq data from female BN-Lx and SHR/Ola rat brains was obtained from the core facility. Details are forthcoming. The female small RNA-seq reads are 100 nt in length, in contrast to our extant 50 nt male brain small RNA-seq reads for the same strains. The female data, like the male, was trimmed of adapters using trim galore and aligned to a set of rRNA sequences. Those reads that did not align to rRNA will be retained. 
```bash
for i in *.fq; 
do 
echo go|
awk -v name=$i '{
  print "#!/bin/bash"; 
  print ""; 
  print "module load bio/bowtie2"; print "bowtie2 --very-sensitive -p 24 --mm -x /storage/flink/referernce/rn5/rRNA/ensemblRefGeneRmskNcbiXenoRRNA -U /storage/flink/smallRNA/femalesMales/trimmed/"name" -S /storage/flink/smallRNA/femalesMales/alignToRRNA/"name".sam"}' 
> $i.rRNAScript ; 
done
```
Then 
```bash
for i in *.rRNAScript; 
do 
qsub -q smp $i; 
done
```
The female data should take a few hours to align. 