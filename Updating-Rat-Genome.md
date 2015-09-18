#Steps needed to update rat genome including all files used on PhenoGen

1. Update Rat STAR Consortium SNP Locations
1. Update Rat Exon SNP Masks
  1. Download sequence information for the UCSC genome browser.  It is easiest to download the files that are separated by chromosome  
  1. Download probe sequence information from Affymetrix  
  1. Download and install BLAT  
  1. Align probes to new genome
  1. Update masks
    1. Identify probes that hit the genome once and only once (findPerfectMatches.R)
    1. Use BEDtools to find overlap between SNPs and probes (intersectSNPsAndPerfectMatchedProbes.txt)
    1. Reformat original PGF file (read in pgf file.txt)
    1. Eliminate probes from temporary PGF file (Eliminate.Probes.R)
    1. Create new PS files (Eliminate.Probes.R)
    1. Create new MPS files (Eliminate.Probes.R, updatingFullTransFile.R, and creating new *.mps file.txt)
    1. Reformat new PGF file (creating new PGF file.txt)

1. Normalize Rat Exon Array data using new mask (coreTrans, fullPS, fullTrans, and allTrans)
  1. Run APT command to generate DABG values and RMA values (APT normalization.Step1.txt)
  1. Apply batch effects adjustment (batchAdjustment.Step2.R and ComBat.R)
  1. Generate files for PhenoGen including heritability (heritabilityAndResourceFiles.Step3.R)
1. Calculate eQTL with genome-wide pvalues (coreTrans and fullPS)
  1. Generate input files for QTLReaper (eQTLanalysis.ratExon.R)
  1. Run QTLReaper to calculate maximum LOD scores and permutation p-values (eQTLanalysis.ratExon.R and qtlReaper.rn5.py and qtlReaper.BAT.rn5.py)
  1. Generate input files for calculating confidence intervals in QTLReaper (eQTLanalysis.ratExon.R)
  1. Run QTLReaper to calculate bootstrap confidence intervals for eQTL with p>=0.10 (eQTLanalysis.ratExon.R and bootConf.qtlReaper.rn5.py and bootConf.qtlReaper.BAT.rn5.py and bootConf2.qtlReaper.rn5.py and bootConf2.qtlReaper.BAT.rn5.py)  **need to consolidate python programs in the future
  1. Merge all results into a file with appropriate format for PhenoGen (eQTLanalysis.ratExon.R)

1. Calculate eQTL with locus-specific pvalues - not done yet for rn5
1. Generate LOD plots - not done yet for rn5

[[Rn5 Executing the Above Steps]]  

[[Rn6 Executing the Above Steps]]  