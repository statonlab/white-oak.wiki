This page contains the analyses and subsequent codes used to generate this version of the genome.

## 1. Hifiasm
Hifiasm is a haplotype-resolved assembler for PacBio HiFi reads. Recently, it also introduced the integration of HiC data to produce primary and alternate assemblies which are expected to have major correct phase blocks in between them.  
Base directory - `/pickett_flora/projects/white_oak/version_3/3.0.0/analyses/1_hifiasm_run1`  
Commands used - 
```bash
/pickett_flora/software/hifiasm-0.15.4/hifiasm -o q_alba_v3.0.0 -t 60 --h1 staton_S1_L001_R1_001.fastq.gz --h2 staton_S1_L001_R2_001.fastq.gz -k 47 white_oak_pacbio_ccs_round1_WITHOUT_cp.fastq.gz white_oak_pacbio_ccs_round2_WITHOUT_cp.fastq.gz

# convert gfa to fasta - primary haplotype
awk '/^S/{print ">"$2;print $3}' q_alba_v3.0.0.hic.hap1.p_ctg.gfa > q_alba_v3.0.0.hic.hap1.p_ctg.fa

# alternative haplotype
awk '/^S/{print ">"$2;print $3}' q_alba_v3.0.0.hic.hap2.p_ctg.gfa > q_alba_v3.0.0.hic.hap2.p_ctg.fa

# rename files primary and alternative haplotype
mv q_alba_v3.0.0.hic.hap1.p_ctg.fa q_alba_v3.0.0.fasta
mv q_alba_v3.0.0.hic.hap2.p_ctg.fa q_alba_v3.0.0_alt_hap.fasta
```
