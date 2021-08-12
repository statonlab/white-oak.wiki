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

## 2. Purge dups primary and alternative haplotype
Although Hifiasm produces haplotype resolved assemblies but some duplication is left in the draft assemblies. To remove those haplotypic duplications, Purge_dups was run on both the assemblies.

### 2a Primary haplotype
Base directory - `/pickett_flora/projects/white_oak/version_3/3.1.0/analyses/1_purge_dups_main`  
Commands used - 
```bash
echo "/pickett_flora/projects/white_oak/version_3/3.0.0/input_files/white_oak_pacbio_ccs_round1_WITHOUT_cp.fastq.gz" > pblist.txt
echo "/pickett_flora/projects/white_oak/version_3/3.0.0/input_files/white_oak_pacbio_ccs_round2_WITHOUT_cp.fastq.gz" >> pblist.txt

spack load minimap2
export PATH=$PATH:/pickett/software/busco/bin

ln -s ../1_hifiasm_run1/q_alba_v3.0.0.fasta .

/pickett_flora/software/purge_dups-1.2.5/scripts/pd_config.py q_alba_v3.0.0.fasta pblist.txt

nohup python /pickett_flora/software/purge_dups-1.2.5/scripts/run_purge_dups.py config.json /pickett_flora/software/purge_dups-1.2.5/bin/ q_alba_v3.0.0 -p bash &
```

### 2b Alternative haplotype
Base directory - `/pickett_flora/projects/white_oak/version_3/3.1.0/analyses/2_purge_dups_alt_hap`  
Commands used - 
```bash
echo "/pickett_flora/projects/white_oak/version_3/3.0.0/input_files/white_oak_pacbio_ccs_round1_WITHOUT_cp.fastq.gz" > pblist.txt
echo "/pickett_flora/projects/white_oak/version_3/3.0.0/input_files/white_oak_pacbio_ccs_round2_WITHOUT_cp.fastq.gz" >> pblist.txt

spack load minimap2
export PATH=$PATH:/pickett/software/busco/bin

ln -s ../../../3.0.0/final_files/q_alba_v3.0.0_alt_hap.fasta .

/pickett_flora/software/purge_dups-1.2.5/scripts/pd_config.py q_alba_v3.0.0_alt_hap.fasta pblist.txt 

nohup python /pickett_flora/software/purge_dups-1.2.5/scripts/run_purge_dups.py config.json /pickett_flora/software/purge_dups-1.2.5/bin/ q_alba_v3.1.0_alt_hap -p bash &
```



