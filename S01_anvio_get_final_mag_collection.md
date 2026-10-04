# Run anvi'o workflow 

anvio_wf.pbs
```bash
#!/usr/bin/env bash
#PBS -N anvio-wf
#PBS -q sequentiel
#PBS -l ncpus=1
#PBS -l walltime=720:00:00
#PBS -l mem=1G
#PBS -W umask=002

. /appli/bioinfo/anvio/8/env.sh

cd ${PBS_O_WORKDIR}

anvi-run-workflow -w metagenomics -c /home/datawork-bioinfo-ss/projects/seabioz/scripts/config_wf.json \
--additional-params --directory /home/datawork-bioinfo-ss/projects/seabioz/ \
--jobs 16 \
--cores 300 \
--latency-wait 420 \
--keep-going --rerun-incomplete \
--cluster-config /home/datawork-bioinfo-ss/projects/seabioz/scripts/cluster.yml \
--cluster "qsub -N {rule} -m n -q {cluster.queue} -l walltime={cluster.walltime} -l select=1:ncpus={threads}:mem={cluster.memory} -V" > ${PBS_JOBNAME}.e${PBS_JOBID%.*
} 2>&1

```

What anvio_wf.pbs looks like
```bash

__default__ :
        walltime : "24:00:00"
        queue : "sequentiel"
        memory : "10G"
centrifuge :
        queue : "omp"
        walltime : "48:00:00"
        memory : "40G"
anvi_run_hmms :
        queue : "omp"
        walltime : "24:00:00"
        memory : "100G"
anvi_run_ncbi_cogs :
        queue : "omp"
        walltime : "24:00:00"
        memory : "100G"
megahit :
        queue : "omp"
        walltime : "00:10:00"
        memory : "8G"
bowtie :
        queue : "mpi_1"
        walltime : "48:00:00"
        memory : "60G"
anvi_profile :
        queue : "omp"
        walltime : "48:00:00"
        memory : "50G"
samtools_view :
        queue : "sequentiel"
        walltime : "24:00:00"
        memory : "1G"
anvi_init_bam :
        queue : "sequentiel"
        walltime : "24:00:00"
        memory : "10G"
bowtie_build :
        queue : "omp"
        walltime : "24:00:00"
        memory : "20G"
anvi_run_scg_taxonomy :
        queue : "omp"
        walltime : "48:00:00"
        memory : "40G"
anvi_merge :
        queue : "omp"
        walltime : "48:00:00"
        memory : "50G"
anvi_run_trna_scan :
        queue : "omp"
        walltime : "720:00:00"
        memory : "50G"
anvi_gen_contigs_database :
        queue : "omp"
        walltime : "24:00:00"
        memory : "50G"
export_gene_calls_for_centrifuge : 
       queue : "mpi_1"
       walltime : "48:00:00"
       memory : "60G"
anvi_import_taxonomy_for_genes : 
       queue : "sequentiel"
       walltime : "24:00:00"
       memory : "20G"
```
What aconfig_wf.json looks like
```bash
{
    "samples_txt": "/home/datawork-bioinfo-ss/projects/seabioz/scripts/samples_wf.txt",
    "fasta_txt": "/home/datawork-bioinfo-ss/projects/seabioz/scripts/fasta.txt",
    "anvi_gen_contigs_database": {
        "--project-name": "{group}",
        "--description": "",
        "--skip-gene-calling": "",
        "--ignore-internal-stop-codons": "",
        "--skip-mindful-splitting": "",
        "--contigs-fasta": "",
        "--split-length": "",
        "--kmer-size": "",
        "--skip-predict-frame": "",
        "--prodigal-translation-table": "",
        "threads": 6
    },
    "centrifuge": {
        "threads": 3,
        "run": "",
        "db": ""
    },
    "anvi_run_hmms": {
        "run": true,
        "threads": 5,
        "--also-scan-trnas": false,
        "--installed-hmm-profile": "",
        "--hmm-profile-dir": ""
    },
    "anvi_run_kegg_kofams": {
        "run": false,
        "threads": 4,
        "--kegg-data-dir": "",
        "--hmmer-program": "",
        "--keep-all-hits": "",
        "--log-bitscores": "",
        "--just-do-it": ""
    },
    "anvi_run_ncbi_cogs": {
        "run": true,
        "threads": 20,
        "--cog-data-dir": "",
        "--temporary-dir-path": "",
        "--search-with": ""
    },
    "anvi_run_scg_taxonomy": {
        "run": true,
        "threads": 6,
        "--scgs-taxonomy-data-dir": ""
    },
    "anvi_run_trna_scan": {
        "run": false,
        "threads": 6,
        "--trna-cutoff-score": ""
    },
    "anvi_script_reformat_fasta": {
        "run": true,
        "--prefix": "{group}",
        "--simplify-names": true,
        "--keep-ids": "",
        "--exclude-ids": "",
        "--min-len": "",
        "--seq-type": "",
        "threads": ""
    },
    "emapper": {
        "--database": "bact",
        "--usemem": true,
        "--override": true,
        "path_to_emapper_dir": "",
        "threads": ""
    },
    "anvi_script_run_eggnog_mapper": {
        "--use-version": "0.12.6",
        "run": "",
        "--cog-data-dir": "",
        "--drop-previous-annotations": "",
        "threads": ""
    },
    "metaspades": {
        "additional_params": "--only-assembler",
        "threads": 7,
        "run": "",
        "use_scaffolds": ""
    },
    "megahit": {
        "--min-contig-len": 1000,
        "--memory": 0.4,
        "threads": 7,
        "run": false,
        "--min-count": "",
        "--k-min": "",
        "--k-max": "",
        "--k-step": "",
        "--k-list": "",
        "--no-mercy": "",
        "--no-bubble": "",
        "--merge-level": "",
        "--prune-level": "",
        "--prune-depth": "",
        "--low-local-ratio": "",
        "--max-tip-len": "",
        "--no-local": "",
        "--kmin-1pass": "",
        "--presets": "",
        "--mem-flag": "",
        "--use-gpu": "",
        "--gpu-mem": "",
        "--keep-tmp-files": "",
        "--tmp-dir": "",
        "--continue": "",
        "--verbose": ""
    },
    "idba_ud": {
        "--min_contig": 1000,
        "threads": 7,
        "run": false,
        "--mink": "",
        "--maxk": "",
        "--step": "",
        "--inner_mink": "",
        "--inner_step": "",
        "--prefix": "",
        "--min_count": "",
        "--min_support": "",
        "--seed_kmer": "",
        "--similar": "",
        "--max_mismatch": "",
        "--min_pairs": "",
        "--no_bubble": "",
        "--no_local": "",
        "--no_coverage": "",
        "--no_correct": "",
        "--pre_correction": "",
        "use_scaffolds": ""
    },
    "iu_filter_quality_minoche": {
        "run": false,
        "--ignore-deflines": true,
        "--visualize-quality-curves": "",
        "--limit-num-pairs": "",
        "--print-qual-scores": "",
        "--store-read-fate": "",
        "threads": ""
    },
    "gzip_fastqs": {
        "run": true,
        "threads": ""
    },
    "bowtie": {
        "additional_params": "--no-unal",
        "threads": 28
    },
    "samtools_view": {
        "additional_params": "-F 4",
        "threads": ""
    },
    "anvi_profile": {
        "threads": 3,
        "--sample-name": "{sample}",
        "--overwrite-output-destinations": true,
        "--report-variability-full": "",
        "--skip-SNV-profiling": "",
        "--profile-SCVs": "",
        "--description": "",
        "--skip-hierarchical-clustering": "",
        "--distance": "",
        "--linkage": "",
        "--min-contig-length": "",
        "--min-mean-coverage": "",
        "--min-coverage-for-variability": "",
        "--cluster-contigs": "",
        "--contigs-of-interest": "",
        "--queue-size": "",
        "--write-buffer-size-per-thread": "",
        "--fetch-filter": "",
        "--min-percent-identity": "",
        "--max-contig-length": ""
    },
    "anvi_merge": {
        "--sample-name": "{group}",
        "--overwrite-output-destinations": true,
        "--description": "",
        "--skip-hierarchical-clustering": "",
        "--enforce-hierarchical-clustering": "",
        "--distance": "",
        "--linkage": "",
        "threads": 3
    },
    "import_percent_of_reads_mapped": {
        "run": true,
        "threads": ""
    },
    "krakenuniq": {
        "threads": 3,
        "--gzip-compressed": true,
        "additional_params": "",
        "run": "",
        "--db": ""
    },
    "remove_short_reads_based_on_references": {
        "delimiter-for-iu-remove-ids-from-fastq": " ",
        "dont_remove_just_map": "",
        "references_for_removal_txt": "",
        "threads": ""
    },
    "anvi_cluster_contigs": {
        "--collection-name": "{driver}",
        "run": false,
        "--driver": "",
        "--just-do-it": "",
        "--additional-params-concoct": "",
        "--additional-params-metabat2": "",
        "--additional-params-maxbin2": "",
        "--additional-params-dastool": "",
        "--additional-params-binsanity": "",
        "threads": ""
    },
    "gen_external_genome_file": {
        "threads": ""
    },
    "export_gene_calls_for_centrifuge": {
        "threads": ""
    },
    "anvi_import_taxonomy_for_genes": {
        "threads": ""
    },
    "annotate_contigs_database": {
        "threads": ""
    },
    "anvi_get_sequences_for_gene_calls": {
        "threads": ""
    },
    "gunzip_fasta": {
        "threads": ""
    },
    "reformat_external_gene_calls_table": {
        "threads": ""
    },
    "reformat_external_functions": {
        "threads": ""
    },
    "import_external_functions": {
        "threads": ""
    },
    "anvi_run_pfams": {
        "run": "",
        "--pfam-data-dir": "",
        "threads": ""
    },
    "iu_gen_configs": {
        "--r1-prefix": "",
        "--r2-prefix": "",
        "threads": ""
    },
    "gen_qc_report": {
        "threads": ""
    },
    "merge_fastqs_for_co_assembly": {
        "threads": ""
    },
    "merge_fastas_for_co_assembly": {
        "threads": ""
    },
    "bowtie_build": {
        "additional_params": "--large-index",
        "threads": 2
    },
    "anvi_init_bam": {
        "threads": ""
    },
    "krakenuniq_mpa_report": {
        "threads": ""
    },
    "import_krakenuniq_taxonomy": {
        "--min-abundance": "",
        "threads": ""
    },
    "anvi_summarize": {
        "additional_params": "",
        "run": "",
        "threads": ""
    },
    "anvi_split": {
        "additional_params": "",
        "run": "",
        "threads": ""
    },
    "references_mode": true,
    "all_against_all": false,
    "kraken_txt": "",
    "collections_txt": "",
    "output_dirs": {
        "FASTA_DIR": "02_FASTA",
        "CONTIGS_DIR": "03_CONTIGS",
        "QC_DIR": "01_QC",
        "MAPPING_DIR": "04_MAPPING",
        "PROFILE_DIR": "05_ANVIO_PROFILE",
        "MERGE_DIR": "06_MERGED",
        "TAXONOMY_DIR": "07_TAXONOMY",
        "SUMMARY_DIR": "08_SUMMARY",
        "SPLIT_PROFILES_DIR": "09_SPLIT_PROFILES",
        "LOGS_DIR": "00_LOGS"
    },
    "max_threads": "",
    "config_version": "3",
    "workflow_name": "metagenomics"
}
```

