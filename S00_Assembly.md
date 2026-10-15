## Table of content
[1. Remove host read](#Remove)  
[2.  Co-assembly](#assembly)    
- [Megahit](#megahit)   
- [Spades](#spades)  


## 1. Remove host read <a name="Remove"></a>

```bash
#!/usr/bin/env bash
#SBATCH --job-name=bowtie
#SBATCH --partition fast
#SBATCH --mem 20G
#SBATCH --cpus-per-task 10
#SBATCH -o %x-%j.out 
#SBATCH -e %x-%j.err
#SBATCH --mail-user coralie.rousseau@sb-roscoff.fr
#SBATCH --mail-type ALL

module load bowtie2 
module load samtools
module load bwa


name=$1

ref=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/Asco_db
R1=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/03_FILTERED/${name}_PASSED_R1.fastq.gz
R2=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/03_FILTERED/${name}_PASSED_R2.fastq.gz
R1_out=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/${name}_host_removed_R1_new.fastq.gz
R2_out=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/${name}_host_removed_R2_new.fastq.gz

bowtie2 -x ${ref} -1 ${R1} -2 ${R2} -p ${SLURM_CPUS_PER_TASK} | samtools view -b -f 12 -F 256 | samtools sort -n -m 5G -@ ${SLURM_CPUS_PER_TASK} | samtools fastq -@ 
${SLURM_CPUS_PER_TASK} -1 ${R1_out} -2 ${R2_out}
```



## 2. Co-assembly <a name="assembly"></a>
### Megahit <a name="megahit"></a>

```bash
#!/usr/bin/env bash
#SBATCH -A seabioz
#SBATCH -p long
##SBATCH -p bigmem
##SBATCH --reservation=seabioz_2TB
#SBATCH --mem=600GB
#SBATCH --job-name=nohost_megahit
#SBATCH --cpus-per-task 40
#SBATCH -o %x-%j.out 
#SBATCH -e %x-%j.err
#SBATCH --mail-user coralie.rousseau@sb-roscoff.fr
#SBATCH --mail-type ALL


module load megahit/1.2.9


R1=`ls /shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/*R1* | sed 's/$/,/g' | xargs echo | sed -e 's/,$//g' -e 's/ //g'` 
R2=`ls /shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/*R2* | sed 's/$/,/g' | xargs echo | sed -e 's/,$//g' -e 's/ //g'`


megahit --continue --k-min 27 --k-max 127 --k-step 10 --continue -1 ${R1} -2 ${R2} -m 1 -t $SLURM_CPUS_PER_TASK --min-contig-len 1000  -o megahit_assembly_wtout_host
```


### Spades <a name="spades"></a>

forward_reverse.yaml
```bash
   [
      {
        orientation: "rf",
        type: "paired-end",
        right reads: [
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/APR_1_S5_host_removed_R1.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/APR_2_S6_host_removed_R1.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/APR_3_S7_host_removed_R1.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/APR_4_S8_host_removed_R1.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/JAN_2_S1_host_removed_R1.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/JAN_3_S2_host_removed_R1.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/JAN_4_S3_host_removed_R1.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/JAN_5_S4_host_removed_R1.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/JUL_1_S9_host_removed_R1.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/JUL_2_S10_host_removed_R1.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/JUL_3_S11_host_removed_R1.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/JUL_5_S12_host_removed_R1.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/SEP_1_S13_host_removed_R1.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/SEP_2_S14_host_removed_R1.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/SEP_3_S15_host_removed_R1.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/SEP_4_S16_host_removed_R1.fastq.gz"
        ],
        left reads: [
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/APR_1_S5_host_removed_R2.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/APR_2_S6_host_removed_R2.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/APR_3_S7_host_removed_R2.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/APR_4_S8_host_removed_R2.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/JAN_2_S1_host_removed_R2.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/JAN_3_S2_host_removed_R2.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/JAN_4_S3_host_removed_R2.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/JAN_5_S4_host_removed_R2.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/JUL_1_S9_host_removed_R2.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/JUL_2_S10_host_removed_R2.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/JUL_3_S11_host_removed_R2.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/JUL_5_S12_host_removed_R2.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/SEP_1_S13_host_removed_R2.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/SEP_2_S14_host_removed_R2.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/SEP_3_S15_host_removed_R2.fastq.gz",
                "/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/SEP_4_S16_host_removed_R2.fastq.gz"
        ]

      },
    ]
```


```bash

#!/usr/bin/env bash
#SBATCH -A seabioz
#SBATCH -p bigmem
#SBATCH --reservation=seabioz
#SBATCH --mem=1200GB
#SBATCH --job-name=spades_nohost
#SBATCH --cpus-per-task 40
#SBATCH -o %x-%j.out 
#SBATCH -e %x-%j.err
#SBATCH --mail-user coralie.rousseau@sb-roscoff.fr
#SBATCH --mail-type ALL


module load spades/3.15.5

R1=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/*R1*.fastq.gz
R2=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/05_BOWTIE2/*R2*.fastq.gz
yaml_file=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/04_COASSEMBLY/forward_reverse.yaml

spades.py --meta --dataset forward_reverse.yaml -k 21,33,55,77,99,127 -m ${SLURM_MEM_PER_NODE} -t ${SLURM_CPUS_PER_TASK} -o metaspades_assembly 

```
