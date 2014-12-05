**Monday December 1, 2014**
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

**Wednesday, December 3, 2014**
Aligned the samples, including the corresponding male brain samples (3 BNLX, 2 SHRH; one SHRH sample had only a few thousand reads). Several large samples are giving me trouble when attempting to convert from bam to sam - the process quits and I get a cryptic email on the server. Not worth reproducing here. 

Meanwhile, I downloaded Ensembl gene, RefSeq gene and xeno RefSeq gene tables from UCSC, as well as the gap and repeat mask tables. I don't know if I will need the gap table, but the rest will be turned to bed files for annotation. By the way, all UCSC database tables are 0-based. Look it up. 

Finally, I concatenated the reads into two strain distinct files and copied them to the Phenogen server. My plan is to run snoseeker and mirDeep on these. MirDeep in particular was not easy to install without root. Snoseeker is a standalone program that should run on yucca/smp.