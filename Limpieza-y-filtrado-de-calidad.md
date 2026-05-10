# Flujo de trabajo:

WEIMAR DIO QUE REVISALA LA INFO DE CALIDAD COMO CANTIDAD DE ARN Y DEMAS Y SABER SI ES SOLO ARNm o ARNr para saber si debo vfilyrar y que le me 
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

###  Direcciones:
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

# Rcorrector
Este codigo se corrió en cada una de las direcciones mencionadas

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

# FilterUncorrectabled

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

**Dirección:** ```cd /home/bio.pt/data/marianarozor/proyecto/archivos/ ```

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

# Trimomatic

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






