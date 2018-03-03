### _Tema:_ **DATA Set Aves.**
 1. **Objetivo**
    
    El presente trabajo tiene como finalidad, adquirir nuevas destrezas las misma que se ven reflejadas en este mismo proyecto; por otra parte el desarrollo del mismo impulsa la investigación y el ingenio.

 2. **Descripción del problema**
 
    La falta de estructura en los datos, por lo que se debía crear un modelo de BD. No sin antes relizar un limpieza de los mismos, evitando lo maximo posible la perdida de los mismos.

 3. **Modelado de la BD**

    La Base de Datos fue diseña con POSTGRES por lo que se sugiere usar este motor de BD.
![BD POSTGRES](https://github.com/programacion-taw-utpl-001/gp31-final-grupo003/blob/master/Modelado%20Aves%20Final%20GP%20Academia.png)

 4. **Construcción de la aplicación**

    Si desea replicar este proyecto visite el enlace que se ha colado abajo, para mayor informacion.
 
    [Guia](https://github.com/programacion-taw-utpl-001/gp31-final-grupo003/wiki/Guia)
 5. **Conclusiones**
    + Se debe tener especial cuidado al crear la BD, pues el modelo que se generar no distingue caracteres especiales.
    + DJANGO ofrece una manipulación de datos, mas sencilla lo cual no requerie de mucho esfuerzo.
    + La ejecución de la aplicación se puede ver afecta por la limitada capacidad de almacenamiento de la memoria cache.
 6. **Recomendaciones**
    - Siempre que se crea una vista se la debe incluir en el archivo urls.py de tu aplicación, por lo que la dirección que se coloca luego de "r'^direccion" nunca se debe repetir.
    - Sería de gran ayuda brindar mas clases con respecto a las consultas en DJANGO, y a la generación de AJAX.
    - Si un campo contiene letra y números, no usar dicho campo para aplicar un filtro.
    - Procura llevar una buena documentación del codigo, a no ser que tengas una excelente memoria.
 7. **Bibliografia**

    - Cristian Aguirre. Correo: ceaguirre6@utpl.edu.ec
    - Rocio Jaramillo. Correo: rcjaramillo@utpl.edu.ec

 8. **Anexos**

    - Si al replicar el proyecto, todo marcho bien se puede visualizar la siguiente pantalla como el HOME de la aplicación.
![Principal Sitio](https://github.com/programacion-taw-utpl-001/gp31-final-grupo003/blob/master/HOME.png?raw=true)
    - Para proceseder a montar la BD, puede hacer uso de la siguiente información.
[Modelo SQL](https://github.com/programacion-taw-utpl-001/gp31-final-grupo003/blob/master/AvesBD%20PostgreSQL.sql)
    Antes de montar este modelo debe descargar los siguientes archivos, así mismo no olvide cambiar la dirección en la sentencia COPY.
        + [Carga Datos](https://github.com/programacion-taw-utpl-001/gp31-final-grupo003/blob/master/cargaAves.sql)
        + [Archivo Aves](https://github.com/programacion-taw-utpl-001/gp31-final-grupo003/blob/master/db-aves-lista.csv)
        + [Archivo UrlFotos](https://github.com/programacion-taw-utpl-001/gp31-final-grupo003/blob/master/ruta-aves.csv)

    - En caso de tener inconvenientes con la creación de la BD, puede hacer uso del siguiente respaldo.
[Backup BD](https://github.com/programacion-taw-utpl-001/gp31-final-grupo003/blob/master/BDAves.backup)

