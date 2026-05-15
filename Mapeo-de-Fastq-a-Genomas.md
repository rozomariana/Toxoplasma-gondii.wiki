
### ** VERIFICACION DE LOS NOMBRES_**
```grep "^>" mouse_GRCm39.fa | head ```

```
>1 dna:chromosome chromosome:GRCm39:1:1:195154279:1 REF
>10 dna:chromosome chromosome:GRCm39:10:1:130530862:1 REF
>11 dna:chromosome chromosome:GRCm39:11:1:121973369:1 REF
>12 dna:chromosome chromosome:GRCm39:12:1:120092757:1 REF
>13 dna:chromosome chromosome:GRCm39:13:1:120883175:1 REF
>14 dna:chromosome chromosome:GRCm39:14:1:125139656:1 REF
>15 dna:chromosome chromosome:GRCm39:15:1:104073951:1 REF
>16 dna:chromosome chromosome:GRCm39:16:1:98008968:1 REF
>17 dna:chromosome chromosome:GRCm39:17:1:95294699:1 REF
>18 dna:chromosome chromosome:GRCm39:18:1:90720763:1 REF
```

```grep "^>" toxo_TGA4_genome.fa | head```

```
>NC_031467.1 Toxoplasma gondii ME49 chromosome Ia, whole genome shotgun sequence
>NC_031468.1 Toxoplasma gondii ME49 chromosome Ib, whole genome shotgun sequence
>NC_031469.1 Toxoplasma gondii ME49 chromosome II, whole genome shotgun sequence
>NC_031470.1 Toxoplasma gondii ME49 chromosome III, whole genome shotgun sequence
>NC_031471.1 Toxoplasma gondii ME49 chromosome IV, whole genome shotgun sequence
>NC_031472.1 Toxoplasma gondii ME49 chromosome V, whole genome shotgun sequence
>NC_031473.1 Toxoplasma gondii ME49 chromosome VI, whole genome shotgun sequence
>NC_031474.1 Toxoplasma gondii ME49 chromosome VIIa, whole genome shotgun sequence
>NC_031475.1 Toxoplasma gondii ME49 chromosome VIIb, whole genome shotgun sequence
>NC_031476.1 Toxoplasma gondii ME49 chromosome VIII, whole genome shotgun sequence
```

### **REVISION**
``` head mouse_GRCm39_v115.gtf ```

```
#!genome-build GRCm39
#!genome-version GRCm39
#!genome-date 2020-06
#!genome-build-accession GCA_000001635.9
#!genebuild-last-updated 2025-05
1       havana  gene    108344807       108347562       .       +       .       gene_id "ENSMUSG00000104478"; gene_version "2"; gene_name "Gm38212"; gene_source "havana"; gene_biotype "TEC";
1       havana  transcript      108344807       108347562       .       +       .       gene_id "ENSMUSG00000104478"; gene_version "2"; transcript_id "ENSMUST00000194081"; transcript_version "2"; gene_name "Gm38212"; gene_source "havana"; gene_biotype "TEC"; transcript_name "Gm38212-201"; transcript_source "havana"; transcript_biotype "TEC"; tag "gencode_basic"; tag "gencode_primary"; tag "Ensembl_canonical"; transcript_support_level "NA (assigned to previous version 1)";
1       havana  exon    108344807       108347562       .       +       .       gene_id "ENSMUSG00000104478"; gene_version "2"; transcript_id "ENSMUST00000194081"; transcript_version "2"; exon_number "1"; gene_name "Gm38212"; gene_source "havana"; gene_biotype "TEC"; transcript_name "Gm38212-201"; transcript_source "havana"; transcript_biotype "TEC"; exon_id "ENSMUSE00001337335"; exon_version "2"; tag "gencode_basic"; tag "gencode_primary"; tag "Ensembl_canonical"; transcript_support_level "NA (assigned to previous version 1)";
1       havana  gene    6980784 6981446 .       +       .       gene_id "ENSMUSG00000104385"; gene_version "2"; gene_name "Gm7449"; gene_source "havana"; gene_biotype "processed_pseudogene";
1       havana  transcript      6980784 6981446 .       +       .       gene_id "ENSMUSG00000104385"; gene_version "2"; transcript_id "ENSMUST00000194393"; transcript_version "2"; gene_name "Gm7449"; gene_source "havana"; gene_biotype "processed_pseudogene"; transcript_name "Gm7449-201"; transcript_source "havana"; transcript_biotype "processed_pseudogene"; tag "gencode_basic"; tag "gencode_primary"; tag "Ensembl_canonical"; transcript_support_level "NA (assigned to previous version 1)";
```

