```
curl --cookie jgi_session=/api/sessions/df1b5986c95021a5aca18e693feb54a0 --output download.20241114.143939.zip -d "{\"ids\":{\"Phytozome-705\":[\"64090963b335b1a5dc92686e\",\"64090964b335b1a5dc92687a\",\"64090963b335b1a5dc926866\"]}}" -H "Content-Type: application/json" https://files-download.jgi.doe.gov/filedownload/
```

```
curl --cookie jgi_session=/api/sessions/df1b5986c95021a5aca18e693feb54a0 --output download.20241114.144041.zip -d "{\"ids\":{\"Phytozome-705\":[\"64090963b335b1a5dc92686e\",\"64090964b335b1a5dc92687a\",\"64090963b335b1a5dc926866\"]}}" -H "Content-Type: application/json" https://files-download.jgi.doe.gov/filedownload/
```

```
#!/bin/bash
#SBATCH -J fastqc
#SBATCH --nodes=1
#SBATCH --cpus-per-task=16
#SBATCH -A ISAAC-UTK0318
#SBATCH -p campus
#SBATCH -q campus
#SBATCH -t 24:00:00
#SBATCH --mem=80G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=mcaball1@utk.edu

eval "$(conda shell.bash hook)"
conda activate fastqc

input_dir="/lustre/isaac/proj/UTK0318/final_project/analysis/mcaball1"
output_dir="/lustre/isaac/proj/UTK0318/final_project/analysis/mcaball1/fastqc"

for file in "$input_dir"/*.fastq.gz; do
    if [[ -f "$file" ]]; then
        echo "Running FastQC on $file..."
        fastqc "$file" -o "$output_dir" --threads 16
    else
        echo "No .fastq.gz files found in $input_dir."
    fi
done
```


