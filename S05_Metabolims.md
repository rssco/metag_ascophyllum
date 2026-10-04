# Metabolism

```bash
#!/usr/bin/env bash
#SBATCH --job-name=metabolism
#SBATCH --partition long
#SBATCH --mem 10G
#SBATCH --cpus-per-task 50
#SBATCH -o %x-%j.out 
#SBATCH -e %x-%j.err
#SBATCH --mail-user coralie.rousseau@sb-roscoff.fr
#SBATCH --mail-type ALL

module load anvio

db=/shared/projects/seabioz/databases/KEGG

anvi-setup-kegg-data --kegg-data-dir ${db}  --download-from-kegg

anvi-run-kegg-kofams -c ${contigs} --kegg-data-dir ${db} -T 50 
```


```bash
#!/usr/bin/env bash
#SBATCH --job-name=metabolism
#SBATCH --partition long
#SBATCH --mem 10G
#SBATCH --cpus-per-task 10
#SBATCH -o %x-%j.out 
#SBATCH -e %x-%j.err
#SBATCH --mail-user coralie.rousseau@sb-roscoff.fr
#SBATCH --mail-type ALL

module load anvio

contigs=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/03_CONTIGS/DEREP_MAGS-contigs.db
profile=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/06_MERGED/PROFILE.db
db=/shared/projects/seabioz/databases/KEGG

anvi-estimate-metabolism -c ${contigs} -p ${profile} -C HIQH_QUALITY_CHECKM --output-modes modules --kegg-data-dir ${db} --add-coverage
anvi-estimate-metabolism -c ${contigs} -p ${profile} -C HIQH_QUALITY_CHECKM --matrix-format --kegg-data-dir ${db} --add-coverage
```


# Metabolic 
```bash
#!/usr/bin/env bash
for i in *R1*.fastq.gz; do echo $path${i%.gz},$path${i%R1.fastq.gz}R2.fastq; done | sed "s/host_removed_R1/1/g" | sed "s/host_removed_R2/2/g" > ../06_ANVIO/12_MAPPING_HIGH_QUALITY_MAGS/09_METABOLIC/list_pair_read.txt
```


