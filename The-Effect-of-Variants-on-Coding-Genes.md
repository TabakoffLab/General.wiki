The purpose of this section is to investigate the effect of the snps and small indels we detected via DNA-seq in the SHR and BN-Lx strains. This example will use the RefSeq gene track table from the UCSC browser. 
I used the script refExonBedMaker.py to make a bed file of exons from the RefSeq gff file, then used the bedtools program fastaFromBed to get the reference DNA sequence for each exon. I used the rn5 reference genome and did not get the stranded sequence. The plan is to concatenate the exons for each gene and then reverse complement that sequence, if necessary, before translating to protein. This will facilitate the process of making the snp/indel substitutions. 
 ```bash
python3 refExonBedMaker.py RefSeqRN5.txt RefSeqRN5Exons.bed
fastaFromBed -name -fi /data/helicos/reference/rn5/noRandom/rn5_No_Random.fa -bed RefSeqRN5Exons.bed -fo RefSeqRN5Exons.fa
python3 codingSequenceAssembler.py references/RefSeqRN5Exons.fa test.exons.fa test.prot.fa
```

I do not understand why this works - I thought that the reference file was 1- based, so I adjusted and made the bed file 0-based...


