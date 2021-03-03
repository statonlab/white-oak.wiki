## Quality check on white oak HiC data
Following commands were used for this analysis -
```
# soft link HiC data and draft genome file
ln -s ../../raw_data/HiC/Debolt/* .
ln -s ../7_remove_cp_from_purged_20210205/WO_passes4_kmer47_purged_removed_cp.fa .

# load packages
spack load bwa
spack load samblaster

# index genome
bwa index WO_passes4_kmer47_purged_removed_cp.fa

# run command (from phase genomics website)
bwa mem -5SP -t 20 WO_passes4_kmer47_purged_removed_cp.fa WhiteOak_S1_L001_R1_001.fastq.gz WhiteOak_S1_L001_R2_001.fastq.gz | samblaster | samtools view -S -h -b -F 2316 > White_oak_HiC_aligned_draft_genome.bam

# activate env
conda activate hic_qc

# run hic_qc script
python /home/bkapoor/hic_qc/hic_qc.py -b White_oak_HiC_aligned_draft_genome.bam -r -o white_oak_hic_results_qc
```