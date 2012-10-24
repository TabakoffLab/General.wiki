Update Jax Imputed Database SNP Locations
Update Sanger Institute C57BL/6J and DBA/2J SNP locations

Update Mouse Exon and 430 version 2 SNP Masks

    Download sequence information for the UCSC genome browser. It is easiest to download the files that are separated by chromosome
    Download probe sequence information from Affymetrix
    Download and install BLAT
    Align probes to new genome
    Update masks
        Identify probes that hit the genome once and only once (findPerfectMatches.R)
        Use BEDtools to find overlap between SNPs and probes (intersectSNPsAndPerfectMatchedProbes.txt)
        Reformat original PGF file (read in pgf file.txt)
        Eliminate probes from temporary PGF file (Eliminate.Probes.R)
        Create new PS files (Eliminate.Probes.R)
        Create new MPS files (Eliminate.Probes.R, updatingFullTransFile.R, and creating new *.mps file.txt)
        Reformat new PGF file (creating new PGF file.txt)>>
    Normalize Rat Exon Array data using new mask
    Calculate heritability
    Calculate eQTL with genome-wide pvalues
    Calculate eQTL with locus-specific pvalues
    Generate LOD plots

==More Detail==

To get sequence information from UCSC: 

For information, go to [http://hgdownload.cse.ucsc.edu/downloads.html#mouse|Ucsc Mouse Genome]

On phenogen, type:

 rsync -avzP rsync://hgdownload.cse.ucsc.edu/goldenPath/mm10/chromosomes/ .


