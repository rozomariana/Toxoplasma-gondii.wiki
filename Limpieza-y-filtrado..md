### Flujo de trabajo:
### WEIMAR DIO QUE REVISALA LA INFO DE CALIDAD COMO CANTIDAD DE ARN Y DEMAS Y SABER SI ES SOLO ARNm o ARNr para saber si debo vfilyrar y que le me 
* recomienda mejor ursar  primero trimomatic luego mapear 
*  mejor usar trimity y no Rcorrectr
*  mejor mapear contra genoma de raton y luego lo que no mapee es lo de toxo... paar eviatar computo...


```

FASTQ originales
↓
Rcorrector
↓
FilterUncorrectable
↓
Trimmomatic
↓
STAR mapping
↓
BAM
↓
featureCounts / DEXSeq
↓
DGE y DEU

```

1. Inicialmente se realizó el inicio de la limpieza con las secuencias fastqc.gz originales ubicadas en cada carpeta por muestras

## Direcciones:
```
/home/bio.pt/data/marianarozor/proyecto/archivos/120DPI/muestra1/

/home/bio.pt/data/marianarozor/proyecto/archivos/120DPI/muestra2/

/home/bio.pt/data/marianarozor/proyecto/archivos/28DPI/muestra1/

/home/bio.pt/data/marianarozor/proyecto/archivos/28DPI/muestra3/
```

###  Aclaraciones

* Para la proxima pasar directamente a Trimomatic y compara con estos resultados)
* Solo por el ejercicio de la materia poeque segun leí se usa este y FilterUncorrectablePEfastq.py solo cuando estoy creando un genoma de novo :c )
* **Explicación:** No debería usar Rcorrector para análisis de expresión diferencial porque este proceso puede introducir sesgos artificiales en la cuantificación de los genes. Al intentar "corregir" bases, el algoritmo corre el riesgo de alterar variantes biológicas reales (como SNPs o isoformas) al confundirlas con errores de secuenciación; además, el filtrado posterior de lecturas "no corregibles" reduce innecesariamente la profundidad de la biblioteca, lo que puede causar la pérdida de genes de baja expresión que son estadísticamente valiosos. Dado que los alineadores modernos (como STAR o Salmon) ya son extremadamente robustos y están diseñados para manejar errores menores de calidad de forma probabilística, aplicar una corrección previa añade complejidad innecesaria y riesgo de error técnico sin ofrecer un beneficio real para medir la abundancia de transcritos.


### Organización de directorios
2. Este codigo se corrió en cada una de las direcciones mencionadas

```ls *.fastq.gz | sed -E 's/[12]\.fastq\.gz//' | sort -u > nombres_archivos.txt```

``` nano Rcorrector.sh ```

```
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 00:00:20
#SBATCH -o salida_corrector.out
#SBATCH -e error_corrector.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

mkdir -p resultR_corrector
module load perl

for line in $(cat nombres_archivos.txt)
do
perl /opt/ohpc/pub/apps/rcorrector/run_rcorrector.pl -t 8 -1 ${line}1.fastq.gz -2 ${line}2.fastq.gz \
-od ./resultR_corrector
done

rm -f tmp_* 
```
``` sbatch Rcorrector.sh  ````

```

Raíz/
├── 28DPI/
│   ├── muestra1/   ← Réplica BIOLÓGICA 1
│   │   ├── corrida1 (R1 + R2)  ← Réplica TÉCNICA
│   │   └── corrida2 (R1 + R2)  ← Réplica TÉCNICA
│   └── muestra2/   ← Réplica BIOLÓGICA 2
│       ├── corrida1 (R1 + R2)
│       └── corrida2 (R1 + R2)
└── 120DPI/
    ├── muestra1/   ← Réplica BIOLÓGICA 1
    │   ├── corrida1 (R1 + R2)
    │   └── corrida2 (R1 + R2)
    └── muestra2/   ← Réplica BIOLÓGICA 2
        ├── corrida1 (R1 + R2)
        └── corrida2 (R1 + R2)

