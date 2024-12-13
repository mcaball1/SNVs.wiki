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
gatk --java-options "-Xms25G -Xmx25G -XX:+UseParallelGC -XX:ParallelGCThreads=2" \
CombineGVCFs \
-R Ccanadensis_705_V3.0.fa \
--variant GVCF_COMBINED.list \
-O Ccanadensis_combined.g.vcf
```