what fasta.txt looks like
```bash
#!/usr/bin/env bash
name    path
coassembly  /home/datawork-bioinfo-ss/projects/seabioz/01_COASSEMBLY/final.contigs.fa
```
what samples_wf.txt looks like
```bash
#!/usr/bin/env bash
sample  group   r1  r2
APR_1   coassembly  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/APR_1_S5_host_removed_R1.fastq.gz   /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/AP
R_1_S5_host_removed_R2.fastq.gz
APR_2   coassembly  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/APR_2_S6_host_removed_R1.fastq.gz   /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/AP
R_2_S6_host_removed_R2.fastq.gz
APR_3   coassembly  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/APR_3_S7_host_removed_R1.fastq.gz   /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/AP
R_3_S7_host_removed_R2.fastq.gz
APR_4   coassembly  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/APR_4_S8_host_removed_R1.fastq.gz   /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/AP
R_4_S8_host_removed_R2.fastq.gz
JAN_2   coassembly  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/JAN_2_S1_host_removed_R1.fastq.gz   /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/JA
N_2_S1_host_removed_R2.fastq.gz
JAN_3   coassembly  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/JAN_3_S2_host_removed_R1.fastq.gz   /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/JA
N_3_S2_host_removed_R2.fastq.gz
JAN_4   coassembly  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/JAN_4_S3_host_removed_R1.fastq.gz   /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/JA
N_4_S3_host_removed_R2.fastq.gz
JAN_5   coassembly  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/JAN_5_S4_host_removed_R1.fastq.gz   /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/JA
N_5_S4_host_removed_R2.fastq.gz
JUL_1   coassembly  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/JUL_1_S9_host_removed_R1.fastq.gz   /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/JU
L_1_S9_host_removed_R2.fastq.gz
JUL_2   coassembly  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/JUL_2_S10_host_removed_R1.fastq.gz  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/JU
L_2_S10_host_removed_R2.fastq.gz
JUL_3   coassembly  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/JUL_3_S11_host_removed_R1.fastq.gz  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/JU
L_3_S11_host_removed_R2.fastq.gz
JUL_5   coassembly  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/JUL_5_S12_host_removed_R1.fastq.gz  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/JU
L_5_S12_host_removed_R2.fastq.gz
SEP_1   coassembly  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/SEP_1_S13_host_removed_R1.fastq.gz  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/SE
P_1_S13_host_removed_R2.fastq.gz
SEP_2   coassembly  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/SEP_2_S14_host_removed_R1.fastq.gz  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/SE
P_2_S14_host_removed_R2.fastq.gz
SEP_3   coassembly  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/SEP_3_S15_host_removed_R1.fastq.gz  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/SE
P_3_S15_host_removed_R2.fastq.gz
SEP_4   coassembly  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/SEP_4_S16_host_removed_R1.fastq.gz  /home/datawork-bioinfo-ss/projects/seabioz/00_FASTA/SE
P_4_S16_host_removed_R2.fastq.gz
```