```

### 3. FilterUncorrectabled

Direccion: ```/opt/ohpc/pub/apps/TranscriptomeAssemblyTools ```

```nano FilterUncorrectabledPEfastq.py ```

```
"""
author: adam h freedman
afreedman405 at gmail.com
data: Fri Aug 26 10:55:18 EDT 2016

This script takes as an input Rcorrector error corrected Illumina paired-reads
in fastq format and:

1. Removes any reads that Rcorrector indentifes as containing an error,
but can't be corrected, typically low complexity sequences. For these,
the header contains 'unfixable'.

2. Strips the ' cor' from headers of reads that Rcorrector fixed, to avoid
issues created by certain header formats for downstream tools.

3. Write a log with counts of (a) read pairs that were removed because one end
was unfixable, (b) corrected left and right reads, (c) total number of
read pairs containing at least one corrected read.

Currently, this script only handles paired-end data, and handle either unzipped
or gzipped files on the fly, so long as the gzipped files end with 'gz'.

"""

import sys
import gzip
from itertools import izip,izip_longest
import argparse
from os.path import basename

def get_input_streams(r1file,r2file):
    if r1file[-2:]=='gz':
        r1handle=gzip.open(r1file,'rb')
        r2handle=gzip.open(r2file,'rb')
    else:
        r1handle=open(r1file,'r')
        r2handle=open(r2file,'r')

    return r1handle,r2handle


def grouper(iterable, n, fillvalue=None):
    "Collect data into fixed-length chunks or blocks"
    # grouper('ABCDEFG', 3, 'x') --> ABC DEF Gxx
    args = [iter(iterable)] * n
    return izip_longest(fillvalue=fillvalue, *args)


if __name__=="__main__":
    parser = argparse.ArgumentParser(description="options for filtering and logging rCorrector fastq outputs")
    parser.add_argument('-1','--left_reads',dest='leftreads',type=str,help='R1 fastq file')
    parser.add_argument('-2','--right_reads',dest='rightreads',type=str,help='R2 fastq file')
    parser.add_argument('-s','--sample_id',dest='id',type=str,help='sample name to write to log file')
    opts = parser.parse_args()

    r1out=open('unfixrm_%s' % basename(opts.leftreads).replace('.gz',''),'w')
    r2out=open('unfixrm_%s' % basename(opts.rightreads).replace('.gz','') ,'w')

    r1_cor_count=0
    r2_cor_count=0
    pair_cor_count=0
    unfix_r1_count=0
    unfix_r2_count=0
    unfix_both_count=0

    r1_stream,r2_stream=get_input_streams(opts.leftreads,opts.rightreads)

    with r1_stream as f1, r2_stream as f2:
        R1=grouper(f1,4)
        R2=grouper(f2,4)
        counter=0
        for entry in R1:
            counter+=1
            if counter%100000==0:
                print "%s reads processed" % counter

            head1,seq1,placeholder1,qual1=[i.strip() for i in entry]
            head2,seq2,placeholder2,qual2=[j.strip() for j in R2.next()]

            if 'unfixable' in head1 and 'unfixable' not in head2:
                unfix_r1_count+=1
            elif 'unfixable' in head2 and 'unfixable' not in head1:
                unfix_r2_count+=1
            elif 'unfixable' in head1 and 'unfixable' in head2:
                unfix_both_count+=1
            else:
                if 'cor' in head1:
                    r1_cor_count+=1
                if 'cor' in head2:
                    r2_cor_count+=1
                if 'cor' in head1 or 'cor' in head2:
                    pair_cor_count+=1

                head1=head1.split('l:')[0][:-1]
                head2=head2.split('l:')[0][:-1]
                r1out.write('%s\n' % '\n'.join([head1,seq1,placeholder1,qual1]))
                r2out.write('%s\n' % '\n'.join([head2,seq2,placeholder2,qual2]))

    total_unfixable = unfix_r1_count+unfix_r2_count+unfix_both_count
    total_retained = counter - total_unfixable

    unfix_log=open('rmunfixable_%s.log' % opts.id,'w')
    unfix_log.write('total PE reads:%s\nremoved PE reads:%s\nretained PE reads:%s\nR1 corrected:%s\nR2 corrected:%s\npairs corrected:%s\nR1 unfixable:%s\nR2 unfixable:%s\nboth reads unfixable:%s\n' % (counter,total_unfixable,total_retained,r1_cor_count,r2_cor_count,pair_cor_count,unfix_r1_count,unfix_r2_count,unfix_both_count))

    r1out.close()
    r2out.close()
    unfix_log.close()

