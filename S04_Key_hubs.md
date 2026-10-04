# Key hub

```bash
#!/usr/bin/env bash
for i in `cat keyhub_names.tsv`; do echo $i $path/$i/$i-original_split_names.txt | sed "s/ /\t/g"; done

for file in `cat split_keynames.tsv `; do   store_name=$(echo "$file" | awk -F'_' '{print $1"_"$2"_"$3}');   echo -e "$file\t$store_name"; done > split_keynames2.tsv  # for short name

for file in `cat split_keynames.tsv `; do   store_name=$(echo "$file" | awk -F'_' '{print $1"_"$2"_"$3"_"$4"_"$5"_"$6"_"$7}');   echo -e "$file\t$store_name"; done > split_keynames3.tsv  # for long name

cat split_keynames* > split_keynames.tsv
```


```bash
#!/usr/bin/env bash
#SBATCH --job-name=import_collection
#SBATCH --partition long
#SBATCH --mem 10G
#SBATCH --cpus-per-task 3
#SBATCH -o %x-%j.out 
#SBATCH -e %x-%j.err
#SBATCH --mail-user coralie.rousseau@sb-roscoff.fr
#SBATCH --mail-type ALL

module load anvio

input=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/11_KEYHUBS/tables/split_keynames.tsv
contigs=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/03_CONTIGS/DEREP_MAGS-contigs.db
profile=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/06_MERGED/PROFILE.db


anvi-import-collection ${input} -c ${contigs} -p ${profile} -C KEY_HUBS_MAGS
```

## Functional enrichments


```bash
#!/usr/bin/env bash
#collection table 
contigs=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/03_CONTIGS/DEREP_MAGS-contigs.db
profile=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/06_MERGED/PROFILE.db

for i in *; do echo $i $i HIQH_QUALITY_CHECKM $contigs $profile ; done | sed "s/ /\t/g" > /shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/11_KEYHUBS/02_ENRICHMENT_FUNCTIONS/collection_mags.tsv

#group table 

for i in *; do echo $i NO_KEY ; done | sed 's/ /\t/g' > /shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/11_KEYHUBS/02_ENRICHMENT_FUNCTIONS/groups.tsv

awk -F'\t' 'BEGIN{OFS="\t"} NR==FNR { key[$1]; next } $1 in key { $2="KEY" } 1' keyhub_names.tsv ../02_ENRICHMENT_FUNCTIONS/groups.tsv > ../02_ENRICHMENT_FUNCTIONS/groups2.tsv
```

```bash
#!/usr/bin/env bash
# Interactif, does not work on cluster. ~ running 
srun --mem 30G --cpus-per-task 5 --time=05:00:00 --pty bash

module load anvio


output=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/11_KEYHUBS/02_ENRICHMENT_FUNCTIONS/
genomes=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/11_KEYHUBS/02_ENRICHMENT_FUNCTIONS/collection_mags.tsv
groups=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/11_KEYHUBS/02_ENRICHMENT_FUNCTIONS/groups.tsv


anvi-compute-functional-enrichment-across-genomes -i ${genomes} -G ${groups} -o ${output}/function_enrich.txt --functional-occurrence-table-output ${output}/function_occurence.txt --annotation-source COG20_FUNCTION

```

```bash
#!/usr/bin/env bash
anvi-script-gen-function-matrix-across-genomes -i keyhub_collection.tsv --annotation-source COG20_FUNCTION -O ../02_ENRICHMENT_FUNCTIONS/all_fonctions_keyhub.txt
```

## Pangenome
```bash
#!/usr/bin/env bash
#SBATCH --job-name=pangenome
#SBATCH --partition long
#SBATCH --mem 10G
#SBATCH --cpus-per-task 8
#SBATCH -o %x-%j.out 
#SBATCH -e %x-%j.err
#SBATCH --mail-user coralie.rousseau@sb-roscoff.fr
#SBATCH --mail-type ALL

module load anvio/8
module load trimal/1.5.0
module load iqtree/3.0.1

output=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/11_KEYHUBS/01_PANGENOMES/

## STEP 1
table=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/11_KEYHUBS/tables/keyhub_collection.tsv

anvi-gen-genomes-storage -i ${table} -o ${output}/key-GENOMES.db


## STEP 2
genome=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/11_KEYHUBS/01_PANGENOMES/key-GENOMES.db

anvi-pan-genome -g ${genome} -n key -o ${output} --min-occurrence 2


## STEP 3
pan=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/11_KEYHUBS/01_PANGENOMES/key-PAN.db
genome=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/11_KEYHUBS/01_PANGENOMES/key-GENOMES.db

anvi-get-sequences-for-gene-clusters -p ${pan} -g ${genome} --max-num-genes-from-each-genome 1 --concatenate-gene-cluster -o ${output}/key_genome.fa


# STEP 4

trimal -in ${output}/key_genome.fa -out ${output}/key_genome_clean.fa 
iqtree -s ${output}/key_genome_clean.fa -nt 8 -m WAG -bb 1000 


# STEP 5
pan=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/11_KEYHUBS/01_PANGENOMES/key-PAN.db
```

```bash
#!/usr/bin/env bash
# display pangenome with interactive 

# on one terminal window
srun --time=5:00:00 --mem=1G --pty bash -i

# on another terminal window
ssh -L 9200:localhost:9200 crousseau@slurm0.sb-roscoff.fr
ssh -L 9200:localhost:9200 cpu-node-064
module load anvio
anvi-display-pan -p key-PAN.db -g key-GENOMES.db --server-only -P 9200
```