# Automatic binning concoct

```bash
#!/usr/bin/env bash
#PBS -N concoct
#PBS -q mpi_1
#PBS -l ncpus=28
#PBS -l walltime=48:00:00
#PBS -l mem=60G
#PBS -W umask=002
##PBS -J 1-1

. /etc/profile.d/modules.sh
module load singularity

cd ${PBS_O_WORKDIR}

bins=400
concoct_sif_path=/appli/bioinfo/concoct/1.1.0/singularity/
#sample_ID=$(ls ../09_SINGLE_ASSSEMBLY/02_FASTA/ | awk "NR==${PBS_ARRAY_INDEX}")
sample_ID=APR_2
mkdir -p ../09_SINGLE_ASSSEMBLY/07_BINNING/${sample_ID}
bed=../09_SINGLE_ASSSEMBLY/07_BINNING/${sample_ID}/${sample_ID}.10K.bed
fa=../09_SINGLE_ASSSEMBLY/07_BINNING/${sample_ID}/${sample_ID}.10K.fa
fasta=../09_SINGLE_ASSSEMBLY/02_FASTA/${sample_ID}/${sample_ID}-contigs-prefix-formatted-only.fa
bam=../09_SINGLE_ASSSEMBLY/04_MAPPING/${sample_ID}
folder=../09_SINGLE_ASSSEMBLY/07_BINNING/${sample_ID}

singularity exec -B /home/datawork-bioinfo-ss/  ${concoct_sif_path}/concoct.sif cut_up_fasta.py ${fasta} -c 10000 -o 0 --merge_last -b ${bed} >& ${fa} 2> cup_up_fasta
.o${PBS_JOBID%.*}

singularity exec -B /home/datawork-bioinfo-ss/ ${concoct_sif_path}/concoct.sif concoct_coverage_table.py ${bed} ${bam}/*.bam >& ${folder}/coverage_table.tsv 2> concoc
t_coverage_table_${PBS_JOBNAME}.o${PBS_JOBID%.*}

singularity exec -B /home/datawork-bioinfo-ss/ ${concoct_sif_path}/concoct.sif concoct --clusters ${bins} -t ${NCPUS} --composition_file ${fa} --coverage_file ${folde
r}/coverage_table.tsv -b ${folder}/ >& concoct_${PBS_JOBNAME}.o${PBS_JOBID%.*} 2>&1

singularity exec -B /home/datawork-bioinfo-ss/ ${concoct_sif_path}/concoct.sif merge_cutup_clustering.py ${folder}/clustering_gt1000.csv >& ${folder}/clustering_merge
d.csv 2> merge_${PBS_JOBNAME}.o${PBS_JOBID%.*}

```

