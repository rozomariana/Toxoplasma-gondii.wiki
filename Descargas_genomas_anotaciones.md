### Crear el script de descarga
`nano descargas_genomas.sh`

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 1
#SBATCH -t 1:00:00
#SBATCH -o salida_descarga_genoma.out
#SBATCH -e error_descarga_genoma.err

DIR_ORIG=/home/bio.pt/data/marianarozor/proyecto/originalgenoma
DIR_ARCHIV=/home/bio.pt/data/marianarozor/proyecto/archivos

wget -c -P "$DIR_ORIG" "https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/006/565/GCF_000006565.2_TGA4/GCF_000006565.2_TGA4_genomic.fna.gz"
wget -c -P "$DIR_ORIG" "https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/006/565/GCF_000006565.2_TGA4/GCF_000006565.2_TGA4_genomic.gtf.gz"
wget -c -P "$DIR_ORIG" "https://ftp.ensembl.org/pub/release-115/fasta/mus_musculus/dna/Mus_musculus.GRCm39.dna.primary_assembly.fa.gz"
wget -c -P "$DIR_ORIG" "https://ftp.ensembl.org/pub/release-115/gtf/mus_musculus/Mus_musculus.GRCm39.115.gtf.gz"

cp "$DIR_ORIG/GCF_000006565.2_TGA4_genomic.fna.gz" "$DIR_ARCHIV/"
cp "$DIR_ORIG/GCF_000006565.2_TGA4_genomic.gtf.gz" "$DIR_ARCHIV/"
cp "$DIR_ORIG/Mus_musculus.GRCm39.dna.primary_assembly.fa.gz" "$DIR_ARCHIV/"
cp "$DIR_ORIG/Mus_musculus.GRCm39.115.gtf.gz" "$DIR_ARCHIV/"
```

---

### Explicación: Los gemomas descargados (2026):

1. **Toxoplasma TGA4** descargados de [ToxoDB.org](https://toxodb.org/toxo/app/record/dataset/DS_51d58c3848) bajo la versión publicada 2013-08-02 y actualizada 2024-05-07: [GCF_000006565.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000006565.2/)

2. **Mus_musculus.GRCm39.113** ultima version 2025-07-07 [Mus_musculus](https://ftp.ensembl.org/pub/release-115/fasta/mus_musculus/dna/Mus_musculus.GRCm39.dna.primary_assembly.fa.gz) y [gtf](https://ftp.ensembl.org/pub/release-115/gtf/mus_musculus/)

---

### Ejecución y descompresión

```bash
nohup bash descargas_genomas.sh &
tail -f nohup.out
gunzip *.gz
```
