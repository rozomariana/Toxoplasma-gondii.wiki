
# Filtrar rRNA y tRNA del GTF de RATÓN (Ensembl)  Y conteo de genes. [Link](https://pmc.ncbi.nlm.nih.gov/articles/PMC7854901/) Aunque estuve leyendo y no se en que parte es que lo hace...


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

grep -v 'gene_biotype "rRNA"'    mouse_GRCm39_v115.gtf | \
grep -v 'gene_biotype "Mt_rRNA"'                       | \
grep -v 'gene_biotype "tRNA"'                          | \
grep -v 'gene_biotype "Mt_tRNA"'                       \
> mouse_GRCm39_v115_noRibonoTRNA.gtf

grep -v -i 'rRNA\|ribosomal_RNA\|tRNA\|transfer_RNA' toxo_TGA4.gtf > toxo_TGA4_noRibonoTRNA.gtf
cat mouse_GRCm39_v115_noRibonoTRNA.gtf toxo_TGA4_noRibonoTRNA.gtf > dual_annotation_clean.gtf

```

# CUAL EMPLEO RSEM (articulo base ) o htseq-count (tatiana) ??

```
nano conteos.sh

#!/bin/bash
#SBATCH -p dev
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 10:00:00
#SBATCH -o salida_conteo_matrix.out
#SBATCH -e error_conteo_matrix.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

ROOT_DIR=$(pwd)
#TIENE QUE USAR LOS FILTRASDO DE MAPEO SOLO TOXO
BAM_FILES=$(find ${ROOT_DIR}/28DPI ${ROOT_DIR}/120DPI \
            -path "*/mapeo_TOXOstar/*Aligned.sortedByCoord.out.bam" \
            | tr '\n' ' ')

mkdir -p ${ROOT_DIR}/conteos
APP=/datacnmat01/ciencias/appsbio/conda/envs/appsb/bin
for line in $(cat nombres_archivos.txt)
do
$APP/htseq-count \
  --format=bam \
  --order=pos \
  --mode=intersection-strict \
  --stranded=reverse \
  --minaqual=1 \
  --type=exon \
  --idattr=gene_id \
  $line.bam \
  chr22_with_ERCC92.gtf > ${line}_gene.tsv
done

join UHR_Rep1_gene.tsv UHR_Rep2_gene.tsv | join - UHR_Rep3_gene.tsv | join - HBR_Rep1_gene.tsv | join - HBR_Rep2_gene.tsv | join - HBR_Rep3_gene.tsv > gene_read_counts_table_all.tsv
echo "GeneID UHR_Rep1 UHR_Rep2 UHR_Rep3 HBR_Rep1 HBR_Rep2 HBR_Rep3" > header.txt
cat header.txt gene_read_counts_table_all.tsv > head_gene_read_counts_table_all.tsv
head -n -5 head_gene_read_counts_table_all.tsv > final_gene_read_counts_table_all.tsv

rsem-calculate-expression \
    --num-threads 8 \
    --paired-end \
    --strandedness reverse \
    --star \
    --star-gzipped-read-file \
    lecturas_R1.fastq.gz lecturas_R2.fastq.gz \
    /ruta/salida/referencia/nombre_prefijo \
    /ruta/resultados/nombre_muestra


```


# El programa tiene una "segunda oportunidad" de revisar esa lectura. Si ve que esa lectura también encaja en un gen del ratón, la marcará como ambigua y la borrará.

**Explicación: **Cuando la herramienta de conteo (como featureCounts) procesa tus lecturas, lee el GTF combinado como si fuera un solo mapa. Si una lectura mapea en un lugar que "casualmente" existe tanto en el genoma del ratón como en el de Toxo, al tener ambos en el mismo GTF, el programa detecta que esa lectura "cae en dos genes distintos" al mismo tiempo. Al ver esta ambigüedad (multimapping), el programa la descarta automáticamente y no la cuenta.Si usaras solo el GTF de Toxo, el programa no vería el gen del ratón. Por lo tanto, no detectaría la ambigüedad y contaría esa lectura errónea como si fuera de Toxo. Al final, solo tienes que filtrar tu tabla de resultados y quedarte con las filas cuyos IDs correspondan a Toxoplasma; los genes de ratón simplemente aparecerán con sus conteos aparte, permitiéndote ignorarlos con total seguridad de que no "ensuciaron" tus datos del parásito.
Se prioriza la exclusividad me interesa que lo que encuentre sea exclusivo para el parásito. Si una secuencia es idéntica en el ratón y en el parásito, no tengo forma de saber de quién es es mejor excluirla.

# Filtrar genes de raton de la matrix de conteo. (**TOCA REVISAR SI LO HAGO POR MUESTRAS CARPETAS A MANO O LO HAGO EN CODIGO PERO QUE SI ES EN CODIGO .SH ES MEJOR PERO PODRIA ACOMIDA R EL DCODIGO PARA QUE NO SE ME GENEREN UN MONTON DE ARCJIVOS INTERMEDIOS EN EL PROCESO)**

``` head -n 10 tu_archivo_de_conteos.txt ```

``` cut -f1 tu_archivo_de_conteos.txt | cut -c1-5 | sort | uniq ```
#Filtro final:
head -n 1 tu_archivo_de_conteos.txt > matriz_final_toxo.txt
grep "^TG o patron_genes_toxo" tu_archivo_de_conteos.txt >> matriz_final_toxo.txt

<img width="541" height="394" alt="image" src="https://github.com/user-attachments/assets/df568e04-3398-45ea-957b-5d3fb6dd226d" />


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