# Summary

```bash
#!/usr/bin/env bash
#PBS -N summarize
#PBS -q omp
#PBS -l ncpus=15
#PBS -l walltime=48:00:00
#PBS -l mem=60G
#PBS -W umask=002

. /appli/bioinfo/anvio/8/env.sh

cd ${PBS_O_WORKDIR}

## COASSEMBLY
contigs=../03_CONTIGS/coassembly-contigs.db
profile=../06_MERGED/PROFILE.db
summary_folder=/home/datawork-bioinfo-ss/projects/seabioz/04_HIGH_QUALITY_CHECKM

anvi-summarize -p ${profile} -c ${contigs} -C 01_NOT_REFINED -o ${summary_folder}  > ${PBS_JOBNAME}.e${PBS_JOBID%.*} 2>&1

``

# Manual binning 

```bash
qsub -I -q ftp -l walltime=05:00:00 -l mem=1G

#in other terminal windows 
ssh -X -L 9200:localhost:9200 croussea@datarmor-access
ssh -L 9200:localhost:9200 datavisu0
seabioz
export TMP=$SCRATCH
. /appli/bioinfo/anvio/8/env.sh
anvi-refine -p 06_MERGED/PROFILE.db -c 03_CONTIGS/coassembly-contigs.db -C CONCOCT_100 -b B_87 --server-only -P 8600
```

# Summary

```bash
#!/usr/bin/env bash
#PBS -N summarize
#PBS -q omp
#PBS -l ncpus=15
#PBS -l walltime=48:00:00
#PBS -l mem=60G
#PBS -W umask=002

