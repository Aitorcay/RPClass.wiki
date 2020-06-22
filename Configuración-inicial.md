La configuración del sistema viene definida en tres ficheros:
* [application.properties](https://github.com/Aitorcay/RPClass/blob/master/plantilla/src/main/resources/application.properties): configuración general del sistema
* [application-default.properties](https://github.com/Aitorcay/RPClass/blob/master/plantilla/src/main/resources/application-default.properties): crea una base de datos para cada ejecución
* [application-externaldb.properties](https://github.com/Aitorcay/RPClass/blob/master/plantilla/src/main/resources/application-externaldb.properties): utiliza una base de datos externa
* [server.properties](https://github.com/Aitorcay/RPClass/blob/master/plantilla/server.properties): configuración del servidor HSQLDB

## Configuración del directorio de ficheros

El directorio en el que se almacenarán los archivos utilizados y generados por la aplicación se define en el fichero [application.properties](https://github.com/Aitorcay/RPClass/blob/master/plantilla/src/main/resources/application.properties). 

```
es.ucm.fdi.base-path: /tmp/iw
```

En dicha dirección se crearán las carpetas con las imágenes de perfil de los usuarios y equipos y los ficheros con los QR creados por los profesores. Aquí se incluirán otros recursos externos como podrían ser las plantillas a disposición de los docentes para creación de contenido.

## Configuración de la base de datos

La definición de la base de datos se realiza en el fichero de [application.properties](https://github.com/Aitorcay/RPClass/blob/master/plantilla/src/main/resources/application.properties).

```
spring.profiles.active: default 
```

La propiedad puede tomar dos valores
* default: se utilizará el fichero [application-default.properties](https://github.com/Aitorcay/RPClass/blob/master/plantilla/src/main/resources/application-default.properties) y se creará una nueva base de datos.
```
    spring.datasource.url: jdbc:hsqldb:mem:iw;create=true 
```
* externaldb: se utilizará el fichero [application-externaldb.properties](https://github.com/Aitorcay/RPClass/blob/master/plantilla/src/main/resources/application-externaldb.properties) y se utilizará una base de datos externa, la cual se espera que sea una HSQLDB y esté disponible en localhost.    
```
spring.jpa.hibernate.ddl-auto: create-drop
spring.datasource.url: jdbc:hsqldb:hsql://localhost/iwdb
```

Las propiedades por defecto para el servidor de la HSQLDB están definidas en el fichero [server.properties](https://github.com/Aitorcay/RPClass/blob/master/plantilla/server.properties):
```
server.database.0=file:/tmp/iwdb
server.dbname.0=iwdb
server.remote_open=true
```

En caso de que se desee incluir en la base de datos información por defecto puede utilizarse el fichero [application-externaldb.properties](https://github.com/Aitorcay/RPClass/blob/master/plantilla/src/main/resources/application-externaldb.properties). Este cargará su contenido al iniciarse la aplicación si es correcto y respeta las restricciones definidas por el modelo de datos.