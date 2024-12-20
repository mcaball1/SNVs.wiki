## Identifying SNVs in the cultivars ##


### First addmegroups ###

This code was directly placed in the terminal:

```
picard AddOrReplaceReadGroups \
  -INPUT Staton_RS_S247_L004.sorted.bam \
  -OUTPUT Staton_RS_S247_L004_with_RG.bam \
  -RGSM Staton_RS_S247_L004 \
  -RGLB Staton_RS_S247_L004 \
  -RGPL ILLUMINA \
  -RGPU Staton_RS_S247_L004
```

### When the ```RG.bam``` files were created we can star creating the ```.g.vcf``` files ###

```
#!/bin/bash
#SBATCH -J gatk4
#SBATCH --nodes=1
#SBATCH --ntasks=2
#SBATCH --cpus-per-task=2
#SBATCH --mem=30G
#SBATCH -A ISAAC-UTK0318
#SBATCH -p long
#SBATCH -q long
#SBATCH -t 96:00:00
#SBATCH --mail-type=BEGIN,FAILED,END
#SBATCH --mail-user=mcaball1@utk.edu
eval "$(conda shell.bash hook)"
conda activate gatk

gatk --java-options "-Xms25G -Xmx25G -XX:+UseParallelGC -XX:ParallelGCThreads=2" \
    HaplotypeCaller \
    -R Ccanadensis_705_V3.0.fa \
    -I Staton_FT.sorted_with_RG.bam \
    -O Staton_FT.g.vcf \
    --native-pair-hmm-threads 2 \
    --smith-waterman FASTEST_AVAILABLE \
    -ERC GVCF
```

### Now we can combine the ```.g.vcf``` files ###

```
#!/bin/bash
#SBATCH -J gatk4
#SBATCH --nodes=1
#SBATCH --ntasks=2
#SBATCH --cpus-per-task=2
#SBATCH --mem=30G
#SBATCH -A ISAAC-UTK0318
#SBATCH -p long
#SBATCH -q long
#SBATCH -t 96:00:00
#SBATCH --mail-type=BEGIN,FAILED,END
#SBATCH --mail-user=mcaball1@utk.edu

eval "$(conda shell.bash hook)"
conda activate gatk

gatk --java-options "-Xms25G -Xmx25G -XX:+UseParallelGC -XX:ParallelGCThreads=2" \
CombineGVCFs \
-R Ccanadensis_705_V3.0.fa \
--variant GVCF_COMBINED.list \
-O Ccanadensis_combined.g.vcf
```

### GenotypeGVCFs ###

```
conda activate gatk
```

```
gatk --java-options "-Xms25G -Xmx25G -XX:+UseParallelGC -XX:ParallelGCThreads=2" \
> GenotypeGVCFs \
> -R Ccanadensis_705_V3.0.fa \
> -V Ccanadensis_combined.g.vcf \
> -O Ccanadensis_combined.vcf
```

```
spack load bcftools

bcftools stats Ccanadensis_combined.vcf > Ccanadensis_combined.vcf.stats.txt

less Ccanadensis_combined.vcf.stats.txt
```

> > Results
> > > Number of SNPs: 7,809,885

> > > Number of Indels: 1,274,316


### Filtering ###

```
gatk --java-options "-Xms25G -Xmx25G -XX:+UseParallelGC -XX:ParallelGCThreads=2" \
VariantFiltration \
-R Ccanadensis_705_V3.0.fa \
-V Ccanadensis_combined.vcf \
-O Ccanadensis_filteredGATK.vcf \
--filter-name "QD_filter" --filter-expression "QD < 2.0" \
--filter-name "FS_filter" --filter-expression "FS > 60.0" \
--filter-name "MQ_filter" --filter-expression "MQ < 40.0" \
--filter-name "SOR_filter" --filter-expression "SOR > 4.0" \
--filter-name "MQRankSum" --filter-expression "MQRankSum < -12.5" \
--filter-name "ReadPosRankSum" --filter-expression "ReadPosRankSum < -8.0"
```

```
module load bcftools
```

```
bcftools stats -f "PASS,." Ccanadensis_filteredGATK.vcf > Ccanadensis_filteredGATK.vcf.stats.txt

grep 'number of SNPs:' *stats.txt

grep 'number of indels:' *stats.txt

```
> > Results
> > > Number of SNPs: 5,844,404

> > > Number of indels: 1,035,031


## Identifying SNVs in the QTL regions ##

### SNVs ###

first compress the file

```
bgzip -c Ccanadensis_filteredGATK.vcf > Ccanadensis_filteredGATK.vcf.gz
```

then index it

```
tabix -p vcf Ccanadensis_filteredGATK.vcf.gz
```

to view how many SNVs are in the regions this command was used:

```
module load bcftools


bcftools view -r Chr03:38376744-38442126,Chr06:38174529-41323323 Ccanadensis_filteredGATK.vcf.gz > Ccanadensis_filtered_QTL_SNVs.vcf

grep -v '^#' Ccanadensis_filtered_QTL_SNVs.vcf | wc -l
```
To view SNPs and indels

```
bcftools view -v snps Ccanadensis_filtered_QTL_SNVs.vcf > Ccanadensis_filtered_QTL_SNVs_only_snps.vcf

grep -v '^#' Ccanadensis_filtered_QTL_SNVs_only_snps.vcf | wc -l
```

```
bcftools view -v indels Ccanadensis_filtered_QTL_SNVs.vcf > Ccanadensis_filtered_QTL_SNVs_only_indels.vcf

grep -v '^#' Ccanadensis_filtered_QTL_SNVs_only_indels.vcf | wc -l
```

> > Results
> > > Number of SNVs: 33,894
> > > > Number of SNPs: 26,189

> > > > Number of indels: 7,965


To view SNVs in each QTL region

```
bcftools view -r Chr03:38376744-38442126 Ccanadensis_filteredGATK.vcf.gz | grep -v '^#' | wc -l


bcftools view -r Chr06:38174529-41323323 Ccanadensis_filteredGATK.vcf.gz | grep -v '^#' | wc -l
```
> > Results
> > > Number of SNVs in QTL region Chr03:38376744-38442126: 1,583

> > > Number of SNVs in QTL region Chr06:38174529-41323323: 32,311


## snpEff ##

### Building a database ###

```
nano snpEff.config

```
Use command ```control + W``` and ```control + V``` to go to the bottom of the file and write the entry for the new database

It should look like this:
```
# Cercis canadensis
Ccanadensis705.genome : Cercis canadensis

```

Run this command to build the database:

```
java -jar snpEff.jar build -dataDir /lustre/isaac/proj/UTK0318/final_project/analysis/mcaball1/snpEff -gff3 -v Ccanadensis705
```

And this for annotating variants:

```
java -jar snpEff.jar -dataDir /lustre/isaac/proj/UTK0318/final_project/analysis/mcaball1/snpEff -v Ccanadensis705 input.vcf > annotated.vcf
```

> > > Be careful if your files are not in the right place the command won't run, I had to create two directories one called ```mkdir Ccanadensis705``` that had the annotated genes and the other one called ```mkdir genomes``` that had the fasta file and snpEff only runs the exon gene files with this name ```genes.gff``` and the fasta file had to had this name to run ```Ccanadensis705.fa```.


