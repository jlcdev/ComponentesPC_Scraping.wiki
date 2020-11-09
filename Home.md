# **PRÁCTICAS WEB SCRAPING - COMPONENTES DE PC**
# ComponentesPC_Scraper

## Español

## Descripción
Este proyecto corresponde a la Práctica 1 de WEB SCRAPING de la asignatura "_Tipología y ciclo de vida de los datos_" del máster de "_Ciencia de datos_" de la Universitat Oberta de Catalunya (UOC).

Enlace al Github de José María Cano: https://github.com/jcanoh/ComponentesPC_Scraping

Aplica técnicas de WEB SCRAPING en Python para generar un dataSet (en formato csv) como resultado de extraer productos relativos a Componentes de PC que se pueden obtener de los siguientes proveedores:
* 	PC Componentes (https://www.pccomponentes.com/)
* 	PC Box (https://www.pcbox.com/)

Las categorías que se consideran son:
* 	Placas Base.
* 	Procesadores
* 	Memorias RAM
* 	Discos (duros y SSD)
* 	Torres (Cajas)
* 	Tarjetas gráficas
* 	Tarjetas de sonido
* 	Fuentes de alimentación


## Miembros del Equipo
Los miembros del equipo son Javier López Calderón y José M Cano Hernández.

## Carpetas y Ficheros - Contenido
La estructura de directorios y ficheros es:
* 	Carpeta dataSet - contiene el fichero CSV con el dataset de los componentes de ordenador (**fichero dataset.csv**) obtenido de la unificación de la información obtenida de las tiendas PcComponentes y PcBox.
* 	PDF contiene un documento con la descripción del proyecto.
* 	src-Python - contiene los ficheros fuente en Python empleados para realizar los diversos procesos de webscraping:
>         scrap_pcc.py: Realiza el scraping de la tienda _PC Componentes_ empleando Selenium y BeautifulSoup.
>         webScrapingPcBox.py: Realiza el scraping de la tienda _PC Box_.
>         properties.config: Fichero de configuración solamente utilizado por script webScrapingPcBox.py.
>         dataset_join.py: unifica los ficheros csv generados por ambos scripts para conseguir el **dataset.csv** final antes mencionado.
* 	src-Notebook contiene los mismos ficheros que carpeta anterior pero en formato Python Notebook para ser ejecutado con la herramienta Jupiter Notebook o Jupyter Lab:
>         scrap_pcc.ipynb: **Versión notebook** para realizar el scraping de _PC Componentes_.
>         webScrapingPcBox.ipynb: **Versión notebook** para realizar el scraping de _PC Box_.
>         properties.config: Fichero de configuración solamente utilizado por script webScrapingPcBox.ipynb.
>         dataset_join.ipynb: **Versión notebook** para unificar los ficheros csv generados por ambos scripts para conseguir el dataSet.csv mencionado.

Para ejecutar el script es necesario instalar los siguientes módulos:
```
pip3 install requests 
pip3 install beautifulsoup
pip install pandas
pip3 instal selenium
```
------------------------------------------------------------------------------------------------
DETALLE DEL PROCESO: El proceso de Scraping de los dos Web Sites mencionados consta de scripts que se ejecutan de forma separada, generando un dataset parcial relativo al proveedor y al momento de la ejecución. Adicionalmente, crea una carpeta _image_ en la directorio actual donde se almacenan las imágenes correspondientes a los productos organizados en sub-carpetas por categoría.
Opcionalmente, se puede ejecutar el script _dataset_join.py_ para la unificación de csv.

Para PC COMPONENTES - En src-Python:
El script se debe ejecutar de la siguiente manera:

_# sleep_time_url - Sets the process timeout when the URL changes._

_# num_scrap_chunk - Size of chunks to work._

_# products_init - Starting point to start scraping products._

_# name_dataset - Name for csv file._

```
python scrap_pcc.py --sleep_time_url 0.25  --num_scrap_chunk 500 --products_init 0  --name_dataset dataset_pccomponentes.csv
```
------------------------------------------------------------------------------------------------

Para PC BOX - En src-Python:
_webScrapingPcBox.py_
_properties.config_

El script se debe ejecutar de la siguiente manera:
```
python webScrapingPcBox.py
```
Respecto al fichero _properties.config_, solo aplica para PC BOX. 
Contiene comentarios de las variables utilizadas.
Destacamos las siguientes:
* companyUrl: Lista de páginas sobre las que hacer Web Scraping.
* category: Lista de categorías asociadas a companyUrl.
* csvName: Nombre del dataset parcial que se generará para una ejecución particular.



## English

## Description
This project corresponds to Assignment 1 related to WEB SCRAPING in "Data Tipology" subject which is part od Data Science Master in "Universitat Oberta de Catalunya (UOC)" university.

Link to José María Cano repository: https://github.com/jcanoh/ComponentesPC_Scraping

Web Scraping techniques are applied in Python in order to generate a dataSet (csv format) as a result of collecting PC Parts products that can be found in these providers Web Sites:
* 	PC Componentes (https://www.pccomponentes.com/)
* 	PC Box (https://www.pcbox.com/)

Categories that are considered are (in Spanish):
* 	Placas Base.
* 	Procesadores
* 	Memorias RAM
* 	Discos (duros y SSD)
* 	Torres (Cajas)
* 	Tarjetas gráficas
* 	Tarjetas de sonido
* 	Fuentes de alimentación


## Team members
Team members are Javier López Calderón & José M Cano Hernández.

## Folders & Files - Content
* 	dataSet Folder that contains dataSet file (**dataset.csv** in csv format). It comprises of a unified version of some parcial dataSets generated per each Site after running scripts.
* 	src-Python has the following Python source files:
>         scrap_pcc.py: Performs scraping of Web site _PC Componentes_.
>         webScrapingPcBox.py: Performs scraping of Web site _PC Box_.
>         properties.config: Configuration file used only by script webScrapingPcBox.
>         dataset_join.py: Join all partial datasets in one dataSet dataSet.csv as mentioned.
* 	src-Notebook has same files as previous folders but in Notebook format to be run by Anaconda tool:
>         scrap_pcc.ipynb: **Notebook version** Performs scraping of Web site _PC Componentes_.
>         webScrapingPcBox.ipynb: **Notebook version** Performs scraping of Web site _PC Box_.
>         properties.config: Configuration file used only by script webScrapingPcBox
>         dataset_join.ipynb: **Notebook version** Join all partial datasets in one dataSet dataSet.csv as mentioned.

To be able to run the scripts, please don't forget to install the following:
```
pip3 install requests 
pip3 install beautifulsoup
pip install pandas
pip3 instal selenium
```
------------------------------------------------------------------------------------------------
PROCESS DETAIL: Web Scraping process of the 2 mentioned Web Sites has to be launched by running each script independently. Every script will generated a csv file corresponding to the dataSet generated for that particular company and timeStamp.  Aditionally, creates an image folder with all product images downloaded organized in categories sub-folders.
Optionally, you can run _dataset_join.py_ script in order to get a single and comprehensive dataSet file.

For PC COMPONENTES - In src-Python:
Run the following script:

_# sleep_time_url - Sets the process timeout when the URL changes._

_# num_scrap_chunk - Size of chunks to work._

_# products_init - Starting point to start scraping products._

_# name_dataset - Name for csv file._

```
python scrap_pcc.py --sleep_time_url 0.25  --num_scrap_chunk 500 --products_init 0  --name_dataset dataset_pccomponentes.csv
```
------------------------------------------------------------------------------------------------

For PC BOX - In src-Python:
_webScrapingPcBox.py_
_properties.config_

Run the following script:
```
python webScrapingPcBox.py
```
Regarding _properties.config_ file, it just applies for PC BOX target.
It has configuration variables. We point out the following:
* companyUrl: List of web pages on which Web Scraping process will work.
* category: List de categories associated to companyUrl.
* csvName: Name of partial dataset that will be generated per execution.


