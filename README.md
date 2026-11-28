# Análisis SNPs-RADseq
Este repositorio contiene un pipeline diseñado para el procesamiento y análisis de SNPs obtenidos a partir de datos RADseq (Restriction-site Associated DNA Sequencing).  El objetivo principal es establecer un flujo de trabajo reproducible para la identificación, filtrado y análisis de SNPs en estudios de genómica poblacional.

## Pipeline para el procesamiento de datos de RADseq
 
A continuación se describen los pasos a seguir desde la obtención de datos crudos single-end de HiSeq hasta la construcción de la matriz final de SNPs en formato .vcf. (utilizado por la mayoría de los programas)
Este tutorial incluye el acceso al servidor de genética y el trabajo con scripts de R en la computadora personal. 

El objetivo es exponer una guía con los pasos necesarios para que los estudiantes (con conocimeintos básicos de bash) sean capaces de procesar sus datos y garantizar su reproducibilidad.

**Programas empleados en bash**
- FastQC
- Trimmomatic
- Fastp (En caso de no encontrar algún filtro en Trimmomatic)
- ipyrad
- VCFtools
---

### 1. Subir archivos .fastq.gz al servidor
En mi computadora, agrupar todos los datos crudos (R1 y R2) en una carperta denominada _01.DataReady_

En la terminal local colocar la siguiente instrucción:
/scp sirve para copiar cosas de mi cp al servidor y viceversa/
`$ scp -r -P 1967 sharon@132.248.15.41:/home/sharon/01.FastQC_crudos/*fastqc.html C:/Users/sharo/Desktop`
Comando para descomprimir
`tar -xzvf rad_curso.tar.gz`

La carpeta 01.DataReady debió ser creada previamente en el usuario del servidor

### 1.1 Copiar los archivos de otro usuario del servidor
Crear la carpeta 01.DataReady y colocarse en ella
`cp /home/sharon/* .`

### 1.2 Visualizar un archivo fastq
`head archivo.fastq`
`zcat archivo.fastq.gz | head -n 20`

### 2. Conectarse al servidor

`ssh sharon@132.248.15.41 -p 1967 -o ServerAliveInterval=60`

Dentro de la carperta _01.DataReady_, verificar la cantidad de secuencias subidas
`ls | wc -l`

### 3. Visualizar la calidad de los datos crudos con FastQC
`fastqc *.fastq.gz`

Como resultado se van a generar archivos .html y .zip. 

Para mantener el orden, crear una nueva carpeta denominada _02.FastQC_crudos_ en /home/usuario/
 
Entrar a la carpeta _01.FastQC_crudos_ y mover los .html y los .zip 
`mv /home/sharon/01.DataReady/*.html .`
`mv /home/sharon/01.DataReady/*.zip .`

Mover los archivos.html del servidor a la computadora local para poder visualizarlos
Hacerlo desde la terminal del cp, no desde la del servidor
`$ scp -r -P 1967 sharon@132.248.15.41:/home/sharon/01.FastQC_crudos/*fastqc.html C:/Users/sharo/Desktop`

Abrir los .html, visualizar la calidad y definir los parámetros de limpieza.
Jugar con los parámetros para determinar que filtros me dejan la mayor cantidad de lecturas de la mejor calidad posible.

### 4. Limpieza de datos en [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic)

En home/usuario, crear la carpeta _03.Trimmomatic_ donde se guardaràn los resultados de la corrida

# Prueba filtros Trimmomatic con una sola muestra pair-end

`trimmomatic PE -threads 8 -phred33 -trimlog /home/sharon/03.Trimmomatic/SduCas01_triminfo.txt /home/sharon/01.DataReady/SduCas01_R1.fastq.gz /home/sharon/01.DataReady/SduCas01_R2.fastq.gz  /home/sharon/03.Trimmomatic/SduCas01_R1_trimm.fastq.gz  /home/sharon/03.Trimmomatic/SduCas01_R1_unpair.fastq.gz  /home/sharon/03.Trimmomatic/SduCas01_R2_trimm.fastq.gz  /home/sharon/03.Trimmomatic/SduCas01_R2_unpair.fastq.gz ILLUMINACLIP:/home/bio/bin/Trimmomatic/adapters/TruSeq3-PE-2.fa:2:30:10 HEADCROP:14 SLIDINGWINDOW:5:25 MINLEN:130
`
PE - pair end, importante especificarselo al programa.

# Loop para Trimmomatic con pair-end (PE). Para más información consulta [aquí](https://hoytpr.github.io/bioinformatics-semester/materials/loop-extra/)

