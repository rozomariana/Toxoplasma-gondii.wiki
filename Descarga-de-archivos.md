
Archivo .sh para descargar simultaneamiente ,as seucencias a emplear, se realiza inicialmente:
Ingreso al cluster Caldas.

```ssh -i bio.pt.pem -p 53841 bio.pt@loginpub-hpc.urosario.edu.co```

```mkdir proyecto```

```cd proyecto```

```mkdir original_fastq```

```cd original_fastq```

```nano descargaseqfastq.sh```

Formato archivo .sh:

```#!/bin/bash
#SBATCH -p normal                 # Particion (cola)
#SBATCH -N 1                      # Numero de nodos
#SBATCH -n 2                      # Numero de nucleos
#SBATCH -t 0-12:00:00               # Limite de tiempo (12 horas)
#SBATCH -o salida_descargas.out          # Salida STDOUT
#SBATCH -e error_descargas.err           # Salida STDERR
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

# MOVERNOS A LA CARPETA DE TRABAJO
# ruta donde quiero guardar los archivos
cd /home/bio.pt/data/marianarozor/proyecto/original_fastq

echo "Iniciando descarga de datos..."

# 28_DPI_MUESTRA1
curl -L -C - -o 28DPI_1_SRR9667917_1.fastq.gz "https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/007/SRR9667917/SRR9667917_1.fastq.gz"
curl -L -C - -o 28DPI_1_SRR9667917_2.fastq.gz "https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/007/SRR9667917/SRR9667917_2.fastq.gz"
curl -L -C - -o 28DPI_1_SRR9667918_1.fastq.gz "https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/008/SRR9667918/SRR9667918_1.fastq.gz"
curl -L -C - -o 28DPI_1_SRR9667918_2.fastq.gz "https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/008/SRR9667918/SRR9667918_2.fastq.gz"

# 28_DPI_MUESTRA3
curl -L -C - -o 28DPI_3_SRR9667919_1.fastq.gz "https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/009/SRR9667919/SRR9667919_1.fastq.gz"
curl -L -C - -o 28DPI_3_SRR9667919_2.fastq.gz "https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/009/SRR9667919/SRR9667919_2.fastq.gz"
curl -L -C - -o 28DPI_3_SRR9667920_1.fastq.gz "https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/000/SRR9667920/SRR9667920_1.fastq.gz"
curl -L -C - -o 28DPI_3_SRR9667920_2.fastq.gz "https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/000/SRR9667920/SRR9667920_2.fastq.gz"

# 120_DPI_MUESTRA2
curl -L -C - -o 120DPI_2_SRR9667925_1.fastq.gz "https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/005/SRR9667925/SRR9667925_1.fastq.gz"
curl -L -C - -o 120DPI_2_SRR9667925_2.fastq.gz "https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/005/SRR9667925/SRR9667925_2.fastq.gz"
curl -L -C - -o 120DPI_2_SRR9667926_1.fastq.gz "https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/006/SRR9667926/SRR9667926_1.fastq.gz"
curl -L -C - -o 120DPI_2_SRR9667926_2.fastq.gz "https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/006/SRR9667926/SRR9667926_2.fastq.gz"

# 120_DPI_MUESTRA3
curl -L -C - -o 120DPI_3_SRR9667927_1.fastq.gz "https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/007/SRR9667927/SRR9667927_1.fastq.gz"
curl -L -C - -o 120DPI_3_SRR9667927_2.fastq.gz "https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/007/SRR9667927/SRR9667927_2.fastq.gz"
curl -L -C - -o 120DPI_3_SRR9667928_1.fastq.gz "https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/008/SRR9667928/SRR9667928_1.fastq.gz"
curl -L -C - -o 120DPI_3_SRR9667928_2.fastq.gz "https://ftp.sra.ebi.ac.uk"  ``` 

Control X: Y enter

Afuera del archivo:
```salloc```
```sbash descargaseqfastq.sh```
```squeue descargaseqfastq.sh```