```

Dirección: ```cd /home/bio.pt/data/marianarozor/proyecto/archivos/ ```

``` nano FilterUncorrectabled.sh ```

```
#!/bin/bash
#SBATCH -p normal
#SBATCH -n 8
#SBATCH -t 01-00:00:00
#SBATCH -o salida_filtrado.out
#SBATCH -e error_filtrado.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load python/2.7.10

TRATAMIENTOS=("28DPI" "120DPI")

for trat in "${TRATAMIENTOS[@]}"
do
    cd "$trat"

    for dir_muestra in muestra*/
    do

        if [ -d "${dir_muestra}resultR_corrector" ]; then

            cd "$dir_muestra"

            mkdir -p filtrado_final

            for line in $(cat nombres_archivos.txt)
            do

                python2 /opt/ohpc/pub/apps/TranscriptomeAssemblyTools/FilterUncorrectabledPEfastq.py \
                -1 "resultR_corrector/${line}1.cor.fq.gz" \
                -2 "resultR_corrector/${line}2.cor.fq.gz"

                mv unfixrm_${line}1.cor.fq filtrado_final/
                mv unfixrm_${line}2.cor.fq filtrado_final/

            done

            cd ..

        fi

    done

    cd ..

done
```
``` sbatch FilterUncorrectabled.sh ````

### Trimomatic

``` nano trimomatic.sh ```

```
#!/bin/bash
#SBATCH -p normal
#SBATCH -n 8
#SBATCH -t 01-00:00:00
#SBATCH -o salida_trimmomatic.out
#SBATCH -e error_trimmomatic.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load java11
module load trimmomatic/0.38

TRATAMIENTOS=("28DPI" "120DPI")

for trat in "${TRATAMIENTOS[@]}"
do

    cd "$trat"

    for dir_muestra in muestra*/
    do

        cd "$dir_muestra"

        mkdir -p trimming_final

        for line in $(cat nombres_archivos.txt)
        do

            java -jar /opt/ohpc/pub/apps/trimmomatic/0.38/bin/trimmomatic-0.38.jar PE \
            -threads 8 \
            -phred33 \
            filtrado_final/unfixrm_${line}1.cor.fq \
            filtrado_final/unfixrm_${line}2.cor.fq \
            trimming_final/${line}R1_paired.fastq.gz \
            trimming_final/${line}R1_unpaired.fastq.gz \
            trimming_final/${line}R2_paired.fastq.gz \
            trimming_final/${line}R2_unpaired.fastq.gz \
            ILLUMINACLIP:/opt/ohpc/pub/apps/trimmomatic/0.38/adapters/NexteraPE-PE.fa:2:30:10 \
            LEADING:3 \
            TRAILING:3 \
            SLIDINGWINDOW:4:20 \
            MINLEN:36

        done

        cd ..

    done

    cd ..

done

```
``` sbatch trimomatic.sh  ```



###  _EXPLICAR Y CORREGIR VERIFICACION DE LOS NOMBRESSSS_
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

#ANOTACIONES REVISION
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

#TOXO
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

REFERENCIA CON LA QUE ME ESTOY GUIANDO: Se creó un genoma de referencia personalizado combinando Mus musculus GRCm38 y Toxoplasma gondii TGA4.44. Las lecturas se alinearon con el genoma mediante STAR v 2.7.2 y la expresión génica se midió con featureCounts v 2.0.0, utilizando la configuración predeterminada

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

### Indexación de genomas. 

