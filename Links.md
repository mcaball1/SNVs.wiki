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
