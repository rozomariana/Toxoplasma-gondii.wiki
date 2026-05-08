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

```nano FilterUncorrectabled.sh```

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




### QUITAR ARNr:

Explicación de parámetros clave:--ref: Ruta a los archivos FASTA de SILVA. Puedes añadir múltiples bases de datos.--reads: Se pone dos veces para R1 y R2.--aligned: Nombre para el archivo que contendrá el ARNr detectado (lo que vas a descartar).--other: Nombre para las lecturas limpias (ARNm y otros), que usarás para el mapeo.--fastx: Genera la salida en formato FASTQ.--paired_in: Mantiene ambos archivos de la pareja juntos si uno de los dos es ARNr.
# 1. Definir rutas a las bases de datos SILVA (ejemplos comunes)
REF_1="silva-bac-16s-id90.fasta"
REF_2="silva-euk-18s-id95.fasta"
REF_3="silva-euk-28s-id98.fasta"

# 2. Ejecutar SortMeRNA

````
sortmerna --ref $REF_1 --ref $REF_2 --ref $REF_3 \
          --reads reads_R1.fastq --reads reads_R2.fastq \
          --workdir ./sortmerna_out \
          --aligned rRNA_reads \
          --other non_rRNA_reads \
          --fastx \
          --paired_in \
          --out2 \
          --threads 8

````
### _EXPLICAR Y CORREGIR VERIFICACION DE LOS NOMBRESSSS_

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

#Para calcular el valor de sjdbOverhang ejemplo:
```zcat 28DPI_1_SRR9667917_1.fastq.gz | sed -n '2p' | wc -c ```

###  Indexación de genomas. 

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
(debo revisar en que formato salieron los archivos de trimitin porque sino fino no corre debo revisar si valen o no compirmidos para coregri los nomrbes ya demas sino la forma de lectura zcat o cat dependiendo sie sta o no comprimido.)

```nano mapeoSTAR.sh ```

```
#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 6-00:00:00
#SBATCH -o salida_mapeo_star.out
#SBATCH -e error_mapeo_star.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load star/2.7.10b
TRATAMIENTOS=("28DPI" "120DPI")

for trat in "${TRATAMIENTOS[@]}"
do

    cd "$trat"

    for dir_muestra in muestra*/
    do

        cd "$dir_muestra"

        mkdir -p mapeo_star

        for line in $(cat nombres_archivos.txt)
        do

            STAR \
            --runThreadN 8 \
            --genomeDir ../../../STAR_index_dual \
            --readFilesIn \
            trimming_final/${line}R1_paired.fastq.gz \
            trimming_final/${line}R2_paired.fastq.gz \
            --readFilesCommand zcat \
            --outFileNamePrefix mapeo_star/${line} \
            --outSAMtype BAM SortedByCoordinate

        done

        cd ..

    done

    cd ..

done
```

``` sbatch mapeoSTAR.sh  ```

### SEPARAR LAS SECUENCIAS DE TOXOPLASMA:

``` nano toxo_chr.txt ```

```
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
```

### COREGIR Y HACER QUE SE HAGA TODO EN UN SOLO CODIGO PRAA NO HACERLO CARPETA POR CARPETA 
samtools view -b alineado.bam $(cat toxo_chr.txt) > toxo_only.bam
EJ:
samtools view -b 28DPI_muestra1.bam $(cat toxo_chr.txt) > 28DPI_muestra1_toxo.bam

### IDEA DESPUES DE MAPEO SOLO GUIA:
samtools view -h archivo.bam "TGME49_chrI"
featureCounts -a toxo_TGA4.gtf
<img width="881" height="298" alt="image" src="https://github.com/user-attachments/assets/46fbb645-bcb0-463e-bad8-f19f4dae0ef4" />


### CODIGOS DE LOS CONTEOSS 
