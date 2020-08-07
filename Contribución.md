## Personas que contribuyeron al proyecto

- El proyecto ha sido realizado en su totalidad por Raúl de Paz Navajas.
- En dicho proyecto se realizó:
    - Selección de la Empresa.
    - Detección de la Necesidad.
    - Análisis de la Solución.
    - Levantamiento de Requerimientos.
    - Diseño de la Arquitectura.
    - Planeación y ejecución del Proyecto.

## Pasos para la colaboración 

- Se debe acudir a la pestaña de **_Issues_** para ver los temas pendientes dentro del proyecto.
- Una vez identificado el Requerimiento pendiente (_issue_) que se va realizar se lo debe asignar para evitar que otro programador trabaje en la misma funcionalidad.
- Sobre la rama _develop_ del proyecto, en el entorno local del programador, se deber realizar un _pull_ para asegurarnos de contar con todos los cambios del proyecto en dicha rama.
- Una vez actualizados se sacará una rama _feature_ desde la rama _develop_ a la cual se la debe llamar de igual modo que al Requerimiento o _Issue_
- Se implementa la funcionalidad solicitada-
    - Es indispensable implementar las pruebas unitarias con JUnit
- Una vez finalizado el requerimiento se debe _commitar_ y _pushear_ al servidor
- Cuando la rama del servidor tenga todos los cambios se deberá solicitar el _Pull Request_ hacia la rama de _develop_
- En un periodo de entre 24 y 72 horas se proporcionará _feedback_ referente al _Pull Request_
    - En caso de ser todo correcto y haber pasado las pruebas satisfactoriamente el _Pull Request_ se aprobará.
- Una vez _mergeado_ con _develop_ se planeará su actualización a producción su consiguiente _merge_ a _master_