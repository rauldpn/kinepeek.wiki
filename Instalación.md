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

Otra opción manual, pero más automatizada para lanzar las pruebas, es mediante alguna herramienta de terceros como pude ser Travis-CI

## ¿Cómo implementar la solución en producción?