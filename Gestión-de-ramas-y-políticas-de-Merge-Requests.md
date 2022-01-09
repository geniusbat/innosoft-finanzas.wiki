Existe una rama "master" común a todos los desarrolladores, esta rama se considerará "release", lo que significa es que solo debe haber código que no de errores. 
Los desarrolladores tienen como buena práctica hacer un pull de master a sus ramas personales cada día (todo depende de cuántas merge request se hagan).
Es obligatorio hacer pull cada vez que master se actualiza.

Los desarrolladores tendrán una rama individual para cada issue (o conjunto de issues que formen una funcionalidad) que tengan asignada, la rama deberá tener el mismo nombre (o muy parecido) a su issue.

Cuando una issue ha sido finalizada o se ha implementado una gran parte de la funcionalidad, se podrá solicitar una merge request a master, siempre y cuando no haya errores durante el build que se puede visualizar durante las comprobaciones de los commits. Para ello se realiza la petición y se comunica que la MR se ha abierto, tras lo cual, otro desarrollador deberá revisar y aceptar/denegar la petición.