```
Last login: Tue Nov 19 12:44:49 on ttys000
alejandracaballeroaragon@aardvark-d8hbs ~ % ssh mcaball1@login.isaac.utk.edu
* * * * * * * * * * W A R N I N G * * * * * * * * * *

This computer system is the property of the University of Tennessee. It is for authorized use only.  By using this system, all users acknowledge notice of, and agree to comply with, the University's Acceptable Use of Information Technology Resources Policy ("AUP").  The AUP is available at https://tiny.utk.edu/aup.  Unauthorized or improper use of this system may result in administrative disciplinary action, civil charges/criminal penalties, and/or other sanctions as set forth in the University's AUP. By continuing to use this system you indicate your awareness of and consent to these terms and conditions of use.

If you are physically located in the European Union, you may have additional rights per the GDPR. Visit the web site https://dataprivacy.utk.edu for more information.

LOG OFF IMMEDIATELY if you do not agree to the conditions stated in this warning.

* * * * * * * * * * * * * * * * * * * * * * * * 
(mcaball1@login.isaac.utk.edu) Password: 
(mcaball1@login.isaac.utk.edu) Duo two-factor login for mcaball1

Enter a passcode or select one of the following options:

 1. Duo Push to XXX-XXX-3514

Passcode or option (1-1): 1
Success. Logging you in...
Last login: Tue Nov 19 12:45:11 2024 from 160.36.229.250
(base) [mcaball1@login1 ~]$ cd /lustre/isaac/proj/UTK0318/
analysis/        dogwood_genome/  mtfinal_project/ reference/       
discula_genome/  final_project/   raw_data/        test3/           
(base) [mcaball1@login1 ~]$ cd /lustre/isaac/proj/UTK0318/final_project/analysis/mcaball1/
(base) [mcaball1@login1 mcaball1]$ ls
Ccanadensis_705_V3.0.fa                  Staton_CF_S246_L004_trimmed_R2.fastq.gz
Ccanadensis_705_V3.0.fa.fai              Staton_CV_S243_L004_trimmed_R1.fastq.gz
Ccanadensis_705_V3.1.gene_exons.gff3     Staton_CV_S243_L004_trimmed_R2.fastq.gz
Ccanadensis_705_V3.1.gene.gff3           Staton_F1_11_S239_L004_trimmed_R1.fastq.gz
CDS.qsh                                  Staton_F1_11_S239_L004_trimmed_R2.fastq.gz
download.20241114.144041.zip             Staton_F1_12_S241_L004_trimmed_R1.fastq.gz
Download_850963_File_Manifest.csv        Staton_F1_12_S241_L004_trimmed_R2.fastq.gz
fastqc                                   Staton_F1_13_S242_L004_trimmed_R1.fastq.gz
gene_exons.txt                           Staton_F1_13_S242_L004_trimmed_R2.fastq.gz
genome_stats.txt                         Staton_FP_S244_L004_trimmed_R1.fastq.gz
lengths.qsh                              Staton_FP_S244_L004_trimmed_R2.fastq.gz
Phytozome                                Staton_FT_S249_L004_trimmed_R1.fastq.gz
scripts                                  Staton_FT_S249_L004_trimmed_R2.fastq.gz
slurm-2690295.out                        Staton_RS_S247_L004_trimmed_R1.fastq.gz
slurm-2693677.out                        Staton_RS_S247_L004_trimmed_R2.fastq.gz
Staton_CF_S246_L004_trimmed_R1.fastq.gz
(base) [mcaball1@login1 mcaball1]$ nano reads_genome_coverage
(base) [mcaball1@login1 mcaball1]$ sbatch reads_genome_coverage.qsh 
Submitted batch job 2705010
(base) [mcaball1@login1 mcaball1]$ squeue --me
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
           2705010    campus readsgen mcaball1  R       0:34      1 ber1415
(base) [mcaball1@login1 mcaball1]$ squeue --me
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
           2705010    campus readsgen mcaball1  R       6:40      1 ber1415
(base) [mcaball1@login1 mcaball1]$ htop
(base) [mcaball1@login1 mcaball1]$ squeue --me
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
           2705010    campus readsgen mcaball1  R      19:16      1 ber1415
(base) [mcaball1@login1 mcaball1]$ nano read
(base) [mcaball1@login1 mcaball1]$ ls
Ccanadensis_705_V3.0.fa               slurm-2705010.out
Ccanadensis_705_V3.0.fa.fai           Staton_CF_S246_L004_trimmed_R1.fastq.gz
Ccanadensis_705_V3.1.gene_exons.gff3  Staton_CF_S246_L004_trimmed_R2.fastq.gz
Ccanadensis_705_V3.1.gene.gff3        Staton_CV_S243_L004_trimmed_R1.fastq.gz
CDS.qsh                               Staton_CV_S243_L004_trimmed_R2.fastq.gz
download.20241114.144041.zip          Staton_F1_11_S239_L004_trimmed_R1.fastq.gz
Download_850963_File_Manifest.csv     Staton_F1_11_S239_L004_trimmed_R2.fastq.gz
fastqc                                Staton_F1_12_S241_L004_trimmed_R1.fastq.gz
gene_exons.txt                        Staton_F1_12_S241_L004_trimmed_R2.fastq.gz
genome_stats.txt                      Staton_F1_13_S242_L004_trimmed_R1.fastq.gz
lengths.qsh                           Staton_F1_13_S242_L004_trimmed_R2.fastq.gz
Phytozome                             Staton_FP_S244_L004_trimmed_R1.fastq.gz
read_coverage_report.txt              Staton_FP_S244_L004_trimmed_R2.fastq.gz
reads_genome_coverage.qsh             Staton_FT_S249_L004_trimmed_R1.fastq.gz
scripts                               Staton_FT_S249_L004_trimmed_R2.fastq.gz
slurm-2690295.out                     Staton_RS_S247_L004_trimmed_R1.fastq.gz
slurm-2693677.out                     Staton_RS_S247_L004_trimmed_R2.fastq.gz
(base) [mcaball1@login1 mcaball1]$ nano reads_genome_coverage.qsh 

  GNU nano 2.9.8                              reads_genome_coverage.qsh                                        


    TOTAL_READS=$((READS_R1 + READS_R2))
    AVG_LEN=$(( (AVG_LEN_R1 + AVG_LEN_R2) / 2 ))


    TOTAL_BASES=$((TOTAL_READS * AVG_LEN))
    COVERAGE=$(echo "scale=2; $TOTAL_BASES / $GENOME_SIZE" | bc)

    SAMPLE_NAME=${R1/_R1.fastq.gz/}

    echo -e "$SAMPLE_NAME\t$TOTAL_READS\t$AVG_LEN\t${COVERAGE}x" >> $COVERGARE_OUTPUT_FILE
done

echo "Coverage calculation complete. Results saved in $COVERAGE_OUTPUT_FILE."
```