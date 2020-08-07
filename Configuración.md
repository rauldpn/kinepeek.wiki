## Archivos de Configuración

En cuanto a la configuración de la aplicación, debido a su sencillez, no es muy compleja. Por tanto tenemos los siguientes archivos de configuración (los cuales se pueden encontrar en el código fuente):

1. pom.xml
2. travis.yml

En cuanto a la base de datos se entiende que estará en la misma máquina en la que se esté ejecutando la aplicación web, por tanto no hay fichero de configuración con la dirección IP o credenciales. Las credenciales que usa la aplicación para la base de datos son kinepeek/kinepeek

## Configuración de los Requerimientos

##### Proceso de levantamiento de un nuevo requerimiento

En caso de necesitar o ver conveniente agregar nueva funcionalidad a la aplicación se deberá seguir, sin excepción alguna, el siguiente proceso para la aprobación y realización del requerimiento.

1. Se envía una solicitud de cambio o mejora al líder del proyecto.
   1. Se debe especificar el motivo por el cual se considera necesario el cambio o mejora.
   1. Se debe indicar, con el mayor detalle posible, en qué consiste el cambio o mejora.
2. Se evaluará la solicitud considerando su beneficio, utilidad y viabilidad.
3. Una vez aprobada se le definirá:
   1. Documento de análisis funcional.
   1. Documento de casos de uso.
   1. Documento de análisis técnico.
   1. Ficha del requerimiento.
4. Una vez que se cuenta con número de requerimiento se procederá a darlo de alta en Zube (aplicación de gestión de proyectos usada) junto con lo siguiente
   1. Estimación de tiempo de desarrollo
   1. Peso del requerimiento (en base a los requerimientos activos que pueda tener el proyecto)
   1. Prioridad del requerimiento.
   1. Etiquetado.
5. Una vez en Zube y en base a la configuración descrita en el punto _4)_ el requerimiento se pasará al *backlog* 
6. El proyecto se administra vía Kanban, por tanto el desarrollador tomará el requerimiento en el orden asignado y procederá a su desarrollo de la siguiente manera.
   1. Se generará un rama para el ticket la cuál debe salir de la rama _develop_
   1. Se realiza el desarrollo y sus pruebas unitarias.
   1. Una vez que esté listo se solicitará su inclusión (_Pull Request_) a la rama de _develop_
   1. Una vez aprobado el _PR_ y juntado el requerimiento a _develop_ se planificará su _merge_con _master_ y subida a producción.