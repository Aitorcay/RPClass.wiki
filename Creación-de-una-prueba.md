Para la creación de una nueva prueba será necesario rellenar el correspondiente fichero JSON.
Se proporcionan una plantilla y un ejemplo junto con el proyecto.

![Plantilla de fichero de prueba](https://github.com/Aitorcay/RPClass/blob/modelo/wiki/contestTemplate.PNG)

Simplemente será necesario rellenar el nombre de la prueba y las preguntas. Cada pregunta consta de un enunciado y un conjunto de opciones con las que responder. Las opciones incluyen el texto y su puntuación separados por --> (sin espacios). La puntuación es un valor entre -1 y 1 que representa el porcentaje de acierto.
* 1: respuesta correcta. Suma el 100% de puntuación de la pregunta.
* 0: respuesta incorrecta. 0% de puntuación de puntuación.
* (0 a 1): respuesta parcialmente correcta. Suma un % de puntuación de la pregunta.
* [-1 a 0): respuesta incorrecta con penalización. Resta un % de la puntuación de la pregunta.

![Ejemplo de fichero de prueba](https://github.com/Aitorcay/RPClass/blob/modelo/wiki/contestExample.PNG)

El siguiente paso, una vez rellenado el fichero, será cargarlo desde el panel de pruebas de la correspondiente clase. Las pruebas van asociadas a clases concretas.

<img src="https://github.com/Aitorcay/RPClass/blob/modelo/wiki/contestAdd.PNG" width="275">
<img src="https://github.com/Aitorcay/RPClass/blob/modelo/wiki/contestAdded.PNG" width="275">
<img src="https://github.com/Aitorcay/RPClass/blob/modelo/wiki/contestCreated.PNG" width="275">

Tras procesarse el fichero se mostrará la prueba en el contenedor. Al hacer click sobre ella navegaremos hasta la vista de pruebas y se mostrará la información completa de la misma.

![Prueba creada](https://github.com/Aitorcay/RPClass/blob/modelo/wiki/contestComplete.PNG)