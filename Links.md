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
#!/bin/bash
#SBATCH -J readsgenome
#SBATCH --nodes=1
#SBATCH --cpus-per-task=16
#SBATCH -A ISAAC-UTK0318
#SBATCH -p campus
#SBATCH -q campus
#SBATCH -t 24:00:00
#SBATCH --mem=80G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=mcaball1@utk.edu

GENOME_REF="Ccanadensis_705_V3.0.fa"

if [ ! -f "$GENOME_REF" ]; then
    echo "Error: Genome reference file $GENOME_REF not found!"
    exit 1
fi

GENOME_SIZE=$(seqkit stats --all "$GENOME_REF" | awk 'NR==2 {print $5}')
echo "Genome size: $GENOME_SIZE bp"

OUTPUT_FILE="read_coverage_report.txt"
echo -e "Sample\tTotal Reads\tAvg Read Length\tCoverage" > $OUTPUT_FILE

for R1 in *_R1.fastq.gz; do
    R2=${R1/_R1/_R2}

    if [ ! -f "$R2" ]; then
        echo "Error: Matching R2 file for $R1 not found. Skipping..."
        continue
    fi

    STATS_R1=$(seqkit stats --all "$R1" | awk 'NR==2 {print $4, $6}')  # Reads, Avg Length
    STATS_R2=$(seqkit stats --all "$R2" | awk 'NR==2 {print $4, $6}')

    READS_R1=$(echo $STATS_R1 | cut -d ' ' -f 1)
    AVG_LEN_R1=$(echo $STATS_R1 | cut -d ' ' -f 2)
    READS_R2=$(echo $STATS_R2 | cut -d ' ' -f 1)
    AVG_LEN_R2=$(echo $STATS_R2 | cut -d ' ' -f 2)

    TOTAL_READS=$((READS_R1 + READS_R2))
    AVG_LEN=$(( (AVG_LEN_R1 + AVG_LEN_R2) / 2 ))


    TOTAL_BASES=$((TOTAL_READS * AVG_LEN))
    COVERAGE=$(echo "scale=2; $TOTAL_BASES / $GENOME_SIZE" | bc)

    SAMPLE_NAME=${R1/_R1.fastq.gz/}

    echo -e "$SAMPLE_NAME\t$TOTAL_READS\t$AVG_LEN\t${COVERAGE}x" >> $COVERGARE_OUTPUT_FILE
done

echo "Coverage calculation complete. Results saved in $COVERAGE_OUTPUT_FILE."
```