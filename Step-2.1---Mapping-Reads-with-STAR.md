# Mapping Reads with STAR

We are going to `ssh` into ISAAC first.

```
ssh <yourusername>@login.isaac.utk.edu
```

Then, we'll navigate to the test directory.

```
cd /lustre/isaac/proj/UTK0208/test4/analysis/<yourusername>
```

Once we're in your test directory, we'll make a directory for our STAR analysis.

```
mkdir 2_star
cd 2_star
```

Now, let's soft link the test files over. We can check that all of our files linked appropriately with a `ls`.

```
ln -s ../../../raw_data/*fastq .
ls -lh
```

## Index the Genome with STAR

From here, we need to have an indexed genome. In our case, we already have one that works. However, for future reference, if you ever needed the code, it's found below: 

> ```
> #!/bin/bash
> #SBATCH -J star-index
> #SBATCH --nodes=1
> #SBATCH --ntasks=1
> #SBATCH -A ISAAC-UTK0208
> #SBATCH -p condo-epp622
> #SBATCH -q condo
> #SBATCH -t 00:30:00
> #SBATCH --mem-per-cpu=16G
>
> module load star
>
> STAR \
> --runMode genomeGenerate \
> --genomeDir STAR_idx \
> --genomeFastaFiles Ppersica_298_v2.0.fa \
> --runThreadN 1 \
> --genomeSAindexNbases 11 \
> --sjdbGTFfile Ppersica_298_v2.1.gene_exons.gff3 \
> --sjdbGTFtagExonParentTranscript Parent \
> --sjdbOverhang 149
> ```

## Mapping with STAR

We're going to create a file that contains our script in it to submit to ISAAC. 

```
touch mapstar.sh
nano mapstar.sh
```

We're going to put the following information into our .sh file:

```
#!/bin/bash
#SBATCH -J star-map
#SBATCH --nodes=1
#SBATCH --ntasks=8
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 02:00:00
#SBATCH --mem-per-cpu=8G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=<yourusername>@utk.edu

module load star

time \
for fq in *fastq
do
sample=$(basename $fq ".fastq")
STAR \
--genomeDir /lustre/isaac/proj/UTK0208/rnaseq/raw_data/STAR_gtf_idx \
--runThreadN 8 \
--readFilesIn $fq \
--outFileNamePrefix ${sample}. \
--outSAMtype BAM SortedByCoordinate \
--quantMode GeneCounts
done
```

The flags specified above mean the following:
> * `--genomeDir` is the directory of our reference indexed genome
> * `--runThreadN` is the number of threads
> * `--readFilesIn` are the file names that we'd like to run
> * `--outFileNamePrefix` tells STAR how to name the files when it's finished mapping
> * `--outSAMtype` tells the file format to output and how we want it organized
> * `--quantMode` is an additional parameter where we specified here that we wanted the counts of genes

Once we get the outputs from this, you can the do the following to figure out some information about your files:

```
cat <filename>.Log.final.out
```

In this file, we'll see several parameters describing how well our reads mapped and information about our reads. Below I have included a way to use `grep` to get these numbers printed out alongside the sample IDs.

```
grep 'Number of input reads' *Log.final.out
grep 'Uniquely mapped reads number' *Log.final.out
grep 'Uniquely mapped reads %' *Log.final.out
grep '% of reads mapped to multiple loci' *Log.final.out
grep '% of reads mapped to too many loci' *Log.final.out
grep '% of reads unmapped: too many mismatches' *Log.final.out
grep '% of reads unmapped: too short' *Log.final.out
grep '% of reads unmapped: other' *Log.final.out
grep '% of chimeric reads' *Log.final.out
```

What if we're interested in certain genes? I have code below using `grep` again to pull out the information from a specific file. Importantly, this does not include column headers. You can review STAR documentation to understand what exactly this is doing, but essentially the first column of numbers (technically the second column) is what I'm interested in - the number of reads mapped regardless of strand.

```
grep 'Prupe.6G364900' *.ReadsPerGene.out.tab
grep 'Prupe.1G531100' *.ReadsPerGene.out.tab
grep 'Prupe.1G531400' *.ReadsPerGene.out.tab
grep 'Prupe.1G549600' *.ReadsPerGene.out.tab
```