. /appli/bioinfo/anvio/8/env.sh

cd ${PBS_O_WORKDIR}

## COASSEMBLY
contigs=../03_CONTIGS/coassembly-contigs.db
profile=../06_MERGED/PROFILE.db
summary_folder=/home/datawork-bioinfo-ss/projects/seabioz/04_HIGH_QUALITY_CHECKM

anvi-summarize -p ${profile} -c ${contigs} -C 02_MANUALLY_REFINED -o ${summary_folder}  > ${PBS_JOBNAME}.e${PBS_JOBID%.*} 2>&1
```

# CheckM

```bash
#!/usr/bin/env bash
#SBATCH --job-name=checkm
#SBATCH --partition long
#SBATCH --mem 30G
#SBATCH --cpus-per-task 8
#SBATCH -o %x-%j.out 
#SBATCH -e %x-%j.err
#SBATCH --mail-user coralie.rousseau@sb-roscoff.fr
#SBATCH --mail-type ALL


module load checkm-genome

input=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/10_CHECKM/01_CHECKM_ALL/00_fasta
output=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/10_CHECKM/01_CHECKM_ALL/

checkm lineage_wf ${input} ${output} -t 8 --pplacer_threads 8 -r -x .fa --tab_table -f ${output}/checkm_results.tsv
```


# High quality MAGs
select MAG > 70% completion and < 10 % contamination

``` bash
#!/usr/bin/env bash
path=/home/datawork-bioinfo-ss/projects/seabioz/08_SUMMARY/02_MANUALLY_REFINED/bin_by_bin
for i in `cat high_quality_checkm_mags.txt`; do ln -s $path/$i/$i-original_split_names.txt /home/datawork-bioinfo-ss/projects/seabioz/tables/split/ ; done
```

```bash
#!/bin/bash

for file in *-original_split_names.txt; do
    base=$(basename "$file" -original_split_names.txt)
    awk -v b="$base" '{print $0 "\t" b}' "$file" > "${base}_with_basename.txt"
done

cat *basename* > high-quality_checkm.txt
```

# import collection 

```bash
#!/usr/bin/env bash
#PBS -N import_collection
#PBS -q sequentiel
#PBS -l ncpus=1
#PBS -l walltime=24:00:00
#PBS -l mem=10G
#PBS -W umask=002

. /appli/bioinfo/anvio/8/env.sh

cd ${PBS_O_WORKDIR}


contig=/home/datawork-bioinfo-ss/projects/seabioz/03_CONTIGS/coassembly-contigs.db
profile=/home/datawork-bioinfo-ss/projects/seabioz/06_MERGED/PROFILE.db
path=/home/datawork-bioinfo-ss/projects/seabioz/tables/split/high_quality_checkm.txt

anvi-import-collection ${path} -c ${contig} -p ${profile} -C HIQH_QUALITY_CHECKM > ${PBS_JOBNAME}.e${PBS_JOBID%.*} 2>&1
```

# Summary

```bash
#!/usr/bin/env bash
#PBS -N summarize
#PBS -q sequentiel
#PBS -l ncpus=1
#PBS -l walltime=24:00:00
#PBS -l mem=40G
#PBS -W umask=002

. /appli/bioinfo/anvio/8/env.sh

cd ${PBS_O_WORKDIR}

contigs=../03_CONTIGS/coassembly-contigs.db
profile=../06_MERGED/PROFILE.db
summary_folder=/home/datawork-bioinfo-ss/projects/seabioz/04_HIGH_QUALITY_CHECKM

