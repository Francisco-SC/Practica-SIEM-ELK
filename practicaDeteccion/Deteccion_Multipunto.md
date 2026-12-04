# Detección Multipunto de Incidentes

# Apartado 1: Estudio de Rsyslog

Rsyslog es un software de logging disponible para sistemas operativos Linux, además de contar con una /images/imagen Docker.

El flujo habitual de esta herramienta es el siguiente:

![](/images/image1.png)

Esto quiere decir que el programa recibe un “Input” de mensajes del registro, le aplica una serie de “Rulesets”, es decir, le aplica las operaciones designadas por el usuario, como pueden ser filtros o transformaciones y finalmente, pasa a un “Action”, la acción designada por el usuario como es escribir en un fichero específico o enviar a una base de datos.

Este flujo tan sencillo permite realizar el tratamiento automatizado de una gran cantidad de logs a través de reglas, para después enviarlos al servicio que proceda.

## Manual de uso

Para la instalación de rsyslog, podemos emplear dos métodos: instalarlo directamente en el equipo que deseemos o utilizar la /images/imagen Docker. Para esta práctica, se optará por la primera opción.

Primero, actualizamos el equipo e instalamos rsyslog si aún no lo tenemos.  
![](/images/image2.png)

Y habilitamos el servicio:  
![](/images/image3.png)

En este punto es recomendable también que comprobemos que todo está correctamente instalado haciendo una validación.  
![](/images/image4.png)

Para finalizar la instalación, lanzamos un log para que el sistema lo capture:  
![](/images/image5.png)  
![](/images/image6.png)

Con este sistema arrancado y en funcionamiento, crearemos una configuración de demostración. En este caso, haremos una regla que redirige los logs etiquetados como ic06 al fichero de log ic06.log.  
![](/images/image7.png)

Con esto, reiniciamos el servicio y al mandar un mensaje, veremos que se manda al fichero correcto:  
![](/images/image8.png)

# Apartado 2: Configuración Teórica de Clientes y Servidor Rsyslog

Para conectar un sistema de registro remoto, tenemos que configurar un servidor (ya configurado en el apartado anterior) y un cliente.

Primero, repetimos la instalación del apartado anterior pero ahora en el cliente (en este caso, una Raspberry Pi 3B+ a la que nos hemos conectado mediante SSH).  
![](/images/image9.png)  
![](/images/image10.png)

Con esto instalado, creamos una regla en el cliente para que envíe sus logs al servidor.  
![](/images/image11.png)

* type define el tipo de comunicación a realizar; en este caso, empleando el módulo de rsyslog “Output Module Forward”, módulo encargado de enviar los logs a otros equipos  
* target es el objetivo del forward, en este caso la IP del servidor  
* port es el puerto por el que se realizará la comunicación  
* protocol es el protocolo de comunicación usado, en este caso UDP

Ahora, añadimos la regla de recepción en el servidor.  
![](/images/image12.png)

* module carga el módulo de “Input Module UDP” para permitir la comunicación UDP  
* ruleset define la regla con el nombre “rd-from-udp”  
* dentro de la acción a realizar (action), se define el tipo de acción (escribir en archivo) y el archivo que se escribirá en el servidor (con nombre remote.log)  
* en input se gestiona la recepción de datos, empleando el módulo de imudp definido al principio, poniéndose a la escucha en el puerto 514 y empleando la regla definida

Con esto, reiniciamos el servicio tanto en el cliente como en el servidor y lanzaremos un log de prueba en el cliente para comprobar que lo captura.  
![](/images/image13.png)  
![](/images/image14.png)

# Apartado 3: Implementación de la Maqueta de Detección Multipunto

Esto ya se ha implementado en el apartado anterior. Para esta maqueta, se ha empleado una Raspberry Pi 3b+ con Raspbian Lite (versión de este sistema operativo sin interfaz gráfica). En las capturas, se ha conectado a la Raspberry desde la máquina que actúa de servidor en Ubuntu mediante SSH.