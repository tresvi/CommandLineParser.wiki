## Resumen y objetivo

CommandLineParser es un biblioteca destinada facilitar el uso de argumentos de línea de comando utilizados en programas reduciendo drásticamente la cantidad de código. CommandLineParser permite:

* Detectar y tipificar parámetros, asignándole propiedades como obligatoriedad, tipo de dato y valores por default.
* Validarlos automáticamente en base a las propiedades asignadas, verificando su tipo de dato, rango (si corresponde) y presencia.
* Alertar por medio de Exceptions determinadas, las inconsistencias halladas.
* Generar automáticamente la pantalla de ayuda listando los comandos aceptados por el programa, para ser invocada con alguno de los comandos estandar de Linux/DOS para el listado de ayuda.

Todo esto sin necesidad de escribir código de lógica de negocio ni validación, simplemente describiendo el comportamiento que se espera de cada parámetro por medio de _Attributes_.

## Modo de Funcionamiento

El modo de funcionamiento se basa en la creación de una clase que contenga _properties _donde cada una represente los posibles parámetros que puede recibir un programa y decorarlos con un _attribute _que describa su comportamiento.
El principio de funcionamiento de esta biblioteca es el uso de técnicas de _Reflection_, por medio de las cuales el motor de validación y parsing accede a el tipo de la _property_ y a los attributos que describen su comportamiento.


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