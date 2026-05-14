¿Para qué se prepara la referencia?
RSEM no lee el archivo GTF directamente durante el conteo. En la preparación, RSEM extrae las secuencias de los transcritos del archivo FASTA usando las coordenadas del GTF y construye un índice (similar al de STAR, pero para transcritos). Sin este paso, el comando de conteo no sabe qué secuencia corresponde a qué gen.

# RSEM 

```
nano conteos_genes.sh
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH --mem=40G
#SBATCH -t 2-00:00:00
#SBATCH -o salida_rsem.out
#SBATCH -e error_rsem.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load rsem/1.3.3
ROOT_DIR=$(pwd)
GENOME_FA="${ROOT_DIR}/toxo_TGA4_genome.fa"
GTF="${ROOT_DIR}/toxo_TGA4_noRibonoTRNA.gtf"
RSEM_REF_DIR="${ROOT_DIR}/rsem_ref_toxo"
mkdir -p "${RSEM_REF_DIR}"

if [ ! -f "${RSEM_REF_DIR}/ref.transcripts.fa" ]; then
    rsem-prepare-reference \
        --gtf "$GTF" \
        --num-threads 8 \
        "$GENOME_FA" \
        "${RSEM_REF_DIR}/ref"
fi

TRATAMIENTOS=("28DPI" "120DPI")
for trat in "${TRATAMIENTOS[@]}"; do
    for dir_muestra in ${ROOT_DIR}/${trat}/muestra*/; do

        INPUT_DIR="${dir_muestra}/mapeo_only_toxo"
        OUTPUT_DIR="${dir_muestra}/rsem_toxo"

        [ ! -d "${INPUT_DIR}" ] && continue
        mkdir -p "${OUTPUT_DIR}"

        for bam in "${INPUT_DIR}"/*_trans_toxo.bam; do
            [ ! -f "$bam" ] && continue

            line=$(basename "$bam" _trans_toxo.bam)

            rsem-calculate-expression \
                --num-threads 8 \
                --paired-end \
                --strandedness none \
                --bam \
                --no-bam-output \
                --estimate-rspd \
                "$bam" \
                "${RSEM_REF_DIR}/ref" \
                "${OUTPUT_DIR}/${line}"
        done
    done
done
```

```  sbatch conteos_genes.sh ```

# FeatureCounts.

### URGENTE Conteo Exones: (PREGUNTARLÑE A LLA PROFE PORQUE NO ENCUENTRO FEATURECOUNTS O SINO ME VA TOCAR HACER COMO LO PLANEABA CON LSO SCRIPBS DE  DEXSeq porque es e si me sirve para despues para lo de isoformas  pero  la cosa es que no encuentro los scribs.py entonces tampco tengo mucho tiempo para ternminar estos proyectosss.....


```
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH --mem=20G
#SBATCH -t 5:00:00
#SBATCH -o salida_featureCounts.out
#SBATCH -e error_featureCounts.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load subread/2.0.3
ROOT_DIR=$(pwd)
GTF="${ROOT_DIR}/toxo_TGA4_noRibonoTRNA.gtf"
OUTPUT_DIR="${ROOT_DIR}/conteos_exones"
mkdir -p "$OUTPUT_DIR"
TRATAMIENTOS=("28DPI" "120DPI")

for trat in "${TRATAMIENTOS[@]}"; do
    for dir_muestra in ${ROOT_DIR}/${trat}/muestra*/; do

        INPUT_DIR="${dir_muestra}/mapeo_only_toxo"
        [ ! -d "${INPUT_DIR}" ] && continue

        for bam in "${INPUT_DIR}"/*_genomic_toxo.bam; do
            [ ! -f "$bam" ] && continue

            nombre=$(basename "$bam" _genomic_toxo.bam)

            featureCounts \
                -T 8 \
                -p \
                -s 0 \
                -t exon \
                -g gene_id \
                -a "$GTF" \
                -o "${OUTPUT_DIR}/${nombre}_exones.count" \
                "$bam"
        done
    done
done
```


