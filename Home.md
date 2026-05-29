_**¡Bienvenidos!**_
A continuación, se presenta el código y el flujo de trabajo (pipeline) bioinformático empleado para el desarrollo del proyecto:

"**Análisis de expresión diferencial de genes de Toxoplasma gondii ME49 durante la infección crónica temprana y tardía."**

Para facilitar el seguimiento y la reproducibilidad de los análisis, la documentación se encuentra organizada de forma cronológica en la barra lateral. Se recomienda seguir las secciones en el orden establecido para ejecutar correctamente el paso a paso del flujo de trabajo:

1. Descarga de genomas y anotaciones: Obtención de las secuencias de referencia y archivos de características génicas.
2. Descarga de archivos Fastq y Control de Calidad inicial: Recuperación de los datos crudos de secuenciación y evaluación de su calidad global.
3. Limpieza y filtrado de calidad: Procesamiento de las lecturas mediante la eliminación de adaptadores y bases de baja calidad.
4. Mapeo de Fastq a Genomas: Alineamiento y mapeo de las lecturas limpias contra el genoma de referencia de T. gondii ME49.
5. Conteo de genes: Cuantificación de los niveles de abundancia transcripcional por gen.
6. Análisis de Expresión Diferencial: Identificación y significancia estadística de los cambios en la expresión génica entre los estadios de la infección crónica.