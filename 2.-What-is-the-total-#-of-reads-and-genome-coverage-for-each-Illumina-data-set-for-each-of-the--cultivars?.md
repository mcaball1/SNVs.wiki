## Fastqc and Multiqc ##


Fastqc
```
#!/bin/bash
#SBATCH -J flye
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

Multiqc

```
multiqc .
```

```
scp mcaball1@login.isaac.utk.edu://lustre/isaac/proj/UTK0318/final_project/analysis/mcaball1/fastqc/multiqc_report.html . 
```


