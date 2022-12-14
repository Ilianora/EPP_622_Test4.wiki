# Salmon

Let's make a new directory for our salmon analysis. This assumes you're starting in `/lustre/isaac/proj/UTK0208/test4/analysis/<yourusername>/`.

```
mkdir 3_salmon
cd 3_salmon
```

We'll have to link our files over again. 

```
ln -s ../2_star/*fastq .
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
-i ../../../../rnaseq/raw_data/salmon_transcripts_index/ \
-l A \
-r ${fq} \
--validateMappings \
-o ${sample} \
--threads 4
done
```

The flags mean the following when running Salmon:
> * `-i` is where our indexed files are located
> * `-l` is telling Salmon what types of files we have
> * `-r` is telling Salmon that we don't have read 1 and read 2, just this single file
> * `--validateMappings` is the mapping strategy (now the default in Salmon 1.9.0)
> * `-o` is our output sample name
> * `--threads` is the number of threads to use

Then, we use `ctrl+x` to exit nano, select `y` to save, and then we will run the script.

```
sbatch mapsalmon.sh
```

We can check the queue by typing...

```
squeue -p condo-epp622
```

To grep the mapping information from the Salmon output file, I wrote a for loop to pull it out.

```
for fq in *fastq
do
sample=$(basename $fq ".fastq")
echo "COMPLETED ${sample}"
grep 'Number of mappings discarded because of alignment score' ${sample}/logs/salmon_quant.log
grep 'Number of fragments entirely discarded because of alignment score' ${sample}/logs/salmon_quant.log
grep 'Number of fragments discarded because they are best-mapped to decoys' ${sample}/logs/salmon_quant.log
grep 'Number of fragments discarded because they have only dovetail (discordant) mappings to valid targets' ${sample}/logs/salmon_quant.log
grep 'Mapping rate' ${sample}/logs/salmon_quant.log
done
```

To pull out genes of interest, I wrote a for loop to pull out the names of the files and then go into the folders to pull out the information from the quant.sf file that Salmon outputs.

```
for fq in *fastq
do
sample=$(basename $fq ".fastq")
echo "COMPLETED ${sample}"
grep 'Prupe.6G364900.1' ${sample}/quant.sf
grep 'Prupe.1G531100.1' ${sample}/quant.sf
grep 'Prupe.1G531100.2' ${sample}/quant.sf
grep 'Prupe.1G531400.1' ${sample}/quant.sf
grep 'Prupe.1G549600.1' ${sample}/quant.sf
grep 'Prupe.1G549600.2' ${sample}/quant.sf
grep 'Prupe.1G549600.3' ${sample}/quant.sf
done
```