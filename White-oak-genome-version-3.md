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

### 2b. Alternate haplotype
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

## 5. 3d-dna
3d-dna is a custom computational pipeline to correct misassemblies, anchor, order and orient fragments of DNA based on Hi-C data.

### 5a. Primary haplotype
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/3_3d_dna_run2`  
Commands used - 
```
ln -s ../../input_files/q_alba_v3.2.0.fasta .

ln -s ../1_juicer_run1/aligned/merged_nodups.txt .

spack load parallel
nohup bash /pickett_flora/software/3d-dna/run-asm-pipeline.sh --editor-repeat-coverage 8 --editor-coarse-resolution 50000 --editor-coarse-region 250000 q_alba_v3.2.0.fasta merged_nodups.txt &

# We got the white oak primary genome. Yayyyyy!!! Now, let's extract just the 12 pseudo-chromosomes and see how much of the 
# genome is in those 12 molecules. Also, we will run busco on 12 molecules to see how many genes are there!!!!!
python extract_seqs.py q_alba_v3.3.0.fasta chromosome_names.txt q_alba_v3.3.0_chromosomes.fasta unmapped.fasta

# Oh my God!!! I can't believe this number - 99.19% of the genome is in those 12 big molecules! I think that's the best I have 
# ever seen! I wanna run busco so badly on both of these files!!!!
```

### 5b. Alternate haplotype
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/7_3d_dna_alt_hap_run1`  
Commands used - 
```
spack load parallel

/pickett_flora/software/3d-dna/run-asm-pipeline.sh --editor-repeat-coverage 8 --editor-coarse-resolution 50000 --editor-coarse-region 250000 q_alba_v3.2.0_alt_hap.fasta merged_nodups.txt

mv q_alba_v3.2.0_alt_hap.FINAL.fasta q_alba_v3.3.0_alt_hap.fasta 
mv q_alba_v3.2.0_alt_hap.FINAL.stats q_alba_v3.3.0_alt_hap.stats
```

## 6. BUSCO scores
### 6a. Hap A (Primary)
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/4_busco_hapA`  
Commands used - 
```bash
conda activate busco
busco -i q_alba_v3.3.0.fasta -m genome -l embryophyta -o results -c 20
```
Results - 
```
# BUSCO version is: 5.0.0 
# The lineage dataset is: embryophyta_odb10 (Creation date: 2020-09-10, number of species: 50, number of BUSCOs: 1614)
# Summarized benchmarking in BUSCO notation for file /pickett_flora/projects/white_oak/version_3/3.3.0/analyses/4_busco/q_alba_v3.3.0.fasta
# BUSCO was run in mode: genome
# Gene predictor used: metaeuk

	***** Results: *****

	C:97.1%[S:93.2%,D:3.9%],F:1.1%,M:1.8%,n:1614	   
	1568	Complete BUSCOs (C)			   
	1505	Complete and single-copy BUSCOs (S)	   
	63	Complete and duplicated BUSCOs (D)	   
	17	Fragmented BUSCOs (F)			   
	29	Missing BUSCOs (M)			   
	1614	Total BUSCO groups searched
```

### 6b. Hap B (Alternate)
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/8_busco_alt_hap_chromosomes`  
Commands used - 
```
conda activate busco
nohup busco -i q_alba_v3.3.0_alt_hap.fasta -l embryophyta -m genome -o results -c 40 &
```
Results - 
```
# BUSCO version is: 5.0.0 
# The lineage dataset is: embryophyta_odb10 (Creation date: 2020-09-10, number of species: 50, number of BUSCOs: 1614)
# Summarized benchmarking in BUSCO notation for file /pickett_flora/projects/white_oak/version_3/3.3.0/analyses/8_busco_alt_hap_chromosomes/q_alba_v3.3.0_alt_hap.fasta
# BUSCO was run in mode: genome
# Gene predictor used: metaeuk

	***** Results: *****

	C:98.8%[S:94.1%,D:4.7%],F:0.7%,M:0.5%,n:1614	   
	1595	Complete BUSCOs (C)			   
	1519	Complete and single-copy BUSCOs (S)	   
	76	Complete and duplicated BUSCOs (D)	   
	11	Fragmented BUSCOs (F)			   
	8	Missing BUSCOs (M)			   
	1614	Total BUSCO groups searched
```


