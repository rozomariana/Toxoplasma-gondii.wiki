
### ** _EXPLICAR Y CORREGIR VERIFICACION DE LOS NOMBRESSSS_**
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

### **#ANOTACIONES REVISION**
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

### TOXO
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

# REFERENCIA CON LA QUE ME ESTOY GUIANDO: Se creó un genoma de referencia personalizado combinando Mus musculus GRCm38 y Toxoplasma gondii TGA4.44. Las lecturas se alinearon con el genoma mediante STAR v 2.7.2 y la expresión génica se midió con featureCounts v 2.0.0, utilizando la configuración predeterminada

---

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

###  Explicación de porque use Bowtie2:
Aunque tanto Bowtie2 como STAR sirven para indexar y alinear, hay una diferencia clave en por qué tu comando es distinto (y probablemente mejor para transcriptómica):1. STAR es un alineador "Spliced"El texto que mencionaste usa Bowtie2, el cual es un alineador "DNA-centric". No maneja bien los splicing (las uniones entre exones donde se corta un intrón).Tu comando STAR está diseñado específicamente para RNA-seq. Al incluir --sjdbGTFfile y --sjdbOverhang 125, le estás enseñando a STAR dónde están las uniones de los genes para que, cuando lea el ARN, sepa cómo saltar de un exón a otro.2. Diferencias en tu comando:dual_genome.fa y dual_annotation.gtf: A diferencia del texto que solo usa el humano (GRCh38), tú estás creando un índice dual. Esto se hace normalmente cuando tienes ARN de dos fuentes (por ejemplo, humano + un virus, o humano + una bacteria) y quieres mapear todo al mismo tiempo para ver qué pertenece a quién.--sjdbOverhang 125: Esto lo optimizaste para el largo de tus lecturas (probablemente de 126 o 150 bp). Bowtie2 no utiliza este parámetro porque no "entiende" de forma nativa las uniones de los exones como lo hace STAR

###  Explicación de porque no filtre los rRNA y tRNA para la parte de indexación y para el posterior mapeo:

Al mantener las secuencias de rRNA y tRNA en el genoma de referencia, evitas el fenómeno conocido como "mapeo forzado". Si borraras estas secuencias del archivo FASTA, las millones de lecturas que provienen de esos genes no encontrarían su ubicación original. Al no tener su sitio exacto, el programa de alineamiento intentaría "encajarlas" a la fuerza en otros genes con secuencias similares, lo que generaría falsos positivos y haría que contaras ruido biológico como si fueran genes reales.Por otro lado, la eficiencia computacional mejora cuando el genoma está completo. Aunque parezca contradictorio, al programa le cuesta mucho menos trabajo y tiempo encontrar el sitio exacto de una lectura de rRNA si su referencia está disponible. Si se la quitas, el software debe realizar cálculos mucho más complejos intentando adivinar dónde posicionar esa lectura, lo que ralentiza el proceso y aumenta el riesgo de error.

``` nano index_genoma.sh ```

```
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 5-12:00:00
#SBATCH -o salida_index_star.out
#SBATCH -e error_index_star.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load star/2.7.10b
cat mouse_GRCm39.fa toxo_TGA4_genome.fa > dual_genome.fa
cat mouse_GRCm39_v115.gtf toxo_TGA4.gtf > dual_annotation.gtf
mkdir -p STAR_index_dual

STAR \
--runThreadN 8 \
--runMode genomeGenerate \
--genomeDir STAR_index_dual \
--genomeFastaFiles dual_genome.fa \
--sjdbGTFfile dual_annotation.gtf \
--sjdbOverhang 125

```

``` sbatch index_genoma.sh  ```

### **URGENTE CORRGIR Y REVISAR E ACA EN ADELANTE:**
PENSAR COMO HACER ESTO ANTES DE MAPEAR Y QUE SE GUARDE BIEN DONDE SE TIEN QUE GUARDAR CADA ARCHIVO CON LOS NOMBRES CORRERTOS PARA NO CONFUNCDIRMA ADEMAS TENER EN CUENTRA QUE TENGO 2 CORRRIDAS DE LA MISMA  MUESTRA BIOLOGICA
<img width="984" height="283" alt="image" src="https://github.com/user-attachments/assets/7a075594-e243-4d08-9d5c-fc3374416755" />



# MAPEO STAR 

```
PASO 1: Mapear cada corrida por separado (el script hace esto bien)
        → corrida1_muestra1_28DPI.bam
        → corrida2_muestra1_28DPI.bam

PASO 2: FUSIONAR réplicas técnicas (samtools merge) por muestra biológica
        → muestra1_28DPI_merged.bam   ← corrida1 + corrida2 fusionadas
        → muestra2_28DPI_merged.bam

PASO 3: CONTAR por muestra biológica (featureCounts / HTSeq)
        → counts_muestra1_28DPI.txt
        → counts_muestra2_28DPI.txt

PASO 4: DESeq2 con réplicas biológicas SEPARADAS
        Grupo 28DPI: muestra1, muestra2   (n=2)
        Grupo 120DPI: muestra1, muestra2  (n=2)
```

