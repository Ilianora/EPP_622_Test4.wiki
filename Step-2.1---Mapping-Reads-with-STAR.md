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

Now, let's soft link the test files over as well as our indexed files. 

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

> module load star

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

```
#!/bin/bash
#SBATCH -J star-map
#SBATCH --nodes=1
#SBATCH --ntasks=2
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 00:30:00
#SBATCH --mem-per-cpu=8G

module load star

STAR \
--genomeDir /lustre/isaac/proj/UTK0208/rnaseq/raw_data/STAR_idx \
--runThreadN 2 \
--readFilesIn EarlyBlommingRep1_1.fastq.gz EarlyBlommingRep1_2.fastq.gz \
--readFilesCommand zcat \
--outFileNamePrefix EarlyBlommingRep1 \
--outSAMtype BAM SortedByCoordinate
```