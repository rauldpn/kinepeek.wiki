## ¿Cómo instalar el ambiente de desarrollo?

Para tener un ambiente de desarrollo 100% operativo será necesario instalar todo lo requerido por la aplicación. Para ello puede consultar la entrada de [Requerimientos](http://github.com/rauldpn/kinepeek/wiki/Requerimientos) en la cual se especifica todo lo necesario.

Para esta implementación en concreto se ha usado lo siguiente:

- Java 1.8
- IDE Eclipse 4.16
- Java Spring Boot 5.1.8
- MySQL v8.0
- MySQLWorkBeanch v8.0
- Apache Tomcat v9.0
- Maven

Al ser un proyecto realizado en _Maven_ todas las dependencias internas respecto a Java y las tecnologías utilizadas están incluidas en el fichero **pom.xml**.

En cuanto a los IDE's y Clientes pueden utilizar aquellos con los que se sientan más cómodos. Igualmente, se usó Apache Tomcat 9.0 y aunque pueda funcionar con versiones inferiores, no se recomienda utilizar menores a la v8.0

## ¿Cómo ejecutar pruebas manualmente?

Las pruebas unitarias se desarrollaron mediante **JUnit** y hay varias formas de ejecutarlas ya sea de forma manual o automatizada.

Cada IDE en particular tiene su forma de ejecutar de forma manual las pruebas en JUnit. En caso de Eclipse simplemente debe pulsarse el segundo botón del ratón sobre la especificación del método de la prueba y seleccionar _Run As / JUnit Test_. De este modo se ejecutará el procedimiento y por consola podremos ver los resultados.

Otra opción manual, pero más automatizada para lanzar las pruebas, es mediante alguna herramienta de terceros como pude ser Travis-CI. El proyecto ya cuenta con el archivo **travis.yml** que lo permite conectarse a esta herramienta y desde la cual se podrán lanzar _builds_ de nuestro proyecto, con pruebas incluidas, las veces que queramos

## ¿Cómo implementar la solución en producción?

La aplicación web no fue desarrollada pensando en su implementación en algún servidor de Hosting o  servicios en la nube como Heroku. En cualquier caso, para usar este tipo de servicios solo es necesario generar el **war** y subirlo a algún servicio como Heroku o cualquier servidor que cuente con algún servidor de aplicaciones tipo Tomcat, Payara...

En el caso en concreto que nos ocupa la instalación se realizará de forma local, en una computadora (no necesariamente un servidor) en el cual previamente esté instalada la base de datos MySQL y el servidor de aplicaciones Apache Tomcat (ver la entrada [Requerimientos](http://github.com/rauldpn/kinepeek/wiki/Requerimientos) para más detalles).

Una vez cumplidos todos los requerimientos previos se deberá realizar el _deploy_ del war sobre Tomcat y desde ahí acceder a la aplicación desde un navegador web atacando a _localhost_ y al puerto que hayamos definido para al aplicación al momento de su despliegue.