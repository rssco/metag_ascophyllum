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



# Tree

Get proteins sequences
```bash
#!/usr/bin/env bash
#SBATCH --job-name=prokka
#SBATCH --partition long
#SBATCH --mem 30G
#SBATCH --cpus-per-task 20
#SBATCH -o %x-%j.out 
#SBATCH -e %x-%j.err
#SBATCH --mail-user coralie.rousseau@sb-roscoff.fr
#SBATCH --mail-type ALL


module load prokka/1.14.6

input=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/13_VIRUSES/03_INTERSECTION_VIRSORTER_HMM/04_high_quality_viral_sequences_from_hmm_virsorter.fa
output=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/13_VIRUSES/03_INTERSECTION_VIRSORTER_HMM/

prokka ${input} --outdir ${output}/04_high_quality_viral_sequences_from_hmm_virsorter
```

Hmm scanner 

```bash

```


```bash

```

```bash

```

```bash

```

```bash

```



2️⃣ Scanner avec tes HMM

Pour chaque collection HMM :

hmmscan --tblout capsid_hits.tbl capsid.hmm mag_viraux.faa
hmmscan --tblout rdrp_hits.tbl rdrp.hmm mag_viraux.faa
hmmscan --tblout dna_pol_hits.tbl dna_pol.hmm mag_viraux.faa
hmmscan --tblout portal_hits.tbl portal.hmm mag_viraux.faa
hmmscan --tblout tail_hits.tbl tail.hmm mag_viraux.faa
hmmscan --tblout terminase_hits.tbl terminase.hmm mag_viraux.faa
Filtrer par e-value < 1e-5 et coverage ≥50% pour garder seulement les vrais hits.
Extraire les séquences correspondantes dans un FASTA pour chaque HMM.
3️⃣ Alignement multiple pour chaque HMM

Pour chaque groupe :

mafft --auto capsid_hits.faa > capsid_aligned.faa
mafft --auto rdrp_hits.faa > rdrp_aligned.faa
# idem pour dna_pol, portal, tail, terminase
Nettoyer les alignements :
trimal -automated1 -in capsid_aligned.faa -out capsid_aligned_trim.faa
4️⃣ Concaténer les alignements
Créer un alignement multi-gène pour l’arbre combiné.
Pour chaque MAG :
Mettre les séquences alignées des HMM présentes.
Si un MAG n’a pas un gène, ajouter des gaps pour conserver la structure.
Tu peux utiliser FASconCAT-G ou un petit script Python pour concaténer proprement les alignements.
5️⃣ Construction de l’arbre phylogénétique combiné

Avec IQ-TREE :

iqtree -s concatenated_alignment.faa -m MFP -bb 1000 -alrt 1000
-m MFP → sélection automatique du meilleur modèle de substitution
-bb 1000 et -alrt 1000 → bootstraps pour tester la robustesse
6️⃣ Visualisation
Outils : iTOL, FigTree, ggtree (R)
Tu peux annoter :
Type de virus
MAG d’origine
Présence/absence des gènes
```bash

```
```bash

```
```bash

```
```bash

```












# BACKUP


## Get the viral taxonomy from NCBI viral RefSeq 

```bash
#https://ftp.ncbi.nlm.nih.gov/refseq/release/viral/
srun gunzip viral.1.protein.faa.gz
srun gunzip viral.1.protein.gpff.gz
```

```bash
#!/bin/bash

FILE="viral.1.protein.gpff"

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
' "$FILE" > refseq_viral_taxonomy.tsv
```

## Align NCBI viral RefSeq againts identified viral contigs 

```bash
#!/usr/bin/env bash
#SBATCH --job-name=diamon
#SBATCH --partition long
#SBATCH --mem 30G
#SBATCH --cpus-per-task 10
#SBATCH -o %x-%j.out 
#SBATCH -e %x-%j.err
#SBATCH --mail-user coralie.rousseau@sb-roscoff.fr
#SBATCH --mail-type ALL

module load diamond


db=/shared/projects/seabioz/databases/ncbi_refseq_viruses_release_202601029
hmm_folder=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/13_VIRUSES/02_HMM/01_HMM_ALL_VIRUSES/02_SEQ_IDENTIFIED/01_PROTEIN_SEQUENCES_IDENTIFIE
D
output=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/13_VIRUSES/02_HMM/01_HMM_ALL_VIRUSES/03_ASSIGNATION_TAXO


diamond makedb --in ${db}/viral.1.protein.faa -d ${db}/refseq_viral

diamond blastp -d ${db}/refseq_viral -q ${hmm_folder}/viral_markers_clean.faa -o ${output}/01_viral_vs_refseq.tsv -e 1e-5 --threads 20 -f 6 qseqid sseqid pident leng
th evalue bitscore stitle
```

