### Crear el script de descarga
`nano descargas_genomas.sh`

```bash
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 1
#SBATCH -t 2:00:00
#SBATCH -o salida_descarga_genoma.out
#SBATCH -e error_descarga_genoma.err

DIR_ORIG=/home/bio.pt/data/marianarozor/proyecto/originalgenoma
DIR_ARCHIV=/home/bio.pt/data/marianarozor/proyecto/archivos

wget -c -O "$DIR_ORIG/toxo_TGA4_genome.fa.gz" "https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/006/565/GCF_000006565.2_TGA4/GCF_000$
wget -c -O "$DIR_ORIG/toxo_TGA4.gtf.gz" "https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/006/565/GCF_000006565.2_TGA4/GCF_000006565$
wget -c -O "$DIR_ORIG/mouse_GRCm39.fa.gz" "https://ftp.ensembl.org/pub/release-115/fasta/mus_musculus/dna/Mus_musculus.GRCm39.dna.pr$
wget -c -O "$DIR_ORIG/mouse_GRCm39_v115.gtf.gz" "https://ftp.ensembl.org/pub/release-115/gtf/mus_musculus/Mus_musculus.GRCm39.115.gt$

cp "$DIR_ORIG/toxo_TGA4_genome.fa.gz" "$DIR_ARCHIV/"
cp "$DIR_ORIG/toxo_TGA4.gtf.gz" "$DIR_ARCHIV/"
cp "$DIR_ORIG/mouse_GRCm39.fa.gz" "$DIR_ARCHIV/"
cp "$DIR_ORIG/mouse_GRCm39_v115.gtf.gz" "$DIR_ARCHIV/"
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