### TOXO REVISIÓN
```head toxo_TGA4.gtf ```

```
#gtf-version 2.2
#!genome-build TGA4
#!genome-build-accession NCBI_Assembly:GCF_000006565.2
NC_031467.1     RefSeq  gene    10836   13724   .       -       .       gene_id "TGME49_287280"; transcript_id ""; db_xref "GeneID:7894103"; gbkey "Gene"; gene_biotype "protein_coding"; locus_tag "TGME49_287280"; old_locus_tag "TGME49_092710,TGME49_092810"; partial "true";
NC_031467.1     RefSeq  transcript      10836   13724   .       -       .       gene_id "TGME49_287280"; transcript_id "XM_018782006.1"; db_xref "GeneID:7894103"; gbkey "mRNA"; locus_tag "TGME49_287280"; note "transcript TGME49_287280"; orig_protein_id "gnl|WGS:ABPA|cds.TGME49_287280"; orig_transcript_id "gnl|WGS:ABPA|mrna.TGME49_287280"; partial "true"; product "Toxoplasma gondii family C protein"; transcript_biotype "mRNA";
NC_031467.1     RefSeq  exon    12842   13724   .       -       .       gene_id "TGME49_287280"; transcript_id "XM_018782006.1"; db_xref "GeneID:7894103"; locus_tag "TGME49_287280"; note "transcript TGME49_287280"; orig_protein_id "gnl|WGS:ABPA|cds.TGME49_287280"; orig_transcript_id "gnl|WGS:ABPA|mrna.TGME49_287280"; partial "true"; product "Toxoplasma gondii family C protein"; transcript_biotype "mRNA"; exon_number "1";
NC_031467.1     RefSeq  exon    11495   11583   .       -       .       gene_id "TGME49_287280"; transcript_id "XM_018782006.1"; db_xref "GeneID:7894103"; locus_tag "TGME49_287280"; note "transcript TGME49_287280"; orig_protein_id "gnl|WGS:ABPA|cds.TGME49_287280"; orig_transcript_id "gnl|WGS:ABPA|mrna.TGME49_287280"; partial "true"; product "Toxoplasma gondii family C protein"; transcript_biotype "mRNA"; exon_number "2";
NC_031467.1     RefSeq  exon    11304   11310   .       -       .       gene_id "TGME49_287280"; transcript_id "XM_018782006.1"; db_xref "GeneID:7894103"; locus_tag "TGME49_287280"; note "transcript TGME49_287280"; orig_protein_id "gnl|WGS:ABPA|cds.TGME49_287280"; orig_transcript_id "gnl|WGS:ABPA|mrna.TGME49_287280"; partial "true"; product "Toxoplasma gondii family C protein"; transcript_biotype "mRNA"; exon_number "3";
NC_031467.1     RefSeq  exon    10836   10992   .       -       .       gene_id "TGME49_287280"; transcript_id "XM_018782006.1"; db_xref "GeneID:7894103"; locus_tag "TGME49_287280"; note "transcript TGME49_287280"; orig_protein_id "gnl|WGS:ABPA|cds.TGME49_287280"; orig_transcript_id "gnl|WGS:ABPA|mrna.TGME49_287280"; partial "true"; product "Toxoplasma gondii family C protein"; transcript_biotype "mRNA"; exon_number "4";
NC_031467.1     RefSeq  CDS     12842   13266   .       -       0       gene_id "TGME49_287280"; transcript_id "XM_018782006.1"; db_xref "GeneID:7894103"; gbkey "CDS"; locus_tag "TGME49_287280"; note "encoded by transcript TGME49_287280~Predicted trans-membrane domain (TMHMM2.0):34-54:136-159"; orig_transcript_id "gnl|WGS:ABPA|mrna.TGME49_287280"; product "Toxoplasma gondii family C protein"; protein_id "XP_018638641.1"; exon_number "1";
```