```bash
join -t $'\t' -1 2 -2 1 \
<(sort -k2 01_viral_vs_refseq.tsv) \
<(sort 00_refseq_viral_taxonomy.tsv) \
> 02_viral_tax_assignation.tsv
```



## filtering steps 40% identify, alignment length ≥ 70 aa and evalue ≤ 1e-10

```bash
awk '$3>=40 && $4>=70 && $5<=1e-10' 02_viral_tax_assignation.tsv > 03_viral_tax_assignation_filtered.tsv
```

```bash
sed -i "s/_capsid_/\tcapsid\t/g" 03_viral_tax_assignation_filtered.tsv 
sed -i "s/_terminase_/\tterminase\t/g" 03_viral_tax_assignation_filtered.tsv 
sed -i "s/_portal_/\tportal\t/g" 03_viral_tax_assignation_filtered.tsv 
sed -i "s/_dna_pol_/\tdna_pol\t/g" 03_viral_tax_assignation_filtered.tsv 
sed -i "s/_RDRP_/\tRDRP\t/g" 03_viral_tax_assignation_filtered.tsv 


sed -i -E 's/(coassembly_[0-9]+)_([0-9]+)/\1\t\2/' 03_viral_tax_assignation_filtered.tsv 
cut -f2,3,4,5,10,11 03_viral_tax_assignation_filtered.tsv > 04_final_virus_identified_filtered.tsv
```

## Check completion

```bash
for i in *_genes.fa; do
    tag=${i%_genes.fa}

    awk -v tag="$tag" '
    /^>/ {
        match($0,"VOG[0-9]+___"tag); vog=substr($0,RSTART,RLENGTH)
        gsub(/___/,"_",vog)

        match($0,/contig:[^|]+/); contig=substr($0,RSTART+7,RLENGTH-7)

        match($0,/length:[0-9]+/); len=substr($0,RSTART+7,RLENGTH-7)

        print ">"vog"_"contig"_"len
        next
    }
    {print}
    ' "$i" > "${i%.fa}_clean.fa"
done


cat *_clean.fa > viral_markers_clean.fa
```


```bash
cut -f1,2,3,4 04_final_virus_identified_filtered.tsv | sed "s/\t/_/g" > 05_contigs_id.tsv 

srun --pty bash
module load seqkit
seqkit grep -f ../../03_ASSIGNATION_TAXO/05_contigs_id.tsv viral_markers_clean.fa > filtered_viral_markers_clean.fa
```

change header name for 2 duplicated headers in fasta file
```bash
grep "^>" filtered_viral_markers_clean.fa | sort | uniq -d | wc -l

awk -v target=">VOG28375_portal_coassembly_000001260365_645" '
/^>/ {
    if ($0 == target) {
        count++
        print $0"_"count
    } else {
        print
    }
    next
}
{print}
' filtered_viral_markers_clean.fa > filtered_viral_markers_clean_no_dub.fa
```





# hmm
## Clean faa and fa files for each .fa and .faa
```bash
for i in *_genes.faa; do
    tag=${i%_genes.faa}

    awk -v tag="$tag" '
    /^>/ {
        match($0,"VOG[0-9]+___"tag); vog=substr($0,RSTART,RLENGTH)
        gsub(/___/,"_",vog)

        match($0,/contig:[^|]+/); contig=substr($0,RSTART+7,RLENGTH-7)

        match($0,/length:[0-9]+/); len=substr($0,RSTART+7,RLENGTH-7)

        print ">"vog"_"contig"_"len
        next
    }
    {print}
    ' "$i" > "${i%.faa}_clean.faa"
done


cat *_clean.faa > viral_markers_clean.faa
```

```bash
grep ">" viral_markers_clean.fa > header_names.txt
sed -E "s/(>VOG[0-9]+)_([A-Za-z]+)_(coassembly_[0-9]+)_([0-9]+)/\1\t\2\t\3\t\4/"  header_names.txt > header_names2.txt
sed -E "s/(>VOG[0-9]+)_([A-Za-z]+_[A-Za-z]+)_(coassembly_[0-9]+)_([0-9]+)/\1\t\2\t\3\t\4/"  header_names2.txt > header_names3.txt
sed "s/ /\t/g" header_names3.txt > header_names4.txt
cut -f3 header_names4.txt > header_names5.txt

srun --pty bash
module load seqkit
seqkit grep -f ../13_VIRUSES/02_HMM/01_HMM_ALL_VIRUSES/02_SEQ_IDENTIFIED/02_SEQUENCES_IDENTIFIED/header_names5.txt coassembly-contigs-prefix-formatted-only.fa > all_viral_sequences_from_hmm.fa
```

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

fa=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/02_FASTA/hmm.fa
output=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/13_VIRUSES/02_HMM/01_HMM_ALL_VIRUSES/04_CHECKV/
db=/shared/projects/seabioz/tmp/checkV_db/checkv-db-v1.5/

checkv end_to_end ${fa} ${output} -t 16 -d ${db}
```


