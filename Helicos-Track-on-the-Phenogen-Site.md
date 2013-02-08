Helicos reads were aligned to the reference genome using the Helisphere aligner, which is more forgiving of indels and incorrect base calls than are BWA and Bowtie. 

For the website, reads were combined across all samples, and the bedtools program genomeCoverageBed was used like this:

```bash
genomeCoverageBed -i All_Reads.bed -g /data/helicos/reference/rn5/noRandom/rn5_No_Random.fa -bg > All_Reads.bedGraph
```
which looks like:

```bash
chr10   81      84      1
chr10   84      107     2
chr10   107     115     1
chr10   233     264     1
```

Some (many!) locations have depth 1, and we would like to report only those features supported by a region of depth 2 or greater. To get this, you have to do something to get abutting regions to count as overlaps. 

```bash
awk '{if ($4>1) print }' Helicos_All_Samples_sorted.bedGraph > Helicos_All_Samples_ge2.bedGraph
awk '{print $1"\t"$2-1"\t"$3+1"\t"$4}' Helicos_All_Samples_ge2.bedGraph | intersectBed -a Helicos_All_Samples_sorted.bedGraph -b stdin -wa > Helicos_All_Samples_ge2Features.bedGraph
```

Eh, that's it I guess. 