`cd /home/sharon/01.DataReady`
    
    for infile in *_R1.fastq.gz ;
    do
       base=$(basename "${infile}" _R1.fastq.gz) ;
    trimmomatic PE -threads 8 -phred33 \
    -trimlog /home/sharon/03.Trimmomatic/${base}_triminfo.txt \
    ${infile} \
    ${base}_R2.fastq.gz \
    /home/sharon/03.Trimmomatic/${base}_R1_trimm.fastq.gz \
    /home/sharon/03.Trimmomatic/${base}_R1_unpair.fastq.gz \
    /home/sharon/03.Trimmomatic/${base}_R2_trimm.fastq.gz \
    /home/sharon/03.Trimmomatic/${base}_R2_unpair.fastq.gz \
    ILLUMINACLIP:/home/bio/bin/Trimmomatic/adapters/TruSeq3-PE-2.fa:2:30:10 \
    HEADCROP:14 \
    SLIDINGWINDOW:5:25 \
    MINLEN:130 ;
    done`

Se van a generar archivos con terminación _trim.fastq.gz_ (son los de interés) y _un_trim.fastq.gz_ (son reads no pareados, no son de interés para los análisis posteriores).

### 5. Visualizar la calidad de los datos limpios con FastQC

`fastqc *trimm.fastq.gz`

Nuevamente, se generan archivos .html y .zip

Para mantener el orden, crear una nueva carpeta denominada _04.FastQC_limpios_ en /home/usuario/
 
Entrar a la carpeta _04.FastQC_limpios_ y mover los .html y los .zip 

`mv /home/sharon/03.Trimmomatic/*.html .`
`mv /home/sharon/03.Trimmomatic/*.zip .`

Mover los archivos.html del servidor a la computadora local para poder visualizarlos

` scp -r -P 1967 sharon@132.248.15.41:/home/sharon/04.FastQC_limpios/*fastqc.html C:/Users/sharo/Desktop
`

Abrir los .html y verificar si mejoró la calidad. En caso de no mejorar, repetir a partir del paso 4, definiendo nuevos parámetros de limpieza.

### 6. Limpieza secuencias poly-G con fastp

Crear carpeta _05.Fastp_
Dentro de la carpeta correr el loop:

`for infile in *_R1_trimm.fastq.gz ; do     base=$(basename "${infile}" _R1_trimm.fastq.gz) ;     echo "Procesando muestra: ${base}" ;     /home/sharon/fastp     -i "${infile}"     -I "${base}_R2_trimm.fastq.gz"     -o "/home/sharon/05.Fastp/${base}_R1.trimmed.fastq.gz"     -O "/home/sharon/05.Fastp/${base}_R2.trimmed.fastq.gz"     --trim_poly_g     -h "/home/sharon/05.Fastp/${base}_fastp.html"     -j "/home/sharon/05.Fastp/${base}_fastp.json" ;     echo "Finalizada muestra: ${base}" ;     echo "--------------------------" ; done`

Volver al paso 5 para visualizar en fastqc (crear nueva carpeta  _06.Post_Fastqc_ donde guardarlos) y verificar la longuitud de los reads así como la eliminación de las secuencias poly-G

*Se observó exceso de A en la primer posición y que fastp si eliminó las colas poly-g pero dejó reads muy cortos

Para eliminar volver al paso 4 para limpiar con Trimmomatic solo utilizando los filtros MINLEN y HEADCROP

Crear carpeta _07.Trimmomatic_Ready_

`cd /home/sharon/05.Fastp`

 `for infile in *_R1.trimmed.fastq.gz
 do
         base=$(basename "${infile}" _R1.trimmed.fastq.gz)`

    trimmomatic PE -threads 8 -phred33 \
    -trimlog /home/sharon/07.Trimmomatic_Ready/${base}_triminfo.txt \
    "${infile}" \
    "${base}_R2.trimmed.fastq.gz" \
    /home/sharon/07.Trimmomatic_Ready/${base}_R1_trimm.fastq.gz \
    /home/sharon/07.Trimmomatic_Ready/${base}_R1_unpair.fastq.gz \
    /home/sharon/07.Trimmomatic_Ready/${base}_R2_trimm.fastq.gz \
    /home/sharon/07.Trimmomatic_Ready/${base}_R2_unpair.fastq.gz \
    HEADCROP:1 MINLEN:127
`done`
Volver al paso 5 para visualizar en fastqc (crear nueva carpeta  _08.Fastqc_Ready_ donde guardarlos).

Una vez obtenidos los .fastq con la calidad deseada, copiarlos  del servidor a la computadora local para respaldarlos. Estos serán los datos que se emplearán en los análisis posteriores. 

`scp -r -P 1967 usuario@132.248.15.41:/home/usuario/curso/02.Trimmomatic/*trim.fastq.gz /home/Usuario/Desktop/NGS/02.Trimmomatic`

### 6. SNPs _calling_ en ipyrad
Crear la carpeta _04.ipyrad_ en /home/usuario/
Entrar a la carpeta y activar el ambiente conda para correr el programa.

`conda activate ipyrad`

Crear el archivo de parámetros que emplea ipyrad. Colocar un nombre informativo que permita identificar la corrida. En este ejemplo U90M90

`ipyrad -n U90M90`

 Como resultado se obtendrá el archivo params-U90M90.txt. Este debe ser editado con el comando _nano_. Los parámetros deben ser modificados según el criterio del investigador. Se requieren varias corridas para definir el set de parámetros que optimiza el ensamblaje, permitiendo obtener el mayor número de SNPs de alta calidad, con bajo porcentaje de datos faltantes.
 Para más información consulta el [manual de ipyrad](https://ipyrad.readthedocs.io/en/master/6-params.html)
 
**A continuación, algunos parámetros importantes a considerar:**

- [1] [project_dir]: Especificar directorio de los archivos de salida.
- [4] [sorted_fastq_path]: Location of demultiplexed/sorted fastq files. _/ruta/*trim.fastq.gz_
- [5] [assembly_method]: Assembly method (denovo, reference, etc)
- [7] [datatype]: Datatype (see docs): rad, gbs, ddrad, etc. _pair3rad_
- [8] [restriction_overhang] _colocar el sitio de corte de mis enzimas: AATTC, CTAGC, CTAGA (para EcoR1, Xba y NheI)_
- [14] [clust_threshold]: Clustering threshold for de novo assembly. _Colocar el umbral de similitud para la creación de clusters (en este ejemplo 0.90) _Cual es el nivel de similitud que deben tener para ser considerados un locus_
- [21] [min_samples_locus]: Min # samples per locus for output. _Depende del tamaño de muestra y cuanto missing data acaptaré (ej. si tengo 60 muestras y solo aceptaré el 90% de missing data, en esta casilla debo colocar 54)_ 
- [22] [max_SNPs_locus]: Número máximo de SNPs por locus. _0.1 = 10%_
- [27] [output_formats]: Output formats (see docs). Colocar * para que genere todos los formatos posibles.

Una vez fijados los parámetros de la corrida modificando el params-U90M90, ya se puede correr ipyrad

`nohup ipyrad -p params-U90M90.txt -s 1234567 -c 24 -f --MPI > output.txt &` 
_Llamas el programa y le dices que lea el archivo de texto con los parámetros y escoger que pasos correr, que utilice 24 núcleos que es con lo que trabaja este servidor, f borra si hay otra corrida previa, MPI es corridas en paralelo para que no tarde tanto. output.txt es un archivo que me permite monitorear como va el programa para que pueda seguir utilizando mi terminal_ 
El programa sigue corriendo por un día aprox. aunque me desconecte del servidor

Dependiendo de la catidad de datos, la corrida puede ser lenta. Recomiendo utilizar _nohup_ para ir monitoreándola. 

Una vez culminada la corrida, verificar los resultados guardados en la carpeta _U90M90_outfiles_, archivo _U90M90_stats.txt_. 
El archivo **_U90M90.vcf_** va a contener la matriz de SNPs.
_Va a contener el número de SNPs para mi cantidad de individuos_

### 7. Filtrado adicional con VCFtools
Crear la carpeta _VCFtools_ en /home/usuario

Las opciones de filtrado en VCFtools pueden ser visualizadas con el comando `man vcftools`
 
 Dependiendo del objetivo del estudio, se pueden hacer varias corridas. En este ejemplo, haremos análisis poblacionales clásicos (estructura y diversidad genética) y análisis de SNPs candidatos a selección. Por lo tanto, se construirán 2 sets de datos.

**set de datos 1, análsis de selección**

Objetivo: eliminar alelos con frecuencia menor al 4%, retener _loci_ bialelélicos con profundidad mayor a 10 y máximo 10% de _missing data_.

`vcftools --vcf U90M90.vcf --maf 0.04 --min-meanDP 10 --min-alleles 2 --max-alleles 2 --max-missing 0.9 --recode --out U90M90_maf0.04_DP10_MD0.9`
_maf: n de alelos presentes en un solo individuo, para eliminar errores de secuenciación.
meanDP: profundidad_

**set de datos 2, análisis de estructura y diversidad**

Objetivo: A la salida anterior, aplicarle el filtro de desequilibrio de ligamiento.

`vcftools --vcf U90M90_maf0.04_DP10_MD0.9.vcf --thin 1000 --recode --out U90M90_maf0.04_DP10_DL.vcf`
_filtro de para evitar el ligamiento estructural, este no se aplica en el set de selección porque en selección si puede haber genes ligados y no es ruido al contrario_
 
Para ambos sets de datos, visualizar el archivo.log para ver cuantos sitios se mantienen luego del filtrado.

_En este punto, ya están listos los sets de datos a emplear en análisis de estructura, diversidad y selección. Revisar el nombre de las muestras en los vcf resultantes y modificarlos si es requerido._

## Descargar el vcf 
En la terminal de mi compu
`scp -r -P 1967 massiel.alfonsoglez@132.248.15.41:/home/massiel.alfonsoglez/curso/04.ipyrad/U90M90_outfiles/U90M90_maf0.04_DP10_MD0.9.vcf /home/alex-dll/Escritorio`
 