anvi-summarize -p ${profile} -c ${contigs} -C HIQH_QUALITY_CHECKM -o ${summary_folder}  > ${PBS_JOBNAME}.e${PBS_JOBID%.*} 2>&1
```

# Remane selected MAG in fasta files

```bash
#!/usr/bin/env bash
#In 08_SUMMARY folder
for i in *; do cat $i/$i-contigs.fa | sed "s/>coassembly/>${i}/g" | sed "s/>B_/>MAG_/g" | sed "s/-/_/g" > $i/${i}-contigs_mod.fa; done

for i in *; do cat $i/${i}-contigs_mod.fa ; done > DEREP_HIGH_QUALITY_CHECKM.fa
```

# Dereplication 

table with header: name	bin_id	collection_id	profile_db_path	contigs_db_path

```bash
#!/usr/bin/env bash
#PBS -N derep
#PBS -q mpi_1
#PBS -l ncpus=28
#PBS -l walltime=48:00:00
#PBS -l mem=60G
#PBS -W umask=002

. /appli/bioinfo/anvio/8/env.sh


cd ${PBS_O_WORKDIR}


anvi-dereplicate-genomes --internal-genomes ../08_SUMMARY/04_HIGH_QUALITY_CHECKM/derep.txt --output-dir ../10_DEREP_MAGS_HIGH_QUALITY/01_HIGH_QUALITY_CHECKM/ --program fastANI --similarity-threshold 0.95 -T 28 >& ${PBS_JOBNAME}.e${PBS_JOBID%.*} 2>&1
```

# Run again anvi'o workflow 


# Import collection 

```bash
#!/usr/bin/env bash
sqlite3 DEREP_MAGS-contigs.db 'SELECT split FROM splits_basic_info' | while read -r split_name; do
    MAG=$(echo "$split_name" | awk -F"_" '{print $1"_"$2"_"$3}')
    echo -e "${split_name}\t${MAG}"
done > ../tables/NR_MAGs_COLLECTION.txt


awk -F'\t' 'BEGIN{OFS="\t"} {if ($2 ~ /^Mycophycias_ascophylli_[0-9]+$/) $2 = "Mycophycias_ascophylli"; print}' NR_MAGs_COLLECTION.txt > NR_MAGs_COLLECTION2.txt
```

```bash
#!/usr/bin/env bash
#PBS -N import_collection
#PBS -q sequentiel
#PBS -l ncpus=1
#PBS -l walltime=24:00:00
#PBS -l mem=10G
#PBS -W umask=002
##PBS -J 1-16

. /appli/bioinfo/anvio/8/env.sh


cd ${PBS_O_WORKDIR}


contig=/home/datawork-bioinfo-ss/projects/seabioz/13_MAPPING_HIGH_QUALITY_MAGS/03_CONTIGS/DEREP_MAGS-contigs.db
profile=/home/datawork-bioinfo-ss/projects/seabioz/13_MAPPING_HIGH_QUALITY_MAGS/06_MERGED/PROFILE.db
path=/home/datawork-bioinfo-ss/projects/seabioz/13_MAPPING_HIGH_QUALITY_MAGStables/NR_MAGs_COLLECTION2.txt

anvi-import-collection ${path} -c ${contig} -p ${profile} -C HIQH_QUALITY_CHECKM > ${PBS_JOBNAME}.e${PBS_JOBID%.*} 2>&1
```

# Anvi-summarize

```bash
#!/usr/bin/env bash
#PBS -N summarize
#PBS -q omp
#PBS -l ncpus=15
#PBS -l walltime=48:00:00
#PBS -l mem=60G
#PBS -W umask=002
##PBS -J 1-16

. /appli/bioinfo/anvio/8/env.sh


cd ${PBS_O_WORKDIR}

contigs=../13_MAPPING_HIGH_QUALITY_MAGS/03_CONTIGS/DEREP_MAGS-contigs.db
profile=../13_MAPPING_HIGH_QUALITY_MAGS/06_MERGED/PROFILE.db
summary_folder=/home/datawork-bioinfo-ss/projects/seabioz/13_MAPPING_HIGH_QUALITY_MAGS/07_SUMMARY/01_DEREP_HIGH_QUALITY_MAGS

anvi-summarize -p ${profile} -c ${contigs} -C HIQH_QUALITY_CHECKM -o ${summary_folder}  > ${PBS_JOBNAME}.e${PBS_JOBID%.*} 2>&1
```