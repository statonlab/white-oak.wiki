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

### 2a. Primary haplotype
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

### 2b. Alternative haplotype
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

## 3. Extracting chloroplast genomes from primary and alternate haplotypes
I mapped both the primary and alternate genomes to the chloroplast genome of _Quercus dentata_ and extracted out contigs which mapped completely to the cp genome.

### 3a. Mapping primary haplotype to cp genome
Base directory - `/pickett_flora/projects/white_oak/version_3/3.2.0/analyses/1_map_cp_genome_to_main_purged_alba_genome`  
Commands used -
```bash
# copy quercus dentata genome to this folder
cp ../2_map_cp_genome_to_main_alba_genome/quercus_dentata_cp_genome.fasta .

# soft link purged alba file
ln -s ../5_purge_dups_main/q_alba_v3.0.0/seqs/q_alba_v3.0.0.purged.fa .

# make database
/pickett_flora/software/ncbi-blast-2.11.0+/bin/makeblastdb -in q_alba_v3.0.0.purged.fa -dbtype nucl

# run blast
/pickett_flora/software/ncbi-blast-2.11.0+/bin/blastn -query quercus_dentata_cp_genome.fasta -db q_alba_v3.0.0.purged.fa -out q_alba_3.0.0_purged_vs_cp_blast_results -evalue 0.0001 -outfmt 7

# so after looking at the results, I found that there are 3 contigs in this genome file which aligns completely to the quercus
# dentata cp genome and the length of these 3 contigs adds up to 146,256 bp.

# in next analysis, i will extract out these three contigs names are - h1tg000182l_1, h1tg000127l_1, and h1tg000542l_1
```

### 3b. Extract out cp contigs from primary haplotype
Base directory - `/pickett_flora/projects/white_oak/version_3/3.2.0/analyses/2_extract_cp_conitgs_from_purged_main_genome`  
Commands used - 
```
python extract_seqs.py q_alba_v3.0.0.purged.fa cp_conitgs.txt mapped.fasta unmapped.fasta

mv mapped.fasta q_alba_v3.2.0_cp_conitgs.fasta
mv unmapped.fasta q_alba_v3.2.0.fasta
```

### 3c. Mapping alternate haplotype to cp genome
Base directory - `/pickett_flora/projects/white_oak/version_3/3.2.0/analyses/3_map_cp_genome_to_alt_purged_alba_genome`  
Commands used - 
```
# copy the quercus dentata cp genome
cp ../1_map_cp_genome_to_main_purged_alba_genome/quercus_dentata_cp_genome.fasta .

# soft link purged alt hap alba genome file
ln -s ../../input_files/q_alba_v3.1.0_alt_hap.fasta .

# make database
/pickett_flora/software/ncbi-blast-2.11.0+/bin/makeblastdb -in q_alba_v3.1.0_alt_hap.fasta -dbtype nucl

# run blast
/pickett_flora/software/ncbi-blast-2.11.0+/bin/blastn -query quercus_dentata_cp_genome.fasta -db q_alba_v3.1.0_alt_hap.fasta -out q_alba_v3.1.0_alt_hap_vs_q_dentata_cp_blast_results -evalue 0.0001 -outfmt 7

# After looking at the results, I found that the there are two contigs which map completely to the cp genome and those are h2tg000200l_1 (95,543 bp) and h2tg000126l_1 (59,722 bp). We will remove these two contigs from this file
```

### 3d. Extracting out cp contigs from alternate haplotype
Base directory - `/pickett_flora/projects/white_oak/version_3/3.2.0/analyses/4_extract_cp_contigs_from_purged_alt_hap`  
Commands used - 
```
cp ../2_extract_cp_conitgs_from_purged_main_genome/extract_seqs.py .

ln -s ../../input_files/q_alba_v3.1.0_alt_hap.fasta .

python extract_seqs.py q_alba_v3.1.0_alt_hap.fasta cp_contigs.txt mapped.fasta unmapped.fasta

mv unmapped.fasta q_alba_v3.2.0_alt_hap.fasta
mv mapped.fasta q_alba_v3.2.0_alt_hap_cp_contigs.fasta
```

## 4. Juicer
Juicer takes draft genome assembly and HiC data and annotates loops and contact domains which are further used by 3d-dna for scaffolding. Both the primary and alternate haplotypes are used.

### 4a. Primary haplotype
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/1_juicer_run1`  
Commands used - 
```bash
mkdir references
cd references
ln -s ../../../input_files/q_alba_v3.2.0.fasta .

spack load bwa
bwa index q_alba_v3.2.0.fasta

mkdir restriction_sites
cd restriction_sites
python /pickett_flora/software/juicer/misc/generate_site_positions.py DpnII q_alba_v3.2.0 ../references/q_alba_v3.2.0.fasta
awk 'BEGIN{OFS="\t"}{print $1, $NF}' q_alba_v3.3.0_DpnII.txt > q_alba_v3.3.0_DpnII.chrom.sizes

# run juicer
nohup bash /pickett_flora/software/juicer/scripts/juicer.sh \
	-g q_alba_v3.2.0 \
	-D /pickett_flora/software/juicer/ \
	-t 50 \
	-d /pickett_flora/projects/white_oak/version_3/3.3.0/analyses/1_juicer_run1/ \
	-z ./references/q_alba_v3.2.0.fasta \
	-p ./restriction_sites/q_alba_v3.2.0_DpnII.chrom.sizes \
	-y ./restriction_sites/q_alba_v3.2.0_DpnII.txt &
```

File used as input by 3d-dna - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/1_juicer_run1/aligned/merged_nodups.txt`

### 4b. Alternate haplotype
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/2_juicer_alt_hap_run1`  
Commands used - 
```bash
mkdir references
cd references
ln -s ../../../input_files/q_alba_v3.2.0_alt_hap.fasta .

spack load bwa
bwa index q_alba_v3.2.0_alt_hap.fasta

mkdir restriction_sites
cd restriction_sites
python /pickett_flora/software/juicer/misc/generate_site_positions.py DpnII q_alba_v3.2.0_alt_hap ../references/q_alba_v3.2.0_alt_hap.fasta
awk 'BEGIN{OFS="\t"}{print $1, $NF}' q_alba_v3.2.0_alt_hap_DpnII.txt > q_alba_v3.2.0_alt_hap_DpnII.chrom.size

mkdir fastq
cd fastq
ln -s ../../../../../raw_data/HiC_run2/* .

nohup bash /pickett_flora/software/juicer/scripts/juicer.sh \
	-g q_alba_v3.2.0_alt_hap \
	-D /pickett_flora/software/juicer/ \
	-t 50 \
	-d /pickett_flora/projects/white_oak/version_3/3.3.0/analyses/2_juicer_alt_hap_run1/ \
	-z ./references/q_alba_v3.2.0_alt_hap.fasta \
	-p ./restriction_sites/q_alba_v3.2.0_alt_hap_DpnII.chrom.sizes 
	-y ./restriction_sites/q_alba_v3.2.0_alt_hap_DpnII.txt &
```

File to be used as input by 3d-dna - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/2_juicer_alt_hap_run1/aligned/merged_nodups.txt`


