A really useful tool is the pysam module for python, a wrapper for the Samtools API. You gain the advantage of storing files in .bam format, while being able to extract information from them smoothly. 
```python
#! /usr/bin/python

# Extract records for properly aligned reads from bowtie2-generated paired-end read file
# where proper alignment means the pairs aligned to opposite strands, in the 
# proper orientation, and within the range specified when calling the aligner. 
# That value was 2000 nt for our DNA-seq alignments, even though the fragments were targeted
# to be 300 nt in length. 

import sys, re
from pysam import *

if len(sys.argv) < 2:
  print
  print("USAGE: bestFromBam.py in_file.bam out_file.bam")
  sys.exit(1)

fin = Samfile(sys.argv[1], 'rb')
fout = Samfile(sys.argv[2], 'w', template=fin)
#fout = open(sys.argv[2], 'w')
for read in fin:
  if read.is_proper_pair:
    fout.write(read)
fin.close()
fout.close()
```
Apparently the pysam package does not work for Python 3. Here we use the script in a pipe to extract the lengths of the inserts.

```bash
python samwriter.py BNLX.bowtie2.sorted.bam.bam - | awk '{if ($9<0) print (-$9)-80; else print $9-80}' > BNLX_insert_sizes.txt
```




