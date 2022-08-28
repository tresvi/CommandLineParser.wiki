## Resumen y objetivo

CommandLineParser es un biblioteca destinada facilitar el uso de argumentos de línea de comando utilizados en programas reduciendo drásticamente la cantidad de código. CommandLineParser permite:

* Detectar y tipificar parámetros, asignándole propiedades como obligatoriedad, tipo de dato y valores por default.
* Validarlos automáticamente en base a las propiedades asignadas, verificando su tipo de dato, rango (si corresponde) y presencia.
* Alertar por medio de Exceptions determinadas, las inconsistencias halladas.
* Promover a que las aplicaciones usen una única convención estandarizada de nombres y significados de parametrización alineadas con el estilo estandar de las aplicaciones de Linux (estilo mas difundido entre Linux y DOS. Ver The Art of UNIX Programming)
* Generar automáticamente la pantalla de ayuda listando los comandos aceptados por el programa, para ser invocada con alguno de los comandos estandar de Linux/DOS para el listado de ayuda.

Todo esto sin necesidad de escribir código de lógica de negocio ni validación, simplemente describiendo el comportamiento que se espera de cada parámetro por medio de _Attributes_.

### Tabla de contenido
* [¿Por que usar CommandLineParser?](https://github.com/tresvi/CommandLineParser/wiki/Home/_edit#tabla-de-contenido)
* Modo de uso
* Ejemplo básico
* Ejemplos avanzados
* Próximas funciones

### ¿Por qué usar CommandLineParser?
#### Simplificación  de código y disminución de probabilidad de errores
Todo programa de consola con cierta versatilidad necesita del uso de parámetros de invocación para indicar su uso. La correcta detección y completa validación de cada uno conlleva cierta cantidad de código que escala rápidamente si aumenta la cantidad de parámetros a utilizar, y aun mas si alguno de estos parámetros implica un "modo de funcionamiento especifico" del programa.
Los "modos de funcionamiento específicos" mencionados anteriormente, son llamados de forma común "verbos". 
Un ejemplo conocido de utilización de verbos es el del comando "git". Si bien el comando invoca al mismo programa, el juego de comandos validos para cada acción o verbo (commit, clone branch, checkout, etc...) varía ampliamente, por ejemplo:
* **git commit -m "Esto es un commit"**  Realiza un commit, y necesita una descripcion corta obligatoria
* **git add .**   Agrega todos los archivos que hayan cambiado al lote confirmar
* **git add <path>** Agrega solo el archivo especificado al lote confirmar
* **git branch**   Lista las ramas del repositorio pero no necesita argumento
* **git branch -d <nombre-de-la-rama>**  Borra un rama por lo que el ahora de la rama es obligatorio

Como se puede ver, la aparición de verbos cambia totalmente el contexto de operación del programa volviendo en algunos casos indispensables a algunos parámetros que en otros modos no tienen utilidad o incluso no deberían estar presentes. Este cambio de modo de operación puede disparar la complejidad de detección y validación de parámetros forzando la aparición de grandes cantidades de código dedicado a esta tarea, y creando una lógica compleja de validaciones condicionales, todo esto ensuciando la lógica de negocio principal del programa. Dichas condiciones mencionadas, son muy propicias para la aparición bugs, lo cual también dispara el tiempo y la cantidad de pruebas a realizar sobre el programa.

#### Convención de uso y de nombres de parámetros
En caso de que cada programa implemente su propio, cada programador optará por alguno de las múltiples estilos de pasaje de parámetros, como ser posicional, nominal, nominal separado por un espacio, nominal separado un "=", nominal separado por un ":", y un lago etc de posibilidades.
Al utilizar CommandLineParser, la intefase de la misma reduce el amplio abanico de posibilidades, acercandonos a una de las convenciones de linux mas usadas y la adoptada por todas las herramientas de .NET Core.

#### Generación automática de pantalla de ayuda
Al utilizar esta biblioteca, la información para la generación de la pantalla de ayuda es recopilada automáticamente usando la información de la clase, por lo cual al invocar al programa en cuestion con alguno de los parámetros mas comunes para solicitar ayuda, se desplegará automaticamente la ayuda sin necesidad de programarla:
* miPrograma.exe -h
* miPRograma.exe --help
* miPrograma.exe /?
* miPrograma.exe -help 
La misma listará toda la lista de verbos detallando la descripción, el tipo y la obligatoriedad de cada parámetro.


## Compatibilidad
Al estar desarrollado bajo el standard [.NET Standard 2.0](https://docs.microsoft.com/en-us/dotnet/standard/net-standard?tabs=net-standard-2-0), la misma es compatible con las siguientes versiones de

| Implementacion | Segundo encabezado |
| ------------- | ------------- |
| .NET Framework  | 4.6.1, 4.6.2, 4.7, 4.7.1, 4.7.2, 4.8  |
| .NET y .NET COre  | 2.0, 2.1, 2.2, 3.0, 3.1, 5.0, 6.0 y posteriores  |


## Modo de uso y funcionamiento

Esencialmente el modo de uso se basa en la creación de una clase conteniendo _properties_ donde cada una representa los posibles parámetros que puede recibir un programa. La mismas se deberán decorar con _attributes_ para descibir su comportamiento.
El principio de funcionamiento de esta biblioteca es el uso de técnicas de _Reflection_, por medio de las cuales el motor de validación y parsing accede a el tipo de la _property_ y a los atributos a fin de saber que características validar e inyectar en la instancia de salida.

## Ejemplo básico

Snowplow is a developer-first engine for collecting behavioral data. In short, it allows you to:

Collect events such as impressions, clicks, video playback (or even custom events of your choosing).
Store the data in a scalable data warehouse you control ([Amazon Redshift](https://aws.amazon.com/redshift/), [Databricks](https://databricks.com/product/databricks-sql), [Elasticsearch](https://www.elastic.co/), [Google BigQuery](https://cloud.google.com/bigquery), [Snowflake](https://www.snowflake.com/workloads/data-warehouse-modernization/)) or emit it via a stream ([Amazon Kinesis](https://aws.amazon.com/kinesis/), [Google PubSub](https://cloud.google.com/pubsub/docs/overview), [Kafka](https://kafka.apache.org/)).
Leverage a wide range of tools to model and analyze the behavioral data: [dbt](https://www.getdbt.com/), [Looker](https://www.looker.com/), [Metabase](https://www.metabase.com/), [Mode](https://mode.com/), [Streamlit](https://streamlit.io/), [Superset](https://superset.apache.org/), [Redash](https://redash.io/), and more.
Thousands of organizations around the world generate, enhance, and model behavioral data with Snowplow to fuel [advanced analytics](https://snowplowanalytics.com/advanced-analytics/?utm_source=github&utm_content=main-repo), [AI/ML initiatives](https://snowplowanalytics.com/ai-ml/?utm_source=github&utm_content=main-repo), or [composable CDPs](https://snowplowanalytics.com/composable-cdp/?utm_source=github&utm_content=main-repo).

Table of contents
[Why Snowplow?](https://github.com/snowplow/snowplow#why-snowplow)
[Where to start?](https://github.com/snowplow/snowplow#-where-to-start-%EF%B8%8F)
[Snowplow technology 101](https://github.com/snowplow/snowplow#snowplow-technology-101)
[Version compatibility matrix](https://github.com/snowplow/snowplow#version-compatibility-matrix)
[About this umbrella repository](https://github.com/snowplow/snowplow#about-this-repository)
***

***

***

***

***

***

***

***

***

***

***

***
