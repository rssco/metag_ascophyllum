# METAG2METABO

```bash
#!/usr/bin/env bash
for i in *; do mv $i ${i%.fna}.fa; done
```

Contigs name in some fasta files are too long, contig id+length are mergee. I put letter do change name   
```bash
#!/usr/bin/env bash
number_to_letters() {
    local num=$1
    local letters=""
    while [ $num -gt 0 ]; do
        rem=$(( (num - 1) % 26 ))
        letters=$(printf "\x$(printf %x $((65 + rem)))")$letters
        num=$(( (num - 1) / 26 ))
    done
    echo "$letters"
}

counter=1
> correspondance.txt  # Réinitialise le fichier de correspondance

for i in *_*_*_*.fa; do
    fa_file="${i}"
    base_name="${i%-contigs.fa}"                # Retire l'extension .fa
    output_file="${base_name}-contigs_mod.fa"
    prefix="${base_name}_"              # C'est ça qu'on va remplacer

    letter_prefix=$(number_to_letters $counter)

    # Modifier les headers
    awk -v pfx="$prefix" -v ltr="$letter_prefix" '
        /^>/ { sub(">"pfx, ">"ltr"_"); print; next }
        { print }
    ' "$fa_file" > "$output_file"

    echo "$i -> $letter_prefix" >> correspondance.txt

    counter=$((counter + 1))
done
```

Still too long for some... remove "MAG"
```bash
#!/usr/bin/env bash
#In 01_MAGS
for i in *.fa; do cat $i | sed "s/MAG_//g" > ${i%-contigs.fa}-contigs_mod.fa; done 
rm *-contigs.fa
for i in *-contigs_mod.fa; do mv $i ${i%-contigs_mod.fa}-contigs.fa; done
```

```bash
#!/usr/bin/env bash
#!/usr/bin/env bash
#SBATCH --job-name=prokka
#SBATCH --partition long
#SBATCH --mem 30G
#SBATCH --cpus-per-task 20
#SBATCH -o %x-%j.out 
#SBATCH -e %x-%j.err
#SBATCH --mail-user coralie.rousseau@sb-roscoff.fr
#SBATCH --mail-type ALL
#SBATCH --array 1-242


module load prokka/1.14.6

input=$(ls /shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/09_METAG2METABO/01_MAGS/*.fa | awk "NR==$SLURM_ARRAY_TASK_ID")  
output=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/09_METAG2METABO/02_PROKKA

prokka ${input} --outdir ${output}/$(basename ${input%-contigs.fa}) --prefix $(basename ${input%-contigs.fa})
```

/!\ M2M requires to have gbk + fasta files in the same folder + having "Genus species" and "db_ref" in the GBK files. 
```bash
#!/usr/bin/env bash
srun --pty bash
#in 02_PROKKA
for i in *; do mkdir ../03_GFF/$i ; done
for i in *; do cp $i/${i}.gbk ../03_GFF/$i/ ; done

#in 01_MAGs
for i in *.fa; do cp $i ../03_GFF/${i%-contigs.fa}/$i ; done

#For bacteria but for the two fungi change for taxon:4751
#in 03_GBK
for i in * ; do cat $i/$i.gbk | sed "s/\"Genus species\"/\"Genus species\"\n                     \/db_xref=\"taxon:2\"/g" > $i/${i}_mod.gbk; done 

for i in *; do rm $i/$i.gbk; done
for i in *; do mv $i/${i}_mod.gbk $i/${i%_mod.gbk}.gbk; done
```

