
Archivo .sh para descargar simultaneamiente las secueneias a emplear, se realiza inicialmente:
Ingreso al cluster Caldas.

```ssh -i bio.pt.pem -p 53841 bio.pt@loginpub-hpc.urosario.edu.co```

Dirección inicial: /home/bio.pt/data/marianarozor

### Configuración de la estructura de directorios

```bash
mkdir proyecto
cd proyecto

mkdir originalgenoma
mkdir archivos

cd archivos
mkdir 120DPI
mkdir 28DPI

cd 120DPI
mkdir muestra1
mkdir muestra2
cd ..

cd 28DPI
mkdir muestra1
mkdir muestra3
cd ../..

mkdir original_fastq
cd original_fastq
nano descargaseqfastq.sh
```

### Descargas
Formato archivo bash descargaseqfastq.sh:
```#!/bin/bash
#SBATCH -p dev
#SBATCH -N 1
#SBATCH -n 4
#SBATCH -t 1-00:00:00
#SBATCH -o salida_descargas.out
#SBATCH -e error_descargas.err

DIR_ORIG=/home/bio.pt/data/marianarozor/proyecto/original_fastq
DIR_120=/home/bio.pt/data/marianarozor/proyecto/archivos/120DPI
DIR_28=/home/bio.pt/data/marianarozor/proyecto/archivos/28DPI

descargar() {
    url=$1
    out=$2
    wget -c -O "$DIR_ORIG/$out" "$url"
}

# 28 DPI muestra 1
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/007/SRR9667917/SRR9667917_1.fastq.gz 28DPI_1_SRR9667917_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/007/SRR9667917/SRR9667917_2.fastq.gz 28DPI_1_SRR9667917_2.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/008/SRR9667918/SRR9667918_1.fastq.gz 28DPI_1_SRR9667918_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/008/SRR9667918/SRR9667918_2.fastq.gz 28DPI_1_SRR9667918_2.fastq.gz

# 28 DPI muestra 3
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/009/SRR9667919/SRR9667919_1.fastq.gz 28DPI_3_SRR9667919_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/009/SRR9667919/SRR9667919_2.fastq.gz 28DPI_3_SRR9667919_2.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/000/SRR9667920/SRR9667920_1.fastq.gz 28DPI_3_SRR9667920_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/000/SRR9667920/SRR9667920_2.fastq.gz 28DPI_3_SRR9667920_2.fastq.gz

# 120 DPI muestra 2
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/005/SRR9667925/SRR9667925_1.fastq.gz 120DPI_2_SRR9667925_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/005/SRR9667925/SRR9667925_2.fastq.gz 120DPI_2_SRR9667925_2.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/006/SRR9667926/SRR9667926_1.fastq.gz 120DPI_2_SRR9667926_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/006/SRR9667926/SRR9667926_2.fastq.gz 120DPI_2_SRR9667926_2.fastq.gz

# 120 DPI muestra 3
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/007/SRR9667927/SRR9667927_1.fastq.gz 120DPI_3_SRR9667927_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/007/SRR9667927/SRR9667927_2.fastq.gz 120DPI_3_SRR9667927_2.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/008/SRR9667928/SRR9667928_1.fastq.gz 120DPI_3_SRR9667928_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/008/SRR9667928/SRR9667928_2.fastq.gz 120DPI_3_SRR9667928_2.fastq.gz

for f in "$DIR_ORIG"/120DPI_*.fastq.gz; do
    [ -f "$f" ] && cp "$f" "$DIR_120/"
done

for f in "$DIR_ORIG"/28DPI_*.fastq.gz; do
    [ -f "$f" ] && cp "$f" "$DIR_28/"
done
  ``` 

Control X: Y, enter
```nohup bash descargasfastq.sh &```

```tail -f nohup.out```

```salloc -N 1 -n 4 -p dev ```

```module load fastqc ```

Por cada carpeta de muestras dentro de cada tratamiento realice lo siguiente:

```fastqc *.fastq.gz ```

```mkdir fastqcbefore ```

```mv *.html fastqcbefore/ ```

### Descarga de archivos .html desde la terminal de mi computador:

```bash
rsync -rvm -e 'ssh -i bio.pt.pem -p 53841' \
--include='*/' \
--include='*fastqcbefore/***' \
--include='*.html' \
--exclude='*' \
bio.pt@loginpub-hpc.urosario.edu.co:/home/bio.pt/data/marianarozor/proyecto/archivos/ \
/mnt/c/Users/Mariana\ Rozo/Downloads/
```

---

### Explicación de los comandos:

*   **`rsync -rvm`**: 
    *   `r`: Permite que el código viaje a través de todas las subcarpetas (recursivo).
    *   `v`: Muestra el nombre de los archivos durante la transferencia.
    *   `m`: Limpia el resultado para evitar que se descarguen carpetas vacías que no contengan archivos `.html`.
*   **`--include='*/'`**: Otorga permiso de entrar en cualquier nivel de carpetas.
*   **`--include='*fastqcbefore/***'` e `--include='*.html'`**: Instrucción para buscar específicamente las carpetas `fastqcbefore` y seleccionar todos los archivos con extensión `.html`.
*   **`--exclude='*'`**: Prohíbe descargar cualquier archivo que no cumpla con las instrucciones de inclusión anteriores.

##Visualización de fastqc.html por R1 y R2 (De cada muestra) [fastqcbefore]("RUTAACCESOCARPETA")
