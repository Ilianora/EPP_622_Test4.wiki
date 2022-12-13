# Salmon

Let's make a new directory for our salmon analysis. This assumes you're starting in `/lustre/isaac/proj/UTK0208/test4/analysis/<yourusername>/`.

```
mkdir 3_salmon
cd 3_salmon
```

We'll have to link our files over again. Remember, we need both our samples and indexed files here.

```
ln -s ../2_star/*fastq .
ln -s ../2_star/*fa .
```

Now, let's prepare our SBATCH submission. 

```
touch mapsalmon.sh
nano mapsalmon.sh
```

We're going to paste the following into our script:

```
#!/bin/bash
#SBATCH -J salmon
#SBATCH --nodes=1
#SBATCH --ntasks=4
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 02:00:00
#SBATCH --mem-per-cpu=8G

time \
for fq in *fastq
do
sample=$(basename $fq ".fastq")
/lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
quant \
-i ../../../../raw_data/salmon_transcripts_index \
-l A \
-r ${fq} \
--validateMappings \
-o ${sample} \
--threads 4
done
```