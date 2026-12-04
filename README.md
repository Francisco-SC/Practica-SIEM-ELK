# Monitorización Multipunto en SIEM

Para la ejecución de esta práctica, se partirá de la maqueta explicada en el documento de [detección multipunto](/Deteccion_Multipunto.md), empleando un detector en una Raspberry Pi 3b+ que enviará logs a un servidor en una máquina Ubuntu.

Para la correcta realización de esta práctica, se parte de la premisa de que Snort ya se encuentra debidamente instalado y configurado en la máquina Raspberry Pi, que actuará como detector, mientras que se demostrará en esta práctica como se pone en funcionamiento todo el sistema SIEM ELK en la máquina Ubuntu.

# Apartado 1: Configuración y Arranque del SIEM

Para configurar todo el SIEM, primero comenzamos por la instalación de Elasticsearch, un sistema de base de datos NoSQL que será el encargado de mantener el registro del SIEM, lo que es de vital importancia a la hora de afrontar posibles ataques en el futuro.

Primero instalamos el sistema:  
![](/images/image1.png)  
![](/images/image2.png)

A continuación, configuramos el Elastic:  
![](/images/image3.png)

![](/images/image4.png)

Y arrancamos el servicio:  
![](/images/image5.png)

Si accedemos a la IP del servidor en el puerto 9200, veremos que devuelve datos del Elastic:  
![](/images/image6.png)

A continuación, instalamos logstash:  
![](/images/image7.png)

![](/images/image8.png)

Al igual que con Elasticsearch, limitamos la RAM:  
![](/images/image9.png)

Modificamos los parámetros de configuración de arranque de logstash:

![](/images/image10.png)

Y arrancamos el servicio:  
![](/images/image11.png)

A continuación, paramos el servicio de logstash y comenzamos con la instalación de la última parte del servidor ELK, Kibana.

Primero, instalaremos NodeJS (pequeña corrección, para este sistema Ubuntu x64, se debe usar otra versión de Node distinta a la de la captura):  
![](/images/image12.png)

![](/images/image13.png)

Ahora instalamos Kibana y crearemos una carpeta en /usr/share/kibana:  
![](/images/image14.png)

Configuramos el servicio:  
![](/images/image15.png)

Modificamos la versión que se está usando de NodeJS:  
![](/images/image16.png)

Para poder arrancar el servicio de Kibana, crearemos un Fichero de servicios con el siguiente contenido:  
![](/images/image17.png)

Arrancamos Kibana.  
![](/images/image18.png)

Una vez realizado toda la instalación del SIEM, reiniciamos el servidor y arrancaremos los servicios en el siguiente orden:

1. Elasticsearch  
2. Kibana  
3. Logstash

Además en caso de no estar arrancado, también se debe arrancar la sonda Snort en la máquina Raspberry si no lo estuviese ya.

Para abordar ya el contenido de este apartado, configuraremos la pipeline de Snort. Para hacer esto, dado que Snort está configurado en otro equipo, nos apoyaremos de la herramienta rsyslog (como se hizo en la práctica 6).

Primero, configuramos el fichero de la pipeline de Logstash:  
![](/images/image19.png)

* En la sección input se define el origen de la información, debido a un error de compatibilidad en mi sistema, en lugar de obtener la información directamente del log, se emplea el servicio “filebeat”  
* En la sección filter se realiza un filtrado de la información, en este caso, se emplea Grok para obtener la cadena completa  
* En la sección output se define dónde se debe dirigir la información de la pipeline, en este caso a Elasticsearch

Como muestra, las detecciones configuradas en Snort son las siguientes:  
![](/images/image20.png)

Configuración de rsyslog:  
![](/images/image21.png)

Como se ha mencionado en la captura de la configuración de logstash, se ha empleado la herramienta filebeat para obtener la información de los logs y pasársela a logstash. Para instalarla haremos lo siguiente:  
![](/images/image22.png)

Una vez lo hemos descomprimido, lo arrancamos deshabilitando el seccomp ya que también da problemas en esta versión:  
![](/images/image23.png)  
![](/images/image24.png)

Finalmente, si accedemos a las Dev Tools de Kibana podremos comprobar que se obtienen resultados del Elasticsearch:  
![](/images/image25.png)

Al acceder a “Discover”, nos pedirá que creemos nuestro primer índice de búsqueda, lo que haremos escribiendo en el patrón “logstash\*” y seleccionando como campo de filtrado “@timestamp”. Al volver a acceder a “Discover”, nos aparecerán ya los registros:  
![](/images/image26.png)

# Apartado 2: Tablero de Monitorización Multipunto

Una vez se tienen los registros en Kibana, se van a crear una serie de métricas en la sección “Visualize” y un tablero en la sección de “Dashboard” para acabar la práctica.

Primero, accedemos a “Visualize” y crearemos una métrica que obtenga el total de entradas.  
![](/images/image27.png)  
![](/images/image28.png)

Al seleccionar el índice de logstash\*, nos aparecerá la siguiente métrica:  
![](/images/image29.png)

También podemos crear un gráfico de barras verticales, aunque el procedimiento es casi el mismo que para obtener solo el número, la única diferencia es que se debe configurar el valor del eje X en “Date histogram” y asociarlo al “@timestam”.  
![](/images/image30.png)

Como tercera métrica que emplearemos para nuestra detección multipunto, crearemos una tabla que obtenga los hosts:  
![](/images/image31.png)

Con estas tres visualizaciones guardadas, accedemos a “Dashboard”.  
![](/images/image32.png)

Añadimos las tres métricas en la sección de “Dashboard” y tendremos nuestro tablero, que podemos reordenar y redimensionar como queramos:  
![](/images/image33.png)

# Apartado 3: Implementación del Tablero de Monitorización Multipunto en la Maqueta de la práctica 6

Al igual que en la práctica de detección multipunto, esta práctica se ha realizado directamente sobre la maqueta, es decir, en todo momento se ha contado con varios equipos para la realización de la práctica, lo que ha demostrado la utilidad y potencia que tienen las herramientas tratadas.