Al lanzar la aplicación se carga la información contenida en [import.sql](https://github.com/Aitorcay/RPClass/blob/master/plantilla/src/main/resources/import.sql). Desde este fichero podemos añadir entidades que se insertarán en las correspondientes tablas de las bases de datos al comienzo de la ejecución.

* Creación de un nuevo usuario:  para distinguir entre el perfil de docente y de un estudiante se utiliza el campo "roles". El valor en los campos relacionados con los logros y el progreso no importa en el caso de los docentes ya que no se utilizan (rellenar a 0 por comodidad).
```sql
INSERT INTO user(id,enabled,username,password,token,roles,first_name,last_name,elo,correct,passed,perfect,top) VALUES (
	1, 1, 'David Tercero', '{bcrypt}$2a$10$xLFtBIXGtYvAbRqM95JhcOaG23fHRpDoZIJrsF2cCff9xEHTTdK1u', 'abcdefg',
	'ADMIN', 'David', 'Tercero Arcos', 0, 0, 0, 0, 0
);

INSERT INTO user(id,enabled,username,password,token,roles,first_name,last_name,elo,correct,passed,perfect,top) VALUES (
	2, 1, 'ST.00A', '{bcrypt}$2a$10$xLFtBIXGtYvAbRqM95JhcOaG23fHRpDoZIJrsF2cCff9xEHTTdK1u', '1234567',
	'USER',	'José', 'Abril Riesco', 1050, 5, 1, 1, 0
);
```
* Creación de una nueva clase: habrá que añadir el profesor y los alumnos.
```sql
INSERT INTO st_class(id,name) VALUES (
	1, 'Clase del Profesor Fesor'
);

UPDATE st_class SET teacher_id=1 where id=1;
UPDATE user SET st_class_id=1 WHERE id=2;
```
* Creación de una nueva equipo: para cada uno habrá que indicar sus miembros y la clase a la que pertenece.
```sql
INSERT INTO st_team(id, bronze, correct, elo, gold, silver, team_name) VALUES (1, 0, 9, 1093, 0, 0,'Equipo A');

UPDATE user SET team_id=1 WHERE id=2;
UPDATE st_team SET st_class_id=1 WHERE id=1;
```
* Creación de una nueva meta: a partir de las metas se crean las instancias para los logros de cada estudiante y equipo. Es necesario especificar el objetivo, a quién van dirigidas, los hitos para avanzar a los siguientes niveles y una clave identificadora para la actualización de los logros en la aplicación.
```sql
INSERT INTO goal(id,description,levels,target,key) VALUES (
	1, 'XXX preguntas respondidas correctamente', '5,25,50,100,150', 'USER', 'CORRECT'
);
```
* Creación de un nuevo logro: los logros instancian una meta y según a quién vayan asociados se completará el campo "student_id" o "team_id".
```sql
INSERT INTO achievement (id, goal_id, level, progress, student_id, team_id) VALUES (1, 1, 1, 5, 2, null);
INSERT INTO achievement (id, goal_id, level, progress, student_id, team_id) VALUES (2, 3, 1, 1, 2, null);
INSERT INTO achievement (id, goal_id, level, progress, student_id, team_id) VALUES (3, 4, 1, 1, 2, null);
INSERT INTO achievement (id, goal_id, level, progress, student_id, team_id) VALUES (4, 5, 0, 1050, 2, null);
INSERT INTO achievement (id, goal_id, level, progress, student_id, team_id) VALUES (5, 8, 0, 0, 2, null);

INSERT INTO achievement (id, goal_id, level, progress, student_id, team_id) VALUES (31, 2, 0, 9, null, 1);
INSERT INTO achievement (id, goal_id, level, progress, student_id, team_id) VALUES (32, 6, 0, 1093, null, 1);
INSERT INTO achievement (id, goal_id, level, progress, student_id, team_id) VALUES (33, 7, 0, 0, null, 1);
```
* Creación de una nueva prueba: deberemos dar de alta la prueba, sus preguntas y las posibles opciones para responder. También es necesario indicar el docente autor de la prueba y la clase a la que está asociada.
```sql
INSERT INTO contest (id, enabled, complete, checked, name, start_date) VALUES (1, 0, 0, 0, 'Mi primer concurso', TIMESTAMP '2020-05-26 00:00:00');
UPDATE contest SET teacher_id=1 where id=1;
UPDATE contest SET st_class_id=1 WHERE id=1;

INSERT INTO question (id, text) VALUES (1, 'Pregunta 1: la repuesta es 1');
UPDATE question SET contest_id=1 WHERE id=1;

INSERT INTO answer (id, score, text) VALUES (1, 0, 'Sin responder');
INSERT INTO answer (id, score, text) VALUES (2, 1, 'Respuesta 1');
INSERT INTO answer (id, score, text) VALUES (3, 0, 'Respuesta 2');
INSERT INTO answer (id, score, text) VALUES (4, 0.5, 'Respuesta 3');
INSERT INTO answer (id, score, text) VALUES (5, 0, 'Respuesta 4');
UPDATE answer SET question_id=1 WHERE id=1;
UPDATE answer SET question_id=1 WHERE id=2;
UPDATE answer SET question_id=1 WHERE id=3;
UPDATE answer SET question_id=1 WHERE id=4;
UPDATE answer SET question_id=1 WHERE id=5;
```
* Creación de un nuevo resultado: deben haberse dado de alta la prueba a la que pertenece, el alumno que la ha resuelto y las opciones que ha escogido.
```sql
INSERT INTO result (id, correct, passed, perfect, score) VALUES (1, 5, true, true, 50.0);

UPDATE result SET contest_id=1 WHERE id=1;
UPDATE result SET user_id=2 WHERE id=1;

INSERT INTO result_answers (result_id, answers_id) VALUES (1, 2);
INSERT INTO result_answers (result_id, answers_id) VALUES (1, 8);
INSERT INTO result_answers (result_id, answers_id) VALUES (1, 14);
INSERT INTO result_answers (result_id, answers_id) VALUES (1, 20);
INSERT INTO result_answers (result_id, answers_id) VALUES (1,25);
```