### DECISIÓN DE CUAL FORMA DE MAPEAR EMPLEAR: 
### Justificación Metodológica: Mapeo Dual Combinado
El uso de un genoma combinado (hospedero + parásito) en el análisis de **Dual RNA-seq** es la estrategia estándar porque permite que las lecturas "compitan" simultáneamente por ambos genomas, minimizando la asignación errónea (**cross-mapping**) de secuencias conservadas entre el ratón y *Toxoplasma*. Al indexar ambos organismos en un solo archivo, el alineador asigna cada lectura al sitio con mejor puntaje global, evitando que lecturas del parásito se "fuercen" en el genoma del hospedero (o viceversa), lo que garantiza una cuantificación precisa para la expresión diferencial. Este enfoque es el que se aplica en estudios de alta resolución para desglosar la heterogeneidad de la infección, como se detalla en la sección de métodos de **[PMC10415529](https://nih.gov)**.

#Se creó un genoma de referencia personalizado combinando Mus musculus GRCm38 y Toxoplasma gondii TGA4.44. Las lecturas se alinearon con el genoma mediante STAR v 2.7.2 y la expresión génica se midió con featureCounts v 2.0.0, utilizando la configuración predeterminada

---

### Limpiar encabezados

```
awk '{print $1}' toxo_TGA4_genome.fa > toxo_limpio.fa
awk '{print $1}' mouse_GRCm39.fa > mouse_limpio.fa
grep -v "^#" toxo_TGA4.gtf > toxo_limpio.gtf
grep -v "^#" mouse_GRCm39_v115.gtf > mouse_limpio.gtf

### Eliminar rRNA... para evitar 
grep -v -E 'gene_biotype "rRNA"|gene_biotype "Mt_rRNA"|gene_biotype "tRNA"|gene_biotype "Mt_tRNA"' mouse_GRCm39_v115.gtf | grep -v "^#" > mouse_final.gtf
grep -v -E 'gbkey "rRNA"|gbkey "tRNA"|product "ribosomal RNA"|product "transfer RNA"' toxo_TGA4.gtf | grep -v "^#" > toxo_final.gtf

### Union
cat toxo_limpio.fa mouse_limpio.fa > dual_genome.fa
cat mouse_final.gtf toxo_final.gtf > dual_annotation_clean.gtf

```

### Comparación: Genoma Combinado vs. Segmentación (Secuencial)


| Característica | **Genoma Combinado (Dual)** | **Segmentación (Mapeo Secuencial)** |
| :--- | :--- | :--- |
| **Precisión** | **Alta.** Reduce falsos positivos al evitar el mapeo cruzado entre especies. | **Media/Baja.** El primer genoma mapeado suele "robar" lecturas del segundo. |
| **Sesgo** | Sin sesgo de prioridad; ambos genomas se evalúan a la vez. | Presenta un fuerte "sesgo de orden" dependiendo de qué genoma se use primero. |
| **Uso de Recursos** | Requiere mucha memoria RAM (aprox. 40-60GB para STAR con ratón). | Requiere poca RAM, ya que procesa un genoma pequeño a la vez. |
| **Tratamiento de Homólogos** | Resuelve mejor las lecturas en genes conservados (ej. actinas, tubulinas). | Puede perder información crítica del parásito si se mapea primero contra el ratón. |

> **Análisis de Referencias:**
> * Basado en la metodología de **[PMC10415529](https://pmc.ncbi.nlm.nih.gov/articles/PMC11581871/#s2)**, el mapeo doble es fundamental para capturar la biología de ambos organismos.
> * A pesar de las dudas que plantea la segmentación en otros contextos como en **[ASM Spectrum 00887-25](https://journals.asm.org/doi/10.1128/spectrum.00887-25#sec-2)**, la precisión del mapeo dual es preferible para evitar ruidos técnicos en *Toxoplasma*.

---

### Recursos de Implementación (Scripts)

Para replicar o guiar el procesamiento de estos datos, el repositorio del **Ankarklev Lab** (autores del estudio de mapeo doble) sirve como servidor de referencia para los scripts:

*   **Repositorio GitHub:** [Revisar_github_](https://github.com/sortmerna/sortmerna) que contiene la lógica para procesar las matrices de conteo y la separación de lecturas tras la alineación dual.

#Para calcular el valor de sjdbOverhang ejemplo:
```zcat 28DPI_1_SRR9667917_1.fastq.gz | sed -n '2p' | wc -c ```

# Indexación de genomas. 

###  Explicación 
Para el procesamiento de datos de transcriptómica en este proyecto se seleccionó el alineador `STAR` por encima de herramientas como `bowtie2` debido a diferencias fundamentales en su algoritmo de mapeo. Mientras que `bowtie2` es un alineador centrado en adn genómico que no gestiona de forma nativa las uniones entre exones, `STAR` es un alineador de tipo `spliced-aware` diseñado específicamente para `rna-seq`. Al utilizar los parámetros `--sjdbGTFfile` y `--sjdbOverhang` con un valor de `125`, se le proporciona al programa el conocimiento previo de las coordenadas de los exones, permitiendo que las lecturas de arn puedan saltar correctamente sobre los intrones. Este valor de `125` fue optimizado específicamente para la longitud de mis lecturas de `126` pb siguiendo la recomendación técnica de utilizar la longitud de la secuencia menos uno. A diferencia de otros flujos que solo utilizan un genoma de referencia, este trabajo emplea un índice dual mediante los archivos `dual_genome.fa` y `dual_annotation_clean.gtf`. Esta estrategia permite mapear en un solo paso las lecturas pertenecientes tanto al ratón como al parásito, asegurando una clasificación precisa y evitando el ruido biológico que podría surgir de un mapeo cruzado. En resumen, el uso de `STAR` garantiza que la estructura biológica de los transcritos se mantenga intacta, lo cual es un requisito indispensable para el posterior análisis de expresión diferencial de genes y exones con herramientas como `featurecounts` y `dexseq`.

``` nano index_genoma.sh ```

```
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH --mem=50G
#SBATCH -t 5-12:00:00
#SBATCH -o salida_index_final.out
#SBATCH -e error_index_final.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load star/2.7.10b
dir_ini=$(pwd)
dir_index="${dir_ini}/STAR_index_dual_clean"
mkdir -p "$dir_index"
STAR \
    --runThreadN 8 \
    --runMode genomeGenerate \
    --genomeDir "$dir_index" \
    --genomeFastaFiles "${dir_ini}/dual_genome.fa" \
    --sjdbGTFfile "${dir_ini}/dual_annotation_clean.gtf" \
    --sjdbOverhang 125
```

``` sbatch index_genoma.sh  ```


# MAPEO STAR 

**Aclaración: Es necesario verificar el formato de salida de los archivos de Trimmomatic, ya que de esto depende la ejecución de los procesos posteriores. Debo confirmar si el programa acepta archivos comprimidos para ajustar los nombres de salida; asimismo, debo validar si el comando de lectura debe ser zcat o cat, según el estado de compresión de los mismo

```nano mapeoSTAR.sh ```

```
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH --mem=45G
#SBATCH -t 8-00:00:00
#SBATCH -o salida_mapeo_star.out
#SBATCH -e error_mapeo_star.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load star/2.7.10b
dir_ini=$(pwd)
tratamientos=("28DPI" "120DPI")
dir_genoma_index="${dir_ini}/STAR_index_dual_clean"

for trat in "${tratamientos[@]}"; do
    cd "${dir_ini}/${trat}" || exit

    for dir_muestra in muestra*/; do
        cd "${dir_ini}/${trat}/${dir_muestra}" || exit
        mkdir -p mapeo_star

        for line in $(cat nombres_archivos.txt); do
            STAR \
                --runThreadN 8 \
                --genomeDir "$dir_genoma_index" \
                --readFilesIn "trimming_final/${line}R1_paired.fastq.gz" "trimming_final/${line}R2_paired.fastq.gz" \
                --readFilesCommand zcat \
                --outFileNamePrefix "mapeo_star/${line}" \
                --outSAMtype BAM SortedByCoordinate \
                --twopassMode Basic \
                --outFilterScoreMinOverLread 0.3 \
                --outFilterMatchNminOverLread 0.3 \
                --outFilterMultimapNmax 1
        done
    done
done
```

``` sbatch mapeoSTAR.sh  ```


# Separar mapeos de _Toxoplasma gondii_ 
Obtener archivo Fastq para mas adelante mapear solo contra toxo

Para el seleccionar solo lo que mapeo contra T. gondii use esto para obtener los IDs de los cromosomas:

``` grep "^>" toxo_TGA4_genome.fa | head ```

``` nano extract_map_toxo.sh ```

```
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH --mem=30G
#SBATCH -t 2-00:00:00
#SBATCH -o filtrado_total_toxo.out
#SBATCH -e filtrado_total_toxo.err

module load samtools

dir_inicial="/home/bio.pt/data/marianarozor/proyecto/archivos"
nombres_toxo_chrs="NC_031467.1 NC_031468.1 NC_031469.1 NC_031470.1 NC_031471.1 NC_031472.1 NC_031473.1 NC_031474.1 NC_031475.1 NC_031476.1"

for tratamiento in 28DPI 120DPI; do
    for dir_muestra in ${dir_inicial}/${tratamiento}/muestra*/; do

        dir_mapeo="${dir_muestra}mapeo_star"
        dir_toxo_mapeo="${dir_muestra}mapeo_only_toxo"
        fastq_dir="${dir_toxo_mapeo}/toxo_fastq"

        [ ! -d "$dir_mapeo" ] && continue
        mkdir -p "$fastq_dir"

        cd "$dir_mapeo"

        for bam_genomico in *Aligned.sortedByCoord.out.bam; do
            [ ! -f "$bam_genomico" ] && continue

            prefix=${bam_genomico%Aligned.sortedByCoord.out.bam}

            [ ! -f "${bam_genomico}.bai" ] && samtools index "$bam_genomico"

            samtools view -b "$bam_genomico" $nombres_toxo_chrs > "${dir_toxo_mapeo}/${prefix}_genomic_toxo.bam"

            samtools collate -u -O "${dir_toxo_mapeo}/${prefix}_genomic_toxo.bam" | \
            samtools fastq \
                -1 "${fastq_dir}/${prefix}_toxo_r1.fastq.gz" \
                -2 "${fastq_dir}/${prefix}_toxo_r2.fastq.gz" \
                -0 /dev/null \
                -s /dev/null \
                -n
        done
    done
done
```


### ORGANIZACIÓN HASTA EL MOMENTO

```
📁 Proyecto_Raiz/
│
├── 📁 STAR_index_dual_clean/        # Index del genoma dual
│
├── 📁 28DPI / 📁 120DPI/            # Grupos biológicos de cada tratamiento
│   └── 📁 muestra_X/                # Carpeta individual por réplica
│       ├── 📁 trimming_final/       # FASTQ originales
│       ├── 📁 mapeo_star/           # Resultados del mapeo dual (BAM mixtos)
│       └── 📁 mapeo_only_toxo/      # Resultados filtrados (BAM solo Toxo)
│           └── 📁 toxo_fastq/       # Lecturas listas para el análisis final de Toxo (2 mapeo)
│
├── 📄 dual_genome.fa                # Genomas duales
├── 📄 dual_annotation_clean.gtf
└── 📄 lista_id_trans_toxo.txt       # IDs usadon para filtrar solo transcritos en toxo
```

# 2do Mapeo STAR (fastq contra Genoma de referencia indexado solo de _Toxoplasma gondii_

``` nano index_and_map_only_toxo.sh ```

```
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 5-12:00:00
#SBATCH --mem=45G
#SBATCH -o salida_mapeo_final_toxo.out
#SBATCH -e error_mapeo_final_toxo.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load star/2.7.10b

dir_raiz="/home/bio.pt/data/marianarozor/proyecto/archivos"
dir_index_toxo="${dir_raiz}/star_index_toxo"
genoma_toxo="${dir_raiz}/toxo_limpio.fa"
anotacion_toxo="${dir_raiz}/toxo_final.gtf"

cd "$dir_raiz" || exit

awk '{print $1}' toxo_TGA4_genome.fa > "$genoma_toxo"

grep -v -E 'gbkey "rRNA"|gbkey "tRNA"|product "ribosomal RNA"|product "transfer RNA"' toxo_TGA4.gtf | grep -v "^#" | awk 'BEGIN{FS=OFS="\t"} {split($1, a, " "); $1=a[1]; print}' > "$anotacion_toxo"

# Si la carpeta no existe o está vacía, genera el índice corregido
if [ ! -d "$dir_index_toxo" ] || [ -z "$(ls -A "$dir_index_toxo")" ]; then
    mkdir -p "$dir_index_toxo"
    STAR \
        --runThreadN 8 \
        --runMode genomeGenerate \
        --genomeDir "$dir_index_toxo" \
        --genomeFastaFiles "$genoma_toxo" \
        --sjdbGTFfile "$anotacion_toxo" \
        --sjdbOverhang 125 \
        --genomeSAindexNbases 11
fi

for trat in 28DPI 120DPI; do
    for dir_muestra in ${dir_raiz}/${trat}/muestra*/; do
        cd "${dir_muestra}" || exit

        dir_fastq="mapeo_only_toxo/toxo_fastq"
        dir_out="mapeo_only_toxo/mapeo_final_toxo"

        [ ! -d "$dir_fastq" ] && { cd "$dir_raiz"; continue; }
        mkdir -p "$dir_out"

        for line in $(cat nombres_archivos.txt); do
            STAR \
                --runThreadN 8 \
                --genomeDir "$dir_index_toxo" \
                --readFilesIn "${dir_fastq}/${line}_toxo_r1.fastq.gz" "${dir_fastq}/${line}_toxo_r2.fastq.gz" \
                --readFilesCommand zcat \
                --outFileNamePrefix "${dir_out}/${line}" \
                --outSAMtype BAM SortedByCoordinate \
                --quantMode TranscriptomeSAM \
                --twopassMode Basic \
                --outFilterScoreMinOverLread 0.3 \
                --outFilterMatchNminOverLread 0.3 \
                --outFilterMultimapNmax 1
        done
        
        # Regresa de forma segura al directorio raíz antes de evaluar la siguiente muestra
        cd "$dir_raiz" || exit
    done
done
```



