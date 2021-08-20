## 1. RepeatModeler
RepeatModeler is a de novo transposable element (TE) family identification and modeling package. Output file of this program is used by RepeatMasker to mask the repeat families.
### 1a. Hap A
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/15_repeat_modeler_hapA`  
Commands used - 
```
/pickett_flora/software/RepeatModeler-2.0.2a/BuildDatabase -name q_alba_hapA -engine ncbi q_alba_v3.3.0_hapA.fasta

conda activate perl-devel-size

nohup /pickett_flora/software/RepeatModeler-2.0.2a/RepeatModeler -database q_alba_hapA -pa 10 >& run_1.out &

# Thank God! this run finished successfully, let's change the name of a file to make it more descriptive.

mv consensi.fa.classified q_alba_v3.3.0_hapA_repeat_families.fa.classified
```
### 1b. Hap B
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/16_repeat_modeler_hapB`  
Commands used - 
```
/pickett_flora/software/RepeatModeler-2.0.2a/BuildDatabase -name q_alba_hapB -engine ncbi q_alba_v3.3.0_hapB.fasta

conda activate perl-devel-size

nohup /pickett_flora/software/RepeatModeler-2.0.2a/RepeatModeler -database q_alba_hapB -pa 20 >& run_1.out &

mv consensi.fa.classified q_alba_v3.3.0_hapB_repeat_families.fa.classified
```
## 2. RepeatMasker
RepeatMasker is a program that screens DNA sequences for interspersed repeats and low complexity DNA sequences. We will soft mask our haplotypes which means the repeat families will be lower cased in the genome. Hard mask means repeat families will be masked with Ns.
### 2a. Hap A
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/17_repeat_masker_hapA`  
Commands used - 
```
ln -s ../15_repeat_modeler_hapA/RM_3666420.FriJul231520412021/q_alba_v3.3.0_repeat_families.fa .

ln -s ../../final_files/q_alba_v3.3.0_hapA.fasta .

nohup /pickett_flora/software/RepeatMasker-4.1.2-p1/RepeatMasker \
	-lib q_alba_v3.3.0_hapA_repeat_families.fa.classified \
	-pa 10 \
	-nolow \
	-xsmall \
	-gff q_alba_v3.3.0_hapA.fasta \
	-dir /pickett_flora/projects/white_oak/version_3/3.3.0/analyses/17_repeat_masker_hapA/ &

mv q_alba_v3.3.0_hapA.fasta.masked q_alba_v3.3.0_hapA_soft_masked.fasta

# process repeats
ProcessRepeats -species eudicotyledons q_alba_v3.3.0_hapA.fasta.cat.gz
```
### 2b. Hap B
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/19_repeat_masker_hapB`  
Commands used - 
```
ln -s ../16_repeat_modeler_hapB/RM_1205749.SatJul241726362021/q_alba_v3.3.0_hapB_repeat_families.fa .

ln -s ../../final_files/q_alba_v3.3.0_hapB.fasta .

nohup RepeatMasker -lib q_alba_v3.3.0_hapB_repeat_families.fa \
	-pa 10 \
	-nolow \
	-xsmall \
	-gff q_alba_v3.3.0_hapB.fasta \
	-dir /pickett_flora/projects/white_oak/version_3/3.3.0/analyses/19_repeat_masker_hapB/ &

mv q_alba_v3.3.0_hapB.fasta.masked q_alba_v3.3.0_hapB_soft_masked.fasta

# process repeats
ProcessRepeats -species eudicotyledons q_alba_v3.3.0_hapB.fasta.cat.gz
```
## 3. BRAKER2
BRAKER2 is an extension of BRAKER1 which allows for fully automated training of the gene prediction tools GeneMark-EX and AUGUSTUS from RNA-Seq and/or protein homology information, and that integrates the extrinsic evidence from RNA-Seq and protein homology information into the prediction.  
### 3a. Map Tree 46 (MM1) RNA seq to soft masked genome (Hap A)
Base directory - `/pickett_flora/projects/white_oak/version_3/3.3.0/analyses/26_braker_hapA_run1/1_STAR_mapping_RNA_seq`  
### (i) Generate genome index
Commands used - 
```
/pickett_flora/software/STAR-2.7.9a/bin/Linux_x86_64/STAR \
	--runMode genomeGenerate \
	--genomeDir . \
	--genomeSAindexNbases 13 \
	--genomeFastaFiles q_alba_v3.3.0_hapA_soft_masked.fasta \
	--runThreadN 20
```
### (ii) Map RNA seq data
Commands used - 
```
# soft link round 1 RNA seq data
for i in /pickett_flora/projects/white_oak/raw_data/RNAseq/novogene/samples/w*/*gz; do ln -s $i; done

# soft link round 2 RNA seq data
ln -s /pickett_flora/projects/white_oak/raw_data/RNAseq/novogene/samples/round_2/*gz .

# map rna seq files to the genome using STAR
bash mapping.sh

# merge all separate bam files
spack load samtools@1.9
samtools merge -@ 20 q_alba_v3.3.0_hapA_RNA_seq.bam *bam
```
Scripts used - `mapping.sh`
```
for i in ./*fq.gz
do
	samplename=$(basename $i | sed 's/.fq.gz//')
	echo $samplename
	/pickett_flora/software/STAR-2.7.9a/bin/Linux_x86_64/STAR \
	--genomeDir ../1_STAR_index \
	--readFilesIn $i \
	--readFilesCommand gunzip -c \
	--outFileNamePrefix $samplename \
	--outSAMtype BAM SortedByCoordinate \
	--runThreadN 20
done
```