# Explicación de porque use Bowtie2:
Aunque tanto Bowtie2 como STAR sirven para indexar y alinear, hay una diferencia clave en por qué tu comando es distinto (y probablemente mejor para transcriptómica):1. STAR es un alineador "Spliced"El texto que mencionaste usa Bowtie2, el cual es un alineador "DNA-centric". No maneja bien los splicing (las uniones entre exones donde se corta un intrón).Tu comando STAR está diseñado específicamente para RNA-seq. Al incluir --sjdbGTFfile y --sjdbOverhang 125, le estás enseñando a STAR dónde están las uniones de los genes para que, cuando lea el ARN, sepa cómo saltar de un exón a otro.2. Diferencias en tu comando:dual_genome.fa y dual_annotation.gtf: A diferencia del texto que solo usa el humano (GRCh38), tú estás creando un índice dual. Esto se hace normalmente cuando tienes ARN de dos fuentes (por ejemplo, humano + un virus, o humano + una bacteria) y quieres mapear todo al mismo tiempo para ver qué pertenece a quién.--sjdbOverhang 125: Esto lo optimizaste para el largo de tus lecturas (probablemente de 126 o 150 bp). Bowtie2 no utiliza este parámetro porque no "entiende" de forma nativa las uniones de los exones como lo hace STAR

# Explicación de porque no filtre los rRNA y tRNA para la parte de indexación y para el posterior mapeo:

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

### URGENTE CORRGIR Y REVISAR E ACA EN ADELANTE:
PENSAR COMO HACER ESTO ANTES DE MAPEAR Y QUE SE GUARDE BIEN DONDE SE TIEN QUE GUARDAR CADA ARCHIVO CON LOS NOMBRES CORRERTOS PARA NO CONFUNCDIRMA ADEMAS TENER EN CUENTRA QUE TENGO 2 CORRRIDAS DE LA MISMA  MUESTRA BIOLOGICA
<img width="984" height="283" alt="image" src="https://github.com/user-attachments/assets/7a075594-e243-4d08-9d5c-fc3374416755" />



### MAPEO STAR 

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

CODIGO:

``` nano union.replicas.tecnicas.sh ````

```
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH --mem=20G
#SBATCH -t 1-00:00:00
#SBATCH -o salida_merge.out
#SBATCH -e error_merge.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load samtools

ROOT_DIR=$(pwd)
TRATAMIENTOS=("28DPI" "120DPI")

for trat in "${TRATAMIENTOS[@]}"
do
    for dir_muestra in ${ROOT_DIR}/${trat}/muestra*/
    do
        NOMBRE_MUESTRA=$(basename "${dir_muestra}")
        MAPEO_DIR="${dir_muestra}/mapeo_star"
        MERGE_DIR="${dir_muestra}/mapeo_merged"

        mkdir -p "${MERGE_DIR}"

        BAM_LIST=$(find "${MAPEO_DIR}" -name "*Aligned.sortedByCoord.out.bam" | tr '\n' ' ')

        samtools merge \
            -f \
            -@ 8 \
            "${MERGE_DIR}/${NOMBRE_MUESTRA}_${trat}_merged.bam" \
            ${BAM_LIST}

        samtools index "${MERGE_DIR}/${NOMBRE_MUESTRA}_${trat}_merged.bam"
    done
done

```
Aclaración: debo revisar en que formato salieron los archivos de trimitin porque sino fino no corre debo revisar si valen o no compirmidos para coregri los nomrbes ya demas sino la forma de lectura zcat o cat dependiendo sie sta o no comprimido.)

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

# Directorio raíz del proyecto (donde se ejecuta el script)
ROOT_DIR=$(pwd)

TRATAMIENTOS=("28DPI" "120DPI")

for trat in "${TRATAMIENTOS[@]}"
do
    cd "${ROOT_DIR}/${trat}"

    for dir_muestra in muestra*/
    do
        cd "${ROOT_DIR}/${trat}/${dir_muestra}"

        # Crear carpeta de resultados de mapeo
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


### Separarlo mapeado solo pata _Toxoplasma gondii_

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

### Remoción de rRNA despues de la alineación: [Link](https://pmc.ncbi.nlm.nih.gov/articles/PMC7854901/) Aunque estuve leyendo y no se en que parte es que lo hace...


```
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH --mem=20G
#SBATCH -t 1-00:00:00
#SBATCH -o salida_conteo.out
#SBATCH -e error_conteo.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load subread  # módulo de featureCounts, verifica el nombre en tu cluster
ROOT_DIR=$(pwd)
```

###  Filtrar rRNA y tRNA del GTF de RATÓN (Ensembl)  Y conteo de genes.

```
grep -v 'gene_biotype "rRNA"'    mouse_GRCm39_v115.gtf | \
grep -v 'gene_biotype "Mt_rRNA"'                       | \
grep -v 'gene_biotype "tRNA"'                          | \
grep -v 'gene_biotype "Mt_tRNA"'                       \
> mouse_GRCm39_v115_noRibonoTRNA.gtf

