
## Prep
Prepare reference genome. We just need to get a tsv file of contig lengths from the fai file.  I have already done this in `/lustre/isaac24/proj/UTK0505/module3_data`
```
cut -f1,2 AppSpring_Hap1_Chr9.fasta.fai > AppSpring_Hap1_Chr9.contigLens.tsv
```

Next prepare the gff3 of genes by sorting, compressing and indexing with tabix. I have already done this in `/lustre/isaac24/proj/UTK0505/module3_data`.
```
conda activate svs
module load htslib
(
  grep '^#' AppSpring_Hap1_Chr9.genes.gff3
  grep -v '^#' AppSpring_Hap1_Chr9.genes.gff3 | LC_ALL=C sort -t $'\t' -k1,1 -k4,4n -k5,5n
) > AppSpring_Hap1_Chr9.genes.sorted.gff3
conda install tabix 
bgzip -f AppSpring_Hap1_Chr9.genes.sorted.gff3
tabix -f -p gff AppSpring_Hap1_Chr9.genes.sorted.gff3.gz
```

## run Ensembl VEP

Install ensembl-vep with conda
```
conda create -n vep ensembl-vep perl-dbi bcftools tabix
conda activate vep
```

Set up
```
mkdir 04_vep
```
Now lets get only our 'PASS' variants from the cuteSV lab and index them .
```
bcftools view -f PASS ../03_cutesv/CherBrave3.vcf -O z -o CherBrave3.PASS.vcf.gz
tabix -f -p vcf CherBrave3.PASS.vcf.gz
```

Now we can run VEP through slurm
```
vep \
    --input_file CherBrave3.PASS.vcf.gz \
    --output_file CherBrave3.PASS.VEP.vcf.gz \
    --vcf --compress_output bgzip --force_overwrite \
    --fasta /lustre/isaac24/proj/UTK0505/module3_data/AppSpring_Hap1_Chr9.fasta \
    --gff /lustre/isaac24/proj/UTK0505/module3_data/AppSpring_Hap1_Chr9.genes.sorted.gff3.gz \
    --distance 1000 \
    --fork "${SLURM_CPUS_PER_TASK}"

tabix -f -p vcf CherBrave3.PASS.VEP.vcf.gz
```








We are now going to use a container to run vep
```
apptainer --version
apptainer pull --name vep.sif docker://ensemblorg/ensembl-vep



apptainer exec containers/ensembl-vep_116.sif vep --help | head
```