M2M
```bash
#!/usr/bin/env bash
#!/usr/bin/env bash
#SBATCH --job-name=m2m
#SBATCH --partition long
#SBATCH --mem 30G
#SBATCH --cpus-per-task 8
#SBATCH -o %x-%j.out 
#SBATCH -e %x-%j.err
#SBATCH --mail-user coralie.rousseau@sb-roscoff.fr
#SBATCH --mail-type ALL


module load blast

path=/shared/projects/seabioz/
gbk=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/09_METAG2METABO/03_GFF/
output=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/09_METAG2METABO/04_RECON_METABOLIC_NETWORKS/
seed_water=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/09_METAG2METABO/04_RECON_METABOLIC_NETWORKS/seeds_seawater_artefact_modified.sbml
ascophyllum=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/09_METAG2METABO/04_RECON_METABOLIC_NETWORKS/a_nodosum_metabo_metacyc26_original.sbml
out_cscope=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/09_METAG2METABO/05_CSCOPE/
out_addedvalue=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/09_METAG2METABO/06_ADDEDVALUE
out_mincom=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/09_METAG2METABO/07_MINCOM
target=/shared/projects/seabioz/finalresult/05_NOVASEQ_METAGENOMES/09_METAG2METABO/06_ADDEDVALUE/community_analysis/targets.sbml

## STEP 1
singularity run -B ${path}:${path} m2m.sif m2m recon -g ${gbk} -o ${output} -c 8 --clean --noorphan 

## STEP 2
singularity run -B ${path}:${path} m2m.sif m2m cscope -n ${output}/sbml/ -s ${seed_water} -m ${ascophyllum} -o ${out_cscope}

## STEP 3
singularity run -B ${path}:${path} m2m.sif m2m addedvalue  -n ${output}/sbml/ -s ${seed_water} -m ${ascophyllum} -o ${out_addedvalue}

## STEP 4
singularity run -B ${path}:${path} m2m.sif m2m mincom -n ${output}/sbml/ -s ${seed_water} -m ${ascophyllum} -t ${target} -o ${out_mincom}

```

# Holointeract


remove pair for holointeract
```bash
#!/usr/bin/env bash
awk 'BEGIN { FS=OFS="\t" }

NR==1 {
    for (i=2; i<=NF; i++) {

        split($i, parts, "-")
        left  = substr(parts[1], 2)
        right = substr(parts[2], 2)

        # ignorer les comparaisons identiques (ex: AM4q-AM4q)
        if (left == right) continue

        # clé canonique (ordre indépendant)
        if (left < right)
            key = left "|" right
        else
            key = right "|" left

        # garder uniquement la première occurrence
        if (!(key in seen)) {
            keep[i] = 1
            seen[key] = 1
        }
    }

    keep[1] = 1   # toujours garder la première colonne
}

{
    line = $1
    for (i=2; i<=NF; i++) {
        if (keep[i]) line = line OFS $i
    }
    print line
}
' matrix_Coralie_v1_02122025.tsv > filtered_tabulated.txt
```

change number for heatmap 
```r
#!/usr/bin/env bash
tab <- read.table("Desktop/matrix_Coralie_v2_04122025.txt", sep="\t", header=TRUE, row.names = 1)
asco <- tab %>% dplyr::select(matches("Asco-*")) %>% mutate(across(everything(), ~ replace(., .==3, 2)))

ss_asco <- tab %>% dplyr::select(!matches("Asco-*")) %>% mutate(across(everything(), ~ replace(., .==2, 3)))

all <- cbind(asco, ss_asco)

write.table(all, "Desktop/matrix_Coralie_v3_05122025.tsv", sep="\t", quote=FALSE)

```

check quality 
```r
#!/usr/bin/env bash
cor <- read.table("Documents/ownCloud/19_Metagenomes/03_Holointeract/05_Mag_common_correspondance.csv", sep=",", header = TRUE)
reactions <-  read.table("Documents/ownCloud/19_Metagenomes/03_Holointeract/06_Number_reactions_genes_all_mags_m2m.csv", sep=",", header = TRUE)
tax <-  read.table("Documents/ownCloud/19_Metagenomes/01_Tables/09_asv_mag_correspondance_modules.tsv", sep="\t", header = TRUE)

colnames(tax)[4] <- "species"
tax %<>% dplyr::select(species,Total_length_MAG, Completion_MAG, Taxonomy_MAG)
tax %<>% separate(Taxonomy_MAG, c("Kingdom","Phylum","Class","Order","Family","Genus"),sep=";",convert=TRUE)

merged <- merge(cor, reactions, by="species")
merged2 <- merge(merged, tax, by="species")

write.table(merged, "Documents/ownCloud/19_Metagenomes/03_Holointeract/08_common_mag_number_genes_m2m.csv", sep = ";", quote=FALSE)
```