```
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH --mem=20G
#SBATCH -t 5:00:00
#SBATCH -o salida_featureCounts.out
#SBATCH -e error_featureCounts.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load subread/2.0.3

ROOT_DIR=$(pwd)
GTF="${ROOT_DIR}/toxo_TGA4_noRibonoTRNA.gtf"
OUTPUT_DIR="${ROOT_DIR}/conteos_exones"
mkdir -p "$OUTPUT_DIR"

TRATAMIENTOS=("28DPI" "120DPI")

for trat in "${TRATAMIENTOS[@]}"; do
    for dir_muestra in ${ROOT_DIR}/${trat}/muestra*/; do
        
        INPUT_DIR="${dir_muestra}/mapeo_only_toxo"
        [ ! -d "${INPUT_DIR}" ] && continue

        for bam in "${INPUT_DIR}"/*_genomic_toxo.bam; do
            [ ! -f "$bam" ] && continue
            
            nombre=$(basename "$bam" _genomic_toxo.bam)

            featureCounts \
                -T 8 \
                -p \
                -s 0 \
                -t exon \
                -g gene_id \
                -a "$GTF" \
                -o "${OUTPUT_DIR}/${nombre}_exones.count" \
                "$bam"
        done
    done
done
```



# Análisis de expresión diferencial de genes... R estudio pensar en el codigo.




### APUNTES QUITAR ARNr:
<img width="779" height="538" alt="image" src="https://github.com/user-attachments/assets/43f483ea-97fd-4a2f-bdcf-d78ee9cd68b0" />

Tatiana uso el anterior PERO PARA ALGO ANTES DE MAPEAR (NO ENTENDI QUE)...

## BOWTIE2
Bowtie2 (El más versátil)Es el estándar de oro para el filtrado rápido. En expresión diferencial, se usa mucho para "limpiar" los archivos FASTQ antes de la alineación principal.Cómo se usa: Alineas tus lecturas contra una base de datos de ARNr (como SILVA) y te quedas solo con las lecturas que no mapearon.Ventaja: Es extremadamente rápido y consume pocos recursos. [Bowtie2](https://bowtie-bio.sourceforge.net/bowtie2/index.shtm) + bases de rRNA

* Estrategia
* Crear índice de rRNA
* Mapear reads contra rRNA
* Conservar solo unmapped

```
bowtie2-build rRNA.fasta rRNA_index
bowtie2 \
-x rRNA_index \
-1 R1.fastq \
-2 R2.fastq \
--un-conc limpio.fastq \
-S ribo.sam
```

[SortMeRNA](https://github.com/sortmerna/sortmerna)

Es una de las más usadas para filtrar rRNA. Detecta secuencias ribosomales usando bases de datos de:SILVA RFAM  16S 18S 23S 28S

```
sortmerna \
--ref silva-bac-16s-id90.fasta \
--reads reads.fastq \
--other reads_no_rRNA.fastq \
--fastx \
--threads 8
```

SILVA O USAR LOS rRNAfasta de musmculos y de Toxo

```
find /opt/ -iname "*silva*" 2>/dev/null
```

<img width="664" height="221" alt="image" src="https://github.com/user-attachments/assets/7aaa2d8f-cf17-444e-a5ff-f43d78877312" 

```
/opt/ohpc/pub/apps/phyloFlash/3.4/138.1/SILVA_SSU.noLSU.fasta
```
# Indexar el rRNA
#PERO EL PROBLEMA ES QUE ES MEJOR NO USAR TODO SILVA SINO ESTOS: rRNA de: ratón y Toxo Nada más. Crear una base pequeña y específica con: 18S 28S 5S 5.8S mt-rRNA de: Mus musculus y Toxo 

```
Mus musculus 18S ribosomal RNA fasta
Mus musculus 28S ribosomal RNA fasta
Mus musculus 5.8S ribosomal RNA fasta
Mus musculus mitochondrial ribosomal RNA fasta
Trypanosoma cruzi SSU ribosomal RNA fasta
Trypanosoma cruzi LSU ribosomal RNA fasta
```

EJEMPLOS:
```
cat *.fasta > rrna_reference.fasta

/opt/ohpc/pub/apps/phyloFlash/3.4/138.1/SILVA_SSU.noLSU.fasta

bowtie2-build /opt/ohpc/pub/apps/phyloFlash/3.4/138.1/SILVA_SSU.noLSU.fastasilva_ssu

bowtie2 \
--very-sensitive \
--end-to-end \
-x silva_ssu \
-1 R1.fastq.gz \
-2 R2.fastq.gz \
--threads 8 \
--un-conc-gz clean.fastq.gz \
-S rrna.sam
```

### PRESENTACIÓN Y DOCUMENTO IDEAS.

Para la presentación de resultados hacer tablas asi:

<img width="691" height="545" alt="image" src="https://github.com/user-attachments/assets/b13e9586-eb0f-426c-96f8-d3fb1aaf5932" />

y como la organizació n que tiene taiana en su articulo 
[Tablas_reads_cantidad_mapeos]("https://github.com/gimur/Dual-Transcriptomics-/blob/main/Supplementary-2%20(1).pdf") 
