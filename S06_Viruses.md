# Virsorter 

```bash
#!/usr/bin/env bash
#SBATCH --job-name=virsorter2
#SBATCH --partition long
#SBATCH --mem 100G
#SBATCH --cpus-per-task 12
#SBATCH -o %x-%j.out 
#SBATCH -e %x-%j.err
#SBATCH --mail-user coralie.rousseau@sb-roscoff.fr
#SBATCH --mail-type ALL

module load virsorter/2.2.4

virsorter setup -d /shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/08_VIRSORTER/db3 -j 12

virsorter run all -w /shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/08_VIRSORTER_3/ -i  /shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_A
NVIO/02_FASTA/contigs_reformat.fasta -d /shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/08_VIRSORTER/db3 -j 12 --latency-wait 1200
```

# HMMs

## create hmm collection for anvi'o


```bash
#!/usr/bin/env bash
gzip RDRP_vogdb_v233.hmm
mv RDRP_vogdb_v233.hmm.gz genes.hmm.gz
zcat genes.hmm.gz| grep "NAME" | sed "s/NAME  //g" > name_gene.txt
for i in `cat name_gene.txt`; do echo $i homemade myself; done | sed "s/ /\t/g" > genes2.txt #then add header: gene    accession       hmmsource
rm genes.txt
mv genes2.txt genes.txt
rm name_gene.txt
```


## Run hmm and get protein and sequence files 
on interactif, doesn't work on sbatch on ABIMS
```bash
#!/usr/bin/env bash
module load anvio

contigs=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/03_CONTIGS/coassembly-contigs.db
hmm=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/13_VIRUSES/02_HMM/01_HMM_ALL_VIRUSES/01_HMM_COLLECTION

anvi-run-hmms -c ${contigs} -H ${hmm}/RDRP/ -T 20
anvi-run-hmms -c ${contigs} -H ${hmm}/portal/ -T 20
anvi-run-hmms -c ${contigs} -H ${hmm}/capsid/ -T 20
anvi-run-hmms -c ${contigs} -H ${hmm}/teminase/ -T 20
anvi-run-hmms -c ${contigs} -H ${hmm}/DNApol/ -T 20


anvi-get-sequences-for-hmm-hits -c ${contigs} --get-aa-sequences --hmm-sources RDRP -o RDRP_genes.faa
anvi-get-sequences-for-hmm-hits -c ${contigs} --get-aa-sequences --hmm-sources portal -o portal_genes.faa
anvi-get-sequences-for-hmm-hits -c ${contigs} --get-aa-sequences --hmm-sources capsid -o capsid_genes.faa
anvi-get-sequences-for-hmm-hits -c ${contigs} --get-aa-sequences --hmm-sources teminase -o teminase_genes.faa
anvi-get-sequences-for-hmm-hits -c ${contigs} --get-aa-sequences --hmm-sources dna_pol -o dna_pol_genes.faa


anvi-get-sequences-for-hmm-hits -c ${contigs} --hmm-sources RDRP -o RDRP_genes.fa
anvi-get-sequences-for-hmm-hits -c ${contigs} --hmm-sources portal -o portal_genes.fa
anvi-get-sequences-for-hmm-hits -c ${contigs} --hmm-sources capsid -o capsid_genes.fa
anvi-get-sequences-for-hmm-hits -c ${contigs} --hmm-sources teminase -o teminase_genes.fa
anvi-get-sequences-for-hmm-hits -c ${contigs} --hmm-sources dna_pol -o dna_pol_genes.fa
```

# Acsess the quality for both analysis

```bash
#!/usr/bin/env bash
srun --pty bash
module load seqkit
seqkit grep -f ../13_VIRUSES/03_INTERSECTION_VIRSORTER_HMM/header_names_all.csv coassembly-contigs-prefix-formatted-only.fa > ../13_VIRUSES/03_INTERSECTION_VIRSORTER_HMM/all_viral_sequences_from_hmm_virsorter.fa
```

checkV 

```bash
#!/usr/bin/env bash
#SBATCH --job-name=checkv
#SBATCH --partition long
#SBATCH --mem 40G
#SBATCH --cpus-per-task 16
#SBATCH -o %x-%j.out 
#SBATCH --mail-user coralie.rousseau@sb-roscoff.fr
#SBATCH --mail-type ALL

module load checkv/0.8.1

fa=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/13_VIRUSES/03_INTERSECTION_VIRSORTER_HMM/all_viral_sequences_from_hmm_virsorter.fa
output=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/13_VIRUSES/02_HMM/03_INTERSECTION_VIRSORTER_HMM
db=/shared/projects/seabioz/tmp/checkV_db/checkv-db-v1.5/

checkv end_to_end ${fa} ${output} -t 16 -d ${db}
```

# Get taxonomy on high quality

## Get db
```bash
#!/usr/bin/env bash
#https://ftp.ncbi.nlm.nih.gov/refseq/release/viral/
srun gunzip viral.1.genomic.gbff
srun gunzip viral.1.1.genomic.fna
```

