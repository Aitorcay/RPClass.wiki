Para la creación de una nueva clase será necesario rellenar el correspondiente fichero JSON.
Se proporcionan una [plantilla](https://github.com/Aitorcay/RPClass/blob/master/templates/plantilla_clase.json) y un [ejemplo](https://github.com/Aitorcay/RPClass/blob/master/templates/ejemplo_clase.json) junto con el proyecto.

```json
{
    "nombreClase": "escribe aqui el nombre de la clase",
    "alumnos": [
	{
		"nombre": "escribe aqui el nombre del estudiante",
		"apellidos": "escribe aqui los apellidos del estudiante"
	}
    ]
}
```

Simplemente será necesario rellenar el nombre de la clase y los nombre y apellidos de los alumnos. Una clase podrá incluir tantos alumnos como se desee, separados entre sí por comas.

```json
{
    "nombreClase": "Clase de ejemplo",
    "alumnos": [
	{
		"nombre": "Gloria",
		"apellidos": "Cebrian Pereiro"
	},
	{
		"nombre": "Agustín",
		"apellidos": "Grande Borrego"
	}
    ]
}
```

El siguiente paso, una vez rellenado el fichero, será cargarlo desde la vista de clases. Solamente las cuentas de los docentes tienen acceso a esta funcionalidad.

![Subida de fichero](https://github.com/Aitorcay/RPClass/blob/modelo/wiki/classAdd.PNG)
![Fichero subido](https://github.com/Aitorcay/RPClass/blob/modelo/wiki/classAdded.PNG)

Tras procesarse el fichero se mostrará la siguiente vista. La caja de la izquierda contiene un panel por cada estudiante especificado en el fichero. La caja de la derecha permite crear un los contenedores de los equipos.

![Creación de equipos](https://github.com/Aitorcay/RPClass/blob/modelo/wiki/classCreated.PNG)

Después de indicar el número de equipos simplemente habrá que pinchar en los paneles de los alumnos y arrastrarlos hasta el correspondiente grupo. Una vez organizados todos los alumnos guardar los cambios para terminar el proceso.

![Equipos organizados](https://github.com/Aitorcay/RPClass/blob/modelo/wiki/classTeams.PNG)

Una vez completados todos los pasos se añadirá la clase a la lista de creadas por el docente. La vista de esa clase incluirála lista de alumnos, la lista de equipos organizados y un panel desde el que añadir las pruebas asociadas a esa clase.

![Creación de clase completada](https://github.com/Aitorcay/RPClass/blob/modelo/wiki/classComplete.PNG)
