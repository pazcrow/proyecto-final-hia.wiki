# HIA - Proyecto Final

Este proyecto documenta el desarrollo de una aplicación en Python para la visualización y análisis de datos provenientes de fuentes SQL y CSV.

- [Introducción](#introducción)
- [Marco Teórico](#marco-teórico)
- [Descripción del Dataset](#descripción-del-dataset)
- [Procedimiento](#procedimiento)
- [Visualizaciones](#visualizaciones)
- [Conclusiones](#conclusiones)
- [Bibliografía](#bibliografía)

# Introducción

En el presente informe se documenta el desarrollo de una aplicación para visualización y análisis de datos provenientes de diferentes fuentes de datos, específicamente bases de datos SQL y archivos CSV. El objetivo principal del proyecto es explorar herramientas para la manipulación y visualización de datos utilizando el lenguaje de programación Python.

El entorno de desarrollo fue en ambiente virtual en local con la plataforma JupyterLab para un mejor control de los recursos y configuraciones del ambiente de trabajo. Las principales librerías utilizadas fueron:

* Pandas, Numpy: para la carga y procesamiento de los datos.
* Matplotlib, Plotly, Bokeh: para la generación de graficas.
* SQLite3: para gestionar la base de datos.

La aplicación permite importar información de distintos orígenes, transformarla con operaciones básicas y presentar los resultados por medio de graficas para su fácil visualización e interpretación.

# Marco Teorico

Para mantener un mejor control de las librerías y plataformas que se incluyen en un proyecto es común utilizar un ambiente virtual. En Python, esto es posible mediante el módulo venv, y fue justamente lo que se utilizó para instalar todas las librerías detalladas a continuación.

## JupyterLab

Es una plataforma de desarrollo basada en la web que permite trabajar con Jupyter Notebooks. JupyterLab también es compatible con más de 40 lenguajes de programación, archivos de datos y terminales de sistema. Es particularmente utilizado en análisis de datos, computación científica y enseñanza.

### Características:

* Soporte a más de 40 lenguajes de programación.
* Visualización y edición de múltiples notebooks a la vez.
* Integrable con otras herramientas como Git.
* Ideal para pruebas, prototipado rápido y documentación de código.

(Project Jupyter, s.f.)

## Pandas

Es una librería de código abierto pensada para facilitar el análisis y manipulación de estructuras de datos en Python. Su principal estructura es el DataFrame, que permite organizar los datos en formato tabular y operar sobre ellos. Pandas puede leer datos desde múltiples fuentes como archivos CSV, Excel, HTML, JSON, bases de datos, entre otros.

### Ventajas:

* Soporte para múltiples formatos de datos (CSV, Excel, JSON, HTML, SQL, etc.).
* Sintaxis clara y concisa.
* Integración con otras librerías como NumPy, Matplotlib y Scikit-learn.

### Limitaciones:

* Puede consumir mucha memoria con datasets grandes.
* No está diseñado para flujos de datos en tiempo real.
* Su amplia funcionalidad puede representar una curva de aprendizaje considerable.

(The Pandas Development Team, 2024)

## NumPy

NumPy es una librería para operaciones numéricas en Python, especialmente en el ámbito científico. Permite trabajar con arreglos multidimensionales de manera eficiente y ofrece funciones para operaciones matemáticas, lógicas, estadísticas, transformaciones y más.

### Ventajas:

* Gran velocidad de procesamiento gracias a su implementación en C.
* Eficiencia en el uso de memoria al trabajar con arreglos homogéneos.
* Amplio conjunto de funciones matemáticas.

### Limitaciones:

* Curva de aprendizaje más elevada que otras librerías básicas.
* No cuenta con soporte nativo para procesamiento con GPU.

(NumPy Developers, 2025)

## Matplotlib

Matplotlib es una de las librerías más populares para la generación de gráficos en Python. Permite crear visualizaciones estáticas, animadas o interactivas, y es ampliamente utilizada en publicaciones científicas por la calidad de sus resultados.

### Ventajas:

* Amplia flexibilidad y personalización de gráficos.
* Amplia comunidad y documentación.
* Compatible con la mayoría de las librerías del ecosistema Python.

### Limitaciones:

* Puede presentar una curva de aprendizaje empinada para usuarios nuevos.
* Estilo gráfico limitado y menos estético para fines comerciales.
* Menor rendimiento frente a herramientas más modernas.

(Niklas, 2024)

## Bokeh

Bokeh es una librería especializada en la creación de visualizaciones interactivas en la web. Está pensada para facilitar el desarrollo de dashboards dinámicos sin necesidad de conocimientos de JavaScript.

### Ventajas:

* Gráficos interactivos que pueden desplegarse en navegadores.
* Alta personalización.
* Generación de dashboards en tiempo real con bokeh-server.

### Limitaciones:

* Curva de aprendizaje pronunciada, especialmente con su API de bajo nivel.
* Menor comunidad y soporte en comparación con librerías como Plotly.
* Algunas funcionalidades interactivas pueden ser limitadas.

(Ray,2019)

## Plotly

Es una librería de código abierto pensada en la generación de gráficas estéticas e interactivas. Su propuesta de valor es poder generar gráficas complejas de manera rápida con su API Express de alto nivel. Además, permite el alojamiento de proyectos de machine learning en su framework ‘Plotly Dash’, así como generar código HTML para embeber las visualizaciones generadas en páginas web.

### Ventajas:

* Gráficos interactivos con poco código.
* Integración rápida con HTML.
* Compatible con Jupyter Notebooks.

### Limitaciones:

* Consume más recursos que otras librerías.
* Dominar por completo las funcionalidades más avanzadas requiere de tiempo.
* Algunas funcionalidades empresariales no son gratis.

(Mwiti, 2025)

## SQLite3

Es un motor de bases de datos ligero, es de código abierto y no requiere de un servidor para correr. Contrario a los sistemas tradicionales de SQL, SQLite funciona directamente dentro de las aplicaciones sin instalaciones ni configuraciones adicionales. Toda la información generada se almacena en un solo archivo lo que facilita distribuirla. Como las librerías SQL tradicionales se maneja por medio de lenguaje SQL. Es una solución muy popular especialmente para proyectos de pequeña y mediana escala.

### Ventajas:

* No requiere servidores ni configuraciones externas.
* Rápida y eficiente.
* Ideal para prototipado rápido, pero respetando el estándar SQL para escalar posteriormente.

### Limitaciones:

* No es recomendable para proyectos con alta concurrencia o elevados volúmenes de datos.
* Carece de funcionalidades avanzadas.

(hipp,2022)

# Descripcion Dataset

Para el desarrollo del proyecto se utilizó como base un dataset público proporcionado por la comunidad de Kaggle, donde contiene información ficticia de recursos humanos de una empresa. El dataset original posee 311 registros únicos con 36 atributos donde los campos relevantes para el análisis inicial fueron los siguientes:

* EmpID: Identificador único del empleado.
* PerfScoreID: ID de rendimiento del empleado.
* Salary: Remuneración económica que recibe el empleado.
* PositionID: ID de puesto de trabajo del empleado.
* Sex: Género del empleado (M: Masculino, F: Femenino).
* Absences: Total de ausencias que ha tenido el empleado.

# Procedimiento

El desarrollo del proyecto se basa en tres fases:

* Fase 1: Configuración de entorno.
* Fase 2: Preparación de datos
* Fase 3: Creación de notebook.

### Configuración de entorno.

Antes de comenzar con el desarrollo del proyecto es recomendable trabajar en un entorno limpio, donde no haya conflictos de librerías. El procedimiento realizado en esta fase incluye:

1. Creación de estructura del proyecto.

    El proyecto se encuentra estructurado de la siguiente manera:

    ![](https://github.com/pazcrow/proyecto-final-hia/blob/main/imagenes/estructura%20proyecto.png)![Estructura proyecto](imagenes/estructura%20proyecto.png)

2. Creación de entorno virtual.

    En la consola de la terminal ejecutamos los siguientes comandos para la creación y activación del entorno virtual:

    `python -m venv project_hia`

    `source project_hia/bin/activate`

3. Preparación e instalación de librerías.

    El archivo requirements.txt contiene  las librerías a utilizar en el desarrollo  del proyecto.

    La instalación de las librerías se realiza mediante el comando:

    `pip install -r requirements.txt`

![](https://github.com/pazcrow/proyecto-final-hia/blob/ac2a384992ad001ee11cbe2a13f973b259b3e505/imagenes/pip-requirements.png)

4. Obtención de dataset.

5. Subida de  dataset  en repositorio local:

    Para mantener la estrucutura del proyecto . los dataset utilizado  en el proyecto se almacenarán en la carpeta data.
![](https://github.com/pazcrow/proyecto-final-hia/blob/ac2a384992ad001ee11cbe2a13f973b259b3e505/imagenes/datos.png)

### Preparación de datos:

En esta fase el objetivo principal es depurar información no relevante del dataset original para poder crear 2 fuentes de datos de 10000 registros.
Esta fase se realiza mediante la ejecución de scripts de python que utilizan las siguientes librerías:

* Sqlite3: Librería para gestión de base de datos sqlite.
* Pandas: Librería de manipulación de datos.
* Faker: Librería de creación de datos ficticios.
* Random: Librería para generación de datos aleatorios.
* Database: Librería interna para conexión a base de datos del proyecto.

El procedimiento en esta fase incluye:

1. Creación de script database.py:

    a.  Este script contiene la clase database que nos permitirá acceder a métodos de conexión y ejecución de sentencias SQL hacia una base de datos 
        sqlite.
    b.  Se crearon métodos para facilitar la interacción con la base de datos. Los métodos creados fueron:

    * connect_db(self): Método que permite la conexión a la base de datos sqlite.
    * create_table(self): Método encargado de la creación de tabla hrd que contiene información para poder estructurar el segundo dataset.
    * insert_register(self): Método encargado en la inserción de nuevos datos a la tabla del nuevo dataset.

2. Creación script init.py:

    a.  Este script contiene la lógica principal para la depuración de atributos no utilizados y la generación de datos sintéticos para poder completar el dataset final. Para facilitar la generación de datos sintéticos se crearon las siguientes funciones:

    * generate_EmpID: Función que nos permite generar ID únicos para la asignación de los nuevos empleados.
    * assign_states: Función que nos permite asignar un estado geográfico a los empleados.
    * assign_universities: Función que nos permite asignar una universidad a cada empleado según el estado geográfico.
    * extend_with_random_samples:  Función que nos permite extender el dataset original hasta los 10000 registros con información asignada de manera aleatoria.
    * extend_and_assign: Función principal que que inicia el proceso de expansión de dataframe y asignación de datos aleatorios.

    b. Una vez generado el dataset con los nuevos datos sintéticos, se procede a consumir los métodos de la clase database para la creación del segundo dataset con información parcial. El segundo dataset se almacenará en la carpeta base.

    c. Como último paso se procede a eliminar las columnas que fueron replicada al segundo dataset.

[    ![origen datos](imagenes/columnas-data.png)
](https://github.com/pazcrow/proyecto-final-hia/blob/ac2a384992ad001ee11cbe2a13f973b259b3e505/imagenes/columnas-data.png)

3. Ejecución de script init.py:

    a. Ejecutamos desde la terminal el script init.py con el comando:

    `python init.py`

4. Validación de archivos generados:

    a. Una vez ejecutado el script init.py se debe de visualizar los archivos hdr.db y last_dataset dentro de su respectiva carpeta.

    b. El archivo last_dataset.csv va a contener los siguientes datos:

    * EmpID
    * PerfScoreID
    * Salary
    * PositionID
    * Sex
    * Absences

    c. El archivo hdr.db es una base de datos que contiene la tabla hrd con la siguiente estructura:

    * EmpID
    * University
    * State
    * GenderID
    * MaritalStatusID

## Visualización de datos.

En esta fase se contempla los procedimientos para la generación de gráficos en jupyter-lab utilizando 3 librerías de visualización:

* Matplotlib.
* Bokeh.
* Plotly

El procedimiento en esta fase incluye:

1. Lectura de datasets :

    a. Para poder acceder a los dataset se utiliza la librería pandas y sqlite para poder realizar la lectura de datos.

https://github.com/pazcrow/proyecto-final-hia/blob/ac2a384992ad001ee11cbe2a13f973b259b3e505/imagenes/conn-data.png

2. Combinación de datasets:

    a. Se utiliza función merge de pandas donde nos permite combinar 2 dataframe siempre y cuando exista un campo en común.

3. Agrupación de datos:

    a. Para poder generar gráficos es requerido agrupar datos repetidos en categorías, para que de tal manera estas agrupaciones sean utilizadas por las librerías de visualización.

![](https://github.com/pazcrow/proyecto-final-hia/blob/ac2a384992ad001ee11cbe2a13f973b259b3e505/imagenes/groupby.png)

4. Creación de gráficas:

    Una vez agrupados los datos se procede a utilizar las librerías de visualización.

# Visualizaciones

## Matplotlib

### Gráfico de barras: Ganancia salarial por género

El siguiente gráfico nos indica que la percepción salarial, donde se observa que el salario promedio no tiene una diferencia significativa entre hombres y mujeres.

![](https://github.com/pazcrow/proyecto-final-hia/blob/ac2a384992ad001ee11cbe2a13f973b259b3e505/imagenes/salariovsgenero.png)

### Gráfico de barras: Salario promedio por cargo

El siguiente gráfico nos indica que en promedio el salario por cargo es mayor para los cargos con ID: 28.

![](https://github.com/pazcrow/proyecto-final-hia/blob/ac2a384992ad001ee11cbe2a13f973b259b3e505/imagenes/salariovscargo.png)

## Bokeh

### Gráfico lineal: Salario promedio según ausencias

El siguiente gráfico nos muestra la relación entre el salario promedio contra la cantidad de ausencias. Si hay fluctuaciones en el salario conforme incrementa la cantidad de faltas, pero no es un impacto mayor.

![](https://github.com/pazcrow/proyecto-final-hia/blob/ac2a384992ad001ee11cbe2a13f973b259b3e505/imagenes/salariovsausencias.png)

### Gráfico de barras: Ganancia salarial por desempeño

El siguiente gráfico nos muestra el salario promedio según el identificador de rendimiento.


![](https://github.com/pazcrow/proyecto-final-hia/blob/ac2a384992ad001ee11cbe2a13f973b259b3e505/imagenes/salariovsdesempeno.png)

## Plotly

### Gráfico tipo dona: Distribución de empleados por género

El siguiente gráfico nos muestra que hay un equilibrio entre hombre y mujeres contratados en la empresa.

![](https://github.com/pazcrow/proyecto-final-hia/blob/ac2a384992ad001ee11cbe2a13f973b259b3e505/imagenes/genero.png)

### Gráfico circular: Distribución de empleados por universidad

El siguiente gráfico nos muestra la distribución por universidad, donde nos indica el porcentaje de empleados provenientes de una universidad.

![](https://github.com/pazcrow/proyecto-final-hia/blob/ac2a384992ad001ee11cbe2a13f973b259b3e505/imagenes/universidad.png)

# Conclusiones

En conclusión, se logró desarrollar el aplicativo para visualizar datos provenientes de archivos CSV y SQL, siendo Python el lenguaje de programación. Se realizaron operaciones de carga, transformación y representación con gráficos con estilos fáciles de entender e interpretar.

Todas las librerías utilizadas, junto con el entorno de JupyterLab, permitió un desarrollo ágil y modular, facilitando la repartición tareas al equipo, realizar pruebas, implementar ajustes y finalmente integrar todo de manera dinámica. Como un punto de partida la aplicación cumple con todos los objetivos planteados, pero existen posibilidades de mejora como la integración de una interfaz grafica interactiva o la automatización del flujo de datos.

El proyecto demostró el potencial de Python y su ecosistema de librerías para todo lo relacionado a ciencia de datos, y es una base para implementaciones mas complejas con inteligencia artificial y automatización.

# Bibliografia

Project Jupyter. (n.d.). JupyterLab documentation. Read the Docs. https://jupyterlab.readthedocs.io/en/latest/

The Pandas Development Team. (2024). pandas (Version 2.2.0) [Computer software]. GitHub. https://github.com/pandas-dev/pandas

NumPy Developers. (2025, Enero 19). NumPy v2.2 manual. NumPy. https://numpy.org/doc/2.2/

Niklas, L. (2024, Enero 20). What is Matplotlib?. Databasecamp.de. https://databasecamp.de/en/python-coding/matplotlib-en

Ray, S. (2019, Junio 25). Interactive data visualization using Bokeh (in Python). Analytics Vidhya. https://www.analyticsvidhya.com/blog/2015/08/interactive-data-visualization-library-python-bokeh/

Mwiti, D. (2025, Mayo 2025). Plotly Python tutorial for machine learning specialists. Neptune.ai. https://neptune.ai/blog/plotly-python-tutorial-for-machine-learning-specialists

Hipp, D. R. (2022, Junio 16). How SQLite works. SQLite. https://www.sqlite.org/howitworks.html

