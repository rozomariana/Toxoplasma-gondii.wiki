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

## Descargas
```
rsync -avz -e "ssh -i bio.pt.pem -p 53841" --include="*/" --include="*.genes.results" --exclude="*" bio.pt@loginpub-hpc.urosario.edu.co:/home/bio.pt/data/marianarozor/proyecto/archivos/ /mnt/c/Users/Mariana\ Rozo/Downloads/proyecto_toxo/
```

## EL R del cluster no tenia todos los paquetes

# Análisis R studio

```
if (!require("BiocManager", quietly = TRUE))
  install.packages("BiocManager")
BiocManager::install(c("tximport", "DESeq2", "pheatmap", "VennDiagram", "matrixStats", "ggrepel", "dplyr", "ggplot2"))

library(tximport)        # Importar cuantificaciones RSEM
library(DESeq2)          # Expresión diferencial
library(ggplot2)         
library(ggrepel)         # Etiquetas sin solapamiento en volcano
library(pheatmap)        # Heatmaps
library(VennDiagram)     
library(grid)            # Renderizar objetos Venn
library(dplyr)           
library(matrixStats)     # rowVars para heatmap

BASE_DIR <- "C:/Users/Mariana Rozo/Downloads/proyecto_toxo/Conteos"
setwd(BASE_DIR)

col_28DPI  <- "#2E86AB" 
col_120DPI <- "#7B2FBE"   
heatmap_pal <- colorRampPalette(c("#08306B", "#2171B5", "#4DBBBD", "#F7F7F7", "#9970AB", "#40004B"))(100)
volcano_cols <- c("Up in 120DPI" = "#7B2FBE", "Down in 120DPI" = "#2E86AB", "Not significant" = "grey75")

theme_sci <- function() {
  theme_classic(base_size = 13) +
    theme(
      plot.title    = element_text(hjust = 0.5, face = "bold", size = 14),
      plot.subtitle = element_text(hjust = 0.5, color = "grey40", size = 11),
      axis.title    = element_text(face = "bold"),
      legend.title  = element_text(face = "bold"),
      legend.background = element_rect(fill = "white", color = "grey85"),
      legend.margin = margin(4, 8, 4, 8),
      panel.grid.major = element_line(color = "grey92"),
      plot.margin = margin(15, 15, 15, 15)
    )
}

files <- list.files(path = BASE_DIR, pattern = "\\.genes\\.results$", recursive = FALSE, full.names = TRUE)
if (length(files) == 0) stop("No se encontraron archivos .genes.results en ", BASE_DIR)

get_meta_local <- function(f) {
  fname <- basename(f)
  parts <- strsplit(fname, "_")[[1]]
  data.frame(
    file        = f,
    tratamiento = parts[1],
    muestra     = paste0("muestra", parts[2]),
    run         = tools::file_path_sans_ext(parts[3]),
    sample_id   = tools::file_path_sans_ext(fname),
    stringsAsFactors = FALSE
  )
}

meta <- do.call(rbind, lapply(files, get_meta_local))
rownames(meta) <- meta$sample_id
names(files)   <- meta$sample_id

txi <- tximport(files, type = "rsem", txIn = FALSE, txOut = FALSE)
txi$length[txi$length == 0] <- 1

colData <- data.frame(
  condition = factor(meta$tratamiento, levels = c("28DPI", "120DPI")),
  muestra   = factor(meta$muestra),
  run       = factor(meta$run),
  row.names = meta$sample_id
)

dds <- DESeqDataSetFromTximport(txi, colData = colData, design = ~ condition)
keep <- rowSums(counts(dds)) >= 10
dds  <- dds[keep, ]

dds <- DESeq(dds)
res <- results(dds, contrast = c("condition", "120DPI", "28DPI"), alpha = 0.05)

res_df <- as.data.frame(res)
res_df$gene <- rownames(res_df)

res_df <- res_df %>%
  mutate(
    significance = case_when(
      padj < 0.05 & log2FoldChange >  2 ~ "Up in 120DPI",
      padj < 0.05 & log2FoldChange < -2 ~ "Down in 120DPI",
      TRUE                               ~ "Not significant"
    )
  )

sig_up   <- res_df %>% filter(significance == "Up in 120DPI")
sig_down <- res_df %>% filter(significance == "Down in 120DPI")

rld <- rlog(dds, blind = FALSE)

pca_data   <- plotPCA(rld, intgroup = "condition", returnData = TRUE)
percentVar <- round(100 * attr(pca_data, "percentVar"))
p_pca <- ggplot(pca_data, aes(x = PC1, y = PC2, color = condition, shape = condition)) +
  geom_point(size = 5, alpha = 0.9) +
  scale_color_manual(values = c("28DPI" = col_28DPI, "120DPI" = col_120DPI), name = "Condición") +
  scale_shape_manual(values = c("28DPI" = 16, "120DPI" = 17), name = "Condición") +
  labs(
    title    = "Análisis de Componentes Principales (PCA)",
    subtitle = expression(italic("Toxoplasma gondii") ~ "· 28DPI vs 120DPI"),
    x        = paste0("PC1: ", percentVar[1], "% varianza explicada"),
    y        = paste0("PC2: ", percentVar[2], "% varianza explicada")
  ) +
  theme_sci()
ggsave("PCA_28DPI_120DPI.pdf", p_pca, width = 7, height = 6)

top_genes <- res_df %>% filter(!is.na(padj), significance != "Not significant") %>% arrange(padj) %>% slice_head(n = 20)
res_df_plot <- res_df %>% filter(!is.na(log2FoldChange), !is.na(padj))

p_volcano <- ggplot(res_df_plot, aes(x = log2FoldChange, y = -log10(padj), color = significance)) +
  geom_point(alpha = 0.5, size = 1.8) +
  geom_text_repel(data = top_genes, aes(label = gene), size = 3, fontface = "italic", max.overlaps = 20, box.padding = 0.4, segment.color = "grey60") +
  scale_color_manual(values = volcano_cols, name = expression(bold("Expresión (120DPI vs 28DPI)"))) +
  geom_vline(xintercept = c(-1, 1), linetype = "dashed", color = "grey40", linewidth = 0.6) +
  geom_hline(yintercept = -log10(0.05), linetype = "dashed", color = "grey40", linewidth = 0.6) +
  annotate("text", x = max(res_df_plot$log2FoldChange, na.rm = TRUE) * 0.85, y = max(-log10(res_df_plot$padj), na.rm = TRUE) * 0.95, label = paste0("Up: ", nrow(sig_up)), color = col_120DPI, fontface = "bold", size = 4) +
  annotate("text", x = min(res_df_plot$log2FoldChange, na.rm = TRUE) * 0.85, y = max(-log10(res_df_plot$padj), na.rm = TRUE) * 0.95, label = paste0("Down: ", nrow(sig_down)), color = col_28DPI, fontface = "bold", size = 4) +
  labs(title = "Volcano Plot: 120DPI vs 28DPI", subtitle = expression(italic("Toxoplasma gondii") ~ "· padj < 0.05 · |log"[2]*"FC| > 1"), x = expression(log[2]~"Fold Change"), y = expression(-log[10]~"(padj)")) +
  theme_sci()
ggsave("Volcano_28DPI_120DPI.pdf", p_volcano, width = 9, height = 7)

top_var <- order(rowVars(assay(rld)), decreasing = TRUE)[1:min(100, nrow(rld))]
mat      <- assay(rld)[top_var, ]
mat      <- mat - rowMeans(mat)  
annotation_col <- data.frame(Condición = colData$condition, row.names = rownames(colData))
ann_colors <- list(Condición = c("28DPI" = col_28DPI, "120DPI" = col_120DPI))

pheatmap(
  mat, color = heatmap_pal, annotation_col = annotation_col, annotation_colors = ann_colors,
  show_rownames = FALSE, show_colnames = TRUE, cluster_rows = TRUE, cluster_cols = TRUE, border_color = NA,
  main = "Top 100 genes variables 120DPI vs 28DPI", fontsize = 11, fontsize_col = 10, angle_col = 45,
  legend_breaks = c(min(mat), 0, max(mat)), legend_labels = c("Baja expresión", "Media", "Alta expresión"),
  filename = "Heatmap_top100_28DPI_120DPI.pdf", width = 9, height = 11
)

norm_counts <- counts(dds, normalized = TRUE)
muestras_28  <- rownames(colData)[colData$condition == "28DPI"]
muestras_120 <- rownames(colData)[colData$condition == "120DPI"]
genes_28  <- rownames(norm_counts)[rowMeans(norm_counts[, muestras_28, drop = FALSE]) > 5]
genes_120 <- rownames(norm_counts)[rowMeans(norm_counts[, muestras_120, drop = FALSE]) > 5]

venn_obj <- venn.diagram(
  x = list("28DPI" = genes_28, "120DPI" = genes_120), filename = NULL, col = "transparent", fill = c(col_28DPI, col_120DPI), alpha = 0.55,
  label.col = "white", cex = 2.2, fontface = "bold", fontfamily = "sans", cat.col = c(col_28DPI, col_120DPI), cat.cex = 1.6, cat.fontface = "bold", cat.dist = c(0.05, 0.05), margin = 0.08,
  main = expression("Genes expresados: 28DPI vs 120DPI — " * italic("T. gondii")), main.cex = 1.3, main.fontface = "bold", sub = "Conteos normalizados promedio > 5", sub.cex = 1.0, sub.col = "grey40"
)

pdf("Venn_genes_expresados.pdf", width = 7, height = 6)
grid.newpage()
grid.draw(venn_obj)
dev.off()

write.csv(res_df,   "DEG_resultados_completos_120DPI_vs_28DPI.csv", row.names = FALSE)
write.csv(sig_up,   "DEG_upregulados_120DPI.csv",   row.names = FALSE)
write.csv(sig_down, "DEG_downregulados_120DPI.csv",  row.names = FALSE)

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