PASO 2 EJEMPLO:
<img width="769" height="388" alt="image" src="https://github.com/user-attachments/assets/83f25b8c-afa8-49c5-abda-23ea77859248" />



```
**Aclaración:** debo revisar en que formato salieron los archivos de trimitin porque sino fino no corre debo revisar si valen o no compirmidos para coregri los nomrbes ya demas sino la forma de lectura zcat o cat dependiendo sie sta o no comprimido.)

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
ROOT_DIR=$(pwd)
TRATAMIENTOS=("28DPI" "120DPI")
for trat in "${TRATAMIENTOS[@]}"
do
    cd "${ROOT_DIR}/${trat}"
    for dir_muestra in muestra*/
    do
        cd "${ROOT_DIR}/${trat}/${dir_muestra}"
        mkdir -p mapeo_star
        for line in $(cat nombres_archivos.txt)
        do
            STAR \
            --runThreadN 8 \
            --genomeDir ${ROOT_DIR}/STAR_index_dual \
            --readFilesIn \
                trimming_final/${line}R1_paired.fastq.gz \
                trimming_final/${line}R2_paired.fastq.gz \
            --readFilesCommand zcat \
            --outFileNamePrefix mapeo_star/${line} \
            --outSAMtype BAM SortedByCoordinate \
            --quantMode TranscriptomeSAM \
            --twopassMode Basic \
            --outFilterScoreMinOverLread 0.6 \
            --outFilterMatchNminOverLread 0.6 \
            --outFilterMultimapNmax 1
        done
    done
done
```

**Explicación:** ```ROOT_DIR=$(pwd) ```  con rutas absolutas en lugar de cd relativo encadenado. Esto elimina el riesgo de perderse si algún paso falla y hace la ruta del índice siempre correcta.

``` sbatch mapeoSTAR.sh  ```


# Separar lo que mapeo solo para _Toxoplasma gondii_

Para el seleccionar solo lo que mapeo contra T. gondii use esto para obtener los IDs de los cromosomas:

``` grep "^>" toxo_TGA4_genome.fa | head ```

``` nano extract_map_toxo.sh ```

```
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH --mem=20G
#SBATCH -t 2-00:00:00
#SBATCH -o salida_filtro_toxo.out
#SBATCH -e error_filtro_toxo.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL


module load samtools
ROOT_DIR=$(pwd)
cat > "${ROOT_DIR}/toxo_chr.txt" << EOF
NC_031467.1
NC_031468.1
NC_031469.1
NC_031470.1
NC_031471.1
NC_031472.1
NC_031473.1
NC_031474.1
NC_031475.1
NC_031476.1
EOF

TRATAMIENTOS=("28DPI" "120DPI")

for trat in "${TRATAMIENTOS[@]}"
do
    for dir_muestra in ${ROOT_DIR}/${trat}/muestra*/
    do
        MAPEO_DIR="${dir_muestra}/mapeo_star"
        TOXO_DIR="${dir_muestra}/mapeo_only_toxo"

        if [ ! -d "${MAPEO_DIR}" ]; then
            continue
        fi

        mkdir -p "${TOXO_DIR}"

        for bam in ${MAPEO_DIR}/*Aligned.sortedByCoord.out.bam
        do
            if [ ! -f "${bam}" ]; then
                continue
            fi

            BASENAME=$(basename "${bam}" Aligned.sortedByCoord.out.bam)

            samtools index "${bam}"

            samtools view \
                -h \
                -b \
                "${bam}" \
                $(cat "${ROOT_DIR}/toxo_chr.txt") \
                > "${TOXO_DIR}/${BASENAME}_only_toxo.bam"

            samtools index "${TOXO_DIR}/${BASENAME}_only_toxo.bam"

        done
    done
done
```


### ORGANIZACIÓN HASTA EL MOMENTO

```
Raíz/
├── toxo_chr.txt                          ← creado por el script
├── STAR_index_dual/
├── 28DPI/
│   ├── muestra1/
│   │   ├── mapeo_star/                   ← BAMs originales intactos ✅
│   │   │   ├── corrida1Aligned.sortedByCoord.out.bam
│   │   │   └── corrida2Aligned.sortedByCoord.out.bam
│   │   └── mapeo_only_toxo/              ← nuevo: solo Toxoplasma
│   │       ├── corrida1_only_toxo.bam
│   │       └── corrida2_only_toxo.bam
│   └── muestra2/
│       ├── mapeo_star/                   ← intacto ✅
│       └── mapeo_only_toxo/
└── 120DPI/
    ├── muestra1/
    │   ├── mapeo_star/                   ← intacto ✅
    │   └── mapeo_only_toxo/
    └── muestra2/
        ├── mapeo_star/                   ← intacto ✅
        └── mapeo_only_toxo/

```





### CODIGO TODO JUNTO porque debia haebr obtenido 21 mapeo star con trasnwitos algo asi y luego fulitar ese con cormosomas de toxo y adi si havcer lo de conteos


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
module load samtools
module load rsem

ROOT_DIR=$(pwd)
TRATAMIENTOS=("28DPI" "120DPI")
GTF="${ROOT_DIR}/dual_annotation_clean.gtf"
GENOME_FA="${ROOT_DIR}/dual_genome.fa"

# 1. PREPARACIÓN DE LISTAS Y REFERENCIAS (Solo una vez)
# Lista de cromosomas de Toxo
echo "NC_031467.1 NC_031468.1 NC_031469.1 NC_031470.1 NC_031471.1 NC_031472.1 NC_031473.1 NC_031474.1 NC_031475.1 NC_031476.1" > "${ROOT_DIR}/toxo_chr.txt"

# Lista de transcritos de Toxo (EXCLUYENDO rRNA y tRNA del GTF nuevo)
grep -E "NC_03146[7-9]\.1|NC_03147[0-6]\.1" "$GTF" | \
grep -viE "rRNA|tRNA" | \
grep -oP 'transcript_id "\K[^"]+' | sort -u > "${ROOT_DIR}/toxo_transcripts_clean.txt"

# Preparar referencia RSEM
RSEM_REF="${ROOT_DIR}/rsem_ref"
mkdir -p "${RSEM_REF}"
if [ ! -f "${RSEM_REF}/ref.chrlist" ]; then
    rsem-prepare-reference --gtf "$GTF" --num-threads 8 "$GENOME_FA" "${RSEM_REF}/ref"
fi

# 2. BUCLE PRINCIPAL: MAPEO -> FILTRADO -> CONTEO
for trat in "${TRATAMIENTOS[@]}"
do
    for dir_muestra in "${ROOT_DIR}/${trat}"/muestra*/
    do
        cd "$dir_muestra"
        mkdir -p mapeo_star mapeo_only_toxo rsem_toxo
        
        for line in $(cat nombres_archivos.txt)
        do
            # --- A. MAPEO CON STAR ---
           
 # Bucle de Mapeo con STAR
for line in $(cat nombres_archivos.txt)
do
    STAR \
        --runThreadN 8 \
        --genomeDir "${ROOT_DIR}/STAR_index_dual" \
        --readFilesIn "trimming_final/${line}R1_paired.fastq.gz" "trimming_final/${line}R2_paired.fastq.gz" \
        --readFilesCommand zcat \
        --outFileNamePrefix "mapeo_star/${line}" \
        --outSAMtype BAM SortedByCoordinate \
        --quantMode TranscriptomeSAM \
        --twopassMode Basic \
        --outFilterScoreMinOverLread 0.6 \
        --outFilterMatchNminOverLread 0.6 \
        --outFilterMultimapNmax 1
done

            # --- B. FILTRAR BAM GENÓMICO (por Cromosomas) ---
            BAM_GEN="mapeo_star/${line}Aligned.sortedByCoord.out.bam"
            samtools view -h -b "$BAM_GEN" $(cat "${ROOT_DIR}/toxo_chr.txt") \
                > "mapeo_only_toxo/${line}_genomic_toxo.bam"
            samtools index "mapeo_only_toxo/${line}_genomic_toxo.bam"

            # --- C. FILTRAR BAM TRANSCRIPTÓMICO (por IDs de Transcritos limpios) ---
            BAM_TRANS="mapeo_star/${line}Aligned.toTranscriptome.out.bam"
            
            # Reconstruir header solo para Toxo
            samtools view -H "$BAM_TRANS" | grep -E "^@HD|^@PG|^@CO" > tmp.sam
            samtools view -H "$BAM_TRANS" | grep "@SQ" | grep -Ff "${ROOT_DIR}/toxo_transcripts_clean.txt" >> tmp.sam
            # Filtrar lecturas
            samtools view "$BAM_TRANS" | grep -Ff "${ROOT_DIR}/toxo_transcripts_clean.txt" >> tmp.sam
            
            # Convertir a BAM
            samtools view -bS tmp.sam > "rsem_toxo/${line}_trans_toxo_clean.bam"
            rm tmp.sam

            # Conteo con RSEM ajustado a SMART-Seq v4 (unstranded)
rsem-calculate-expression \
    --num-threads 8 \
    --paired-end \
    --strandedness none \
    --estimate-rspd \
    --bam \
    --no-bam-output \
    "rsem_toxo/${line}_trans_toxo_clean.bam" \
    "${RSEM_REF}/ref" \
    "rsem_toxo/${line}"
            rsem-calculate-expression \
                --num-threads 8 \
                --paired-end \
                --strandedness reverse \
                --bam \
                --no-bam-output \
                "rsem_toxo/${line}_trans_toxo_clean.bam" \
                "${RSEM_REF}/ref" \
                "rsem_toxo/${line}"
        done
    done
done

# Preparar referencia (Solo una vez)
rsem-prepare-reference \
    --gtf "$GTF" \
    --num-threads 8 \
    "$GENOME_FA" \
    "${RSEM_REF}/ref"

# Calcular expresión
rsem-calculate-expression \
    --num-threads 8 \
    --paired-end \
    --strandedness none \
    --estimate-rspd \
    --bam \
    --no-bam-output \
    "rsem_toxo/${line}_trans_toxo_clean.bam" \
    "${RSEM_REF}/ref" \
    "rsem_toxo/${line}"