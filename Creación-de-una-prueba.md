Para la creación de una nueva prueba será necesario rellenar el correspondiente fichero JSON.
Se proporcionan una [plantilla](https://github.com/Aitorcay/RPClass/blob/master/templates/plantilla_prueba.json) y un [ejemplo](https://github.com/Aitorcay/RPClass/blob/master/templates/ejemplo_prueba.json) junto con el proyecto.

```json
{
    "nombreConcurso": "escribe aqui el nombre de la prueba",
    "preguntas": [
        {
	    "enunciado": "escribe aqui el enunciado de la pregunta",
	    "respuestas": [
	        "escribe aqui una opcion-->escribe aquí el porcentaje de puntuación (un valor entre -1 y 1)",
	        "escribe aqui una opcion-->escribe aquí el porcentaje de puntuación (un valor entre -1 y 1)",
	        "escribe aqui una opcion-->escribe aquí el porcentaje de puntuación (un valor entre -1 y 1)",
	        "escribe aqui una opcion-->escribe aquí el porcentaje de puntuación (un valor entre -1 y 1)"
	    ]
	}
    ]
}
```

Simplemente será necesario rellenar el nombre de la prueba y las preguntas. Cada pregunta consta de un enunciado y un conjunto de opciones con las que responder. Las opciones incluyen el texto y su puntuación separados por --> (sin espacios). La puntuación es un valor entre -1 y 1 que representa el porcentaje de acierto.
* 1: respuesta correcta. Suma el 100% de puntuación de la pregunta.
* 0: respuesta incorrecta. 0% de puntuación de puntuación.
* (0 a 1): respuesta parcialmente correcta. Suma un % de puntuación de la pregunta.
* [-1 a 0): respuesta incorrecta con penalización. Resta un % de la puntuación de la pregunta.

```json
{
    "nombreConcurso": "Concurso de prueba",
    "preguntas": [
	{
	     "enunciado": "¿Cuál de las siguientes afirmaciones sobre las arquitecturas paralelas existentes es falsa?",
	     "respuestas": [
		"La arquitectura más potente del mundo ofrece un rendimiento del orden de decenas de Petaflops-->0",
		"Para las aplicaciones de alto rendimiento acopladas se requiere una red de interconexión de baja latencia-->0",
		"Según el Top500 la arquitectura más común es la memoria compartida-->1",
		"El uso de una infraestructura Cloud no implica realizar cambios en las aplicaciones-->0"
	    ]
	},
	{
	    "enunciado": "¿Cuál de las siguientes afirmaciones sobre tipos de aplicaciones es falsa?",
	    "respuestas": [
		"Las aplicaciones de alta productividad no requieren el uso de un modelo de programación paralela-->0",
		"El modelo de alta productividad es compatible con el de alto rendimiento ya que cada tarea puede requerir el uso simultaneo de varios procesadores-->0",
		"Los flujos de trabajo (workflows) son un ejemplo de aplicación de alta productividad-->0",
		"Las aplicaciones de alta productividad son sólo aquellas que se ejecutan sobre arquitecturas de ejecución oportunistas-->1"
	    ]			
	}
    ]
}
```

El siguiente paso, una vez rellenado el fichero, será cargarlo desde el panel de pruebas de la correspondiente clase. Las pruebas van asociadas a clases concretas.

<img src="https://github.com/Aitorcay/RPClass/blob/modelo/wiki/contestAdd.PNG" width="225">
<img src="https://github.com/Aitorcay/RPClass/blob/modelo/wiki/contestAdded.PNG" width="225">
<img src="https://github.com/Aitorcay/RPClass/blob/modelo/wiki/contestCreated.PNG" width="225">

Tras procesarse el fichero se mostrará la prueba en el contenedor. Al hacer click sobre ella navegaremos hasta la vista de pruebas y se mostrará la información completa de la misma.

![Prueba creada](https://github.com/Aitorcay/RPClass/blob/modelo/wiki/contestComplete.PNG)