grep -v -i 'rRNA\|ribosomal_RNA\|tRNA\|transfer_RNA' toxo_TGA4.gtf > toxo_TGA4_noRibonoTRNA.gtf
cat mouse_GRCm39_v115_noRibonoTRNA.gtf toxo_TGA4_noRibonoTRNA.gtf > dual_annotation_clean.gtf
BAM_FILES=$(find ${ROOT_DIR}/28DPI ${ROOT_DIR}/120DPI \
            -path "*/mapeo_star/*Aligned.sortedByCoord.out.bam" \
            | tr '\n' ' ')


mkdir -p ${ROOT_DIR}/conteos
featureCounts \
    -T 8 \
    -p \
    --countReadPairs \
    -a ${ROOT_DIR}/dual_annotation_clean.gtf \
    -o ${ROOT_DIR}/conteos/counts_dual.txt \
    ${BAM_FILES}
```

# El programa tiene una "segunda oportunidad" de revisar esa lectura. Si ve que esa lectura también encaja en un gen del ratón, la marcará como ambigua y la borrará.

Explicación: Cuando la herramienta de conteo (como featureCounts) procesa tus lecturas, lee el GTF combinado como si fuera un solo mapa. Si una lectura mapea en un lugar que "casualmente" existe tanto en el genoma del ratón como en el de Toxo, al tener ambos en el mismo GTF, el programa detecta que esa lectura "cae en dos genes distintos" al mismo tiempo. Al ver esta ambigüedad (multimapping), el programa la descarta automáticamente y no la cuenta.Si usaras solo el GTF de Toxo, el programa no vería el gen del ratón. Por lo tanto, no detectaría la ambigüedad y contaría esa lectura errónea como si fuera de Toxo. Al final, solo tienes que filtrar tu tabla de resultados y quedarte con las filas cuyos IDs correspondan a Toxoplasma; los genes de ratón simplemente aparecerán con sus conteos aparte, permitiéndote ignorarlos con total seguridad de que no "ensuciaron" tus datos del parásito.
Se prioriza la exclusividad me interesa que lo que encuentre sea exclusivo para el parásito. Si una secuencia es idéntica en el ratón y en el parásito, no tengo forma de saber de quién es es mejor excluirla.

### Filtrar genes de raton de la matrix de conteo. (TOCA REVISAR SI LO HAGO POR MUESTRAS CARPETAS A MANO O LO HAGO EN CODIGO PERO QUE SI ES EN CODIGO .SH ES MEJOR PERO PODRIA ACOMIDA R EL DCODIGO PARA QUE NO SE ME GENEREN UN MONTON DE ARCJIVOS INTERMEDIOS EN EL PROCESO)

``` head -n 10 tu_archivo_de_conteos.txt ```

``` cut -f1 tu_archivo_de_conteos.txt | cut -c1-5 | sort | uniq ```
#Filtro final:
head -n 1 tu_archivo_de_conteos.txt > matriz_final_toxo.txt
grep "^TG o patron_genes_toxo" tu_archivo_de_conteos.txt >> matriz_final_toxo.txt

<img width="541" height="394" alt="image" src="https://github.com/user-attachments/assets/df568e04-3398-45ea-957b-5d3fb6dd226d" />


### Análisis de expresión diferencial de genes... R estudio pensar en el codigo.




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




