A really useful tool is the pysam module for python, a wrapper for the Samtools API. You gain the advantage of storing files in .bam format, while being able to extract information from them smoothly. 
```python
#! /usr/bin/python

#    select best alignments from bam file
#
#
#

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