# GTDB-TK

Step 1
```bash
#in 07_SUMMARY/01_DEREP_HIGH_QUALITY_MAGS/bin_by_bin/
for i in *; do cp $i/${i}-contigs.fa ../../../08_GTDB_TK/01_FASTA/${i}-contigs.fna ; done
```

```bash
#!/usr/bin/env bash
#PBS -N gtdbtk
#PBS -q omp
#PBS -l ncpus=3
#PBS -l walltime=48:00:00
#PBS -l mem=60G
#PBS -W umask=002

. /appli/bioinfo/gtdbtk/2.4.0/env.sh

cd ${PBS_O_WORKDIR}

genomes=/home/datawork-bioinfo-ss/projects/seabioz/13_MAPPING_HIGH_QUALITY_MAGS/08_GTDB_TK/01_FASTA/
out=/home/datawork-bioinfo-ss/projects/seabioz/13_MAPPING_HIGH_QUALITY_MAGS/08_GTDB_TK/
align_out=/home/datawork-bioinfo-ss/projects/seabioz/13_MAPPING_HIGH_QUALITY_MAGS/08_GTDB_TK/

gtdbtk classify_wf --genome_dir ${genomes} --out_dir ${out} --skip_ani_screen --cpus 3 --keep_intermediates > ${PBS_JOBNAME}.e${PBS_JOBID%.*} 2>&1

```

Step 2 
```bash
gunzip gtdbtk.bac120.user_msa.fasta.gz
```

```bash
#!/usr/bin/env bash
#PBS -N trimap
#PBS -q sequentiel
#PBS -l ncpus=1
#PBS -l walltime=24:00:00
#PBS -l mem=30G
#PBS -W umask=002

. /appli/bioinfo/trimal/1.4.1/env.sh

cd ${PBS_O_WORKDIR}

trimal -in /home/datawork-bioinfo-ss/projects/seabioz/13_MAPPING_HIGH_QUALITY_MAGS/08_GTDB_TK/align/gtdbtk.bac120.user_msa.fasta -out /home/datawork-bioinfo-ss/projects/seabioz/13_MAPPING_HIGH_QUALITY_MAGS/08_GTDB_TK/align/gtdbtk.bac120.user_msa.clean.fasta -gt 0.50 > ${PBS_JOBNAME}.e${PBS_JOBID%.*} 2>&1
```

STEP 3
```bash
#!/usr/bin/env bash
#PBS -N iqtree
#PBS -q omp
#PBS -l ncpus=12
#PBS -l walltime=48:00:00
#PBS -l mem=40G
#PBS -W umask=002

. /appli/bioinfo/iqtree/2.0.3/env.sh

cd ${PBS_O_WORKDIR}

iqtree -s /home/datawork-bioinfo-ss/projects/seabioz/13_MAPPING_HIGH_QUALITY_MAGS/08_GTDB_TK/align/gtdbtk.bac120.msa.clean.fasta -nt 12 -m WAG -bb 1000 > ${PBS_JOBNAM
E}.e${PBS_JOBID%.*} 2>&1
```

STEP 4
```bash
#!/usr/bin/env bash
anvi-interactive -p phylogenomic-profile.db -t gtdbtk.bac120.user_msa.clean.fasta.contree --manual -P 9200
```

STEP 5 
```bash
#!/usr/bin/env bash
tail -n +2 ../gtdbtk.bac120.summary.tsv | while read line; do
    NAME=`echo $line | awk -F" |;" '{print $1}'`
    PHYLUM=`echo $line | awk -F" |;" '{print $3}' | sed 's/.__//g'`
    CLASS=`echo $line | awk -F" |;" '{print $4}' | sed 's/.__//g'`
    ORDER=`echo $line | awk -F" |;" '{print $5}' | sed 's/.__//g'`
    FAMILY=`echo $line | awk -F" |;" '{print $6}' | sed 's/.__//g'`
    GENUS=`echo $line | awk -F" |;" '{print $7}' | sed 's/.__//g'`
    SPECIES=`echo $line | awk -F" |;" '{print $8}' | sed 's/.__//g'`
    echo -e $NAME"\t"$PHYLUM"\t"$CLASS"\t"$ORDER"\t"$FAMILY"\t"$GENUS"\t"$SPECIES >> view_taxa_MAGs.txt; done
```


```r
#!/usr/bin/env bash
common <- read.table("Desktop/mag_common.txt", sep="\t", header = FALSE)
colnames(common) <- "MAG_names"
common$common <- "MAG_common"

all <- read.table("Desktop/view_taxa_MAGs.tsv", sep="\t", header = TRUE, row.names = 1)


new <- dplyr::left_join(all, common, by="MAG_names")
new %>% filter(common=="MAG_common") %>% count()
```

```bash
#!/usr/bin/env bash
anvi-import-misc-data -p phylogenomic-profile.db view_taxa_MAGs.txt --target-data-table items
anvi-import-misc-data -p phylogenomic-profile.db view_taxa_MAGs.txt --target-data-table layers
```

STEP 6
```bash
#!/usr/bin/env bash
anvi-interactive -p phylogenomic-profile.db -t gtdbtk.bac120.user_msa.clean.fasta.contree --manual -P 9200
```