```bash
#!/bin/bash

FILE="viral.1.genomic.gbff"

awk '
/^VERSION/ {acc=$2}

/^  ORGANISM/ {
    tax = ""          # réinitialise la taxonomie
    in_taxonomy=1     # on est dans le bloc taxonomie
    next
}

in_taxonomy {
    if ($1 ~ /^REFERENCE/ || $1 ~ /^LOCUS/ || $1 ~ /^FEATURES/ || $1 ~ /^COMMENT/) {
        in_taxonomy=0
        gsub(/;|\.$/,"",tax)      # enlève les points-virgules et le point final
        gsub(/^\s+|\s+$/,"",tax)  # supprime espaces début/fin
        print acc "\t" tax
    } else {
        gsub(/^\s+/,"",$0)
        tax = tax " " $0
    }
}

END {
    if (in_taxonomy) {
        gsub(/;|\.$/,"",tax)
        gsub(/^\s+|\s+$/,"",tax)
        print acc "\t" tax
    }
}
' "$FILE" > refseq_viral_genome_taxonomy.tsv
```

## Taxonomic assignation

```bash
#!/usr/bin/env bash
srun --pty $bash
module load seqkit
seqkit grep -f ../13_VIRUSES/03_INTERSECTION_VIRSORTER_HMM/header_names_high_quality.csv coassembly-contigs-prefix-formatted-only.fa > ../13_VIRUSES/03_INTERSECTION_VIRSORTER_HMM/high_quality_viral_sequences_from_hmm_virsorter.fa 
```


```bash
#!/usr/bin/env bash
#SBATCH --job-name=blast
#SBATCH --partition fast
#SBATCH --mem 1G
#SBATCH --cpus-per-task 1 
#SBATCH -o %x-%j.out 
#SBATCH -e %x-%j.err
#SBATCH --mail-user coralie.rousseau@sb-roscoff.fr
#SBATCH --mail-type ALL

module load blast/2.9.0  

fasta=/shared/projects/seabioz/databases/ncbi_refseq_viruses_release_202601029/refseq_viral_genome
output_db=/shared/projects/seabioz/databases/ncbi_refseq_viruses_release_202601029
query=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/13_VIRUSES/03_INTERSECTION_VIRSORTER_HMM/04_high_quality_viral_sequences_from_hmm_virsorte
r.fa
output=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/13_VIRUSES/03_INTERSECTION_VIRSORTER_HMM/

makeblastdb -dbtype nucl -in ${fasta} -out ${output_db}/refseq_viral_genome

blastn -task blastn -query ${query} -db ${fasta} -max_target_seqs 1 -evalue 1e-50 -outfmt 6 -out ${output}/05_assignation_taxonomic_high_quality.tsv 
```


## Get coverage

```bash
#!/usr/bin/env bash
#SBATCH --job-name=bowtie
#SBATCH --partition fast
#SBATCH --mem 3G
#SBATCH --cpus-per-task 1
#SBATCH -o %x-%j.out 
#SBATCH -e %x-%j.err
#SBATCH --mail-user coralie.rousseau@sb-roscoff.fr
#SBATCH --mail-type ALL
#SBATCH --array=3-16

module load bowtie2 
module load samtools
module load bwa


name=$1

dir=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/13_VIRUSES/03_INTERSECTION_VIRSORTER_HMM/
virus=${dir}/04_high_quality_viral_sequences_from_hmm_virsorter.fa
ref=${dir}/viral_index
R1=$(ls /shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2_HOST_REMOVED/*_host_removed_R1.fastq.gz | awk  "NR==$SLURM_ARRAY_TASK_ID") 
R2=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2_HOST_REMOVED/$(basename ${R1%_R1.fastq.gz})_R2.fastq.gz


bowtie2-build ${virus} ${dir}/viral_index

bowtie2 -x ${ref} -1 ${R1} -2 ${R2} -p ${SLURM_CPUS_PER_TASK} | samtools view -b -F 4 -q 30 | samtools sort -n -m 5G -@ ${SLURM_CPUS_PER_TASK} -o ${dir}/viral_$(bas
ename ${R1%_host_removed_R1.fastq.gz}).bam 

samtools sort -@ ${SLURM_CPUS_PER_TASK} -m 5G -o ${dir}/bam/viral_$(basename ${R1%_host_removed_R1.fastq.gz})_coord.bam ${dir}/bam/viral_$(basename ${R1%_host_remove
d_R1.fastq.gz}).bam

samtools index ${dir}/bam/viral_$(basename ${R1%_host_removed_R1.fastq.gz})_coord.bam
```


```bash
#!/usr/bin/env bash
#SBATCH --job-name=vircov
#SBATCH --partition fast
#SBATCH --mem 10G
#SBATCH --cpus-per-task 1
#SBATCH -o %x-%j.out 
#SBATCH -e %x-%j.err
#SBATCH --mail-user crousseau@sb-roscoff.fr
#SBATCH --mail-type ALL


module load coverm/0.7.0

dir=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/13_VIRUSES/03_INTERSECTION_VIRSORTER_HMM/
output=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/13_VIRUSES/03_INTERSECTION_VIRSORTER_HMM/viral_abundance.tsv

coverm contig -b ${dir}/bam/*_coord.bam --methods rpkm covered_fraction -o ${output}
```

## Heatmap
```bash

```
