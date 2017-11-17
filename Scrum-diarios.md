El scrum master subirá acá que se resolvió en las reuniones, los problemas que se tuvo al hacer una historia de usuario:

1º reunión: Se discutió el tema de la interfaz con el orden que tienen cada una de las historias de usuarios. Nos basamos viendo el prototipo aprobado por el cliente y el UML para saber la relaciones entre las historias.

2º reunión: En el día 6/11/17 se realizó la vista de la página principal. La cual estará en todas las páginas. Se realizaron cambios al UML. Luego se escribieron las relaciones y validaciones de cada historia de usuario. Están implementados los métodos básico de controlador para cada modelo al crear eliminar, editar y ver uno. 

3º reunión: En el día 7/11/17 se realizó la vista de registro del usuario con los campos que se deben completar. Hubo inconvenientes con el despliegue de la lista de facultades (no se guarda el dato), al igual que con nivel (aunque se guarda el puntaje 1 por defecto). 
Se debe encontrar la manera para que la contraseña al escribirse no muestre lo que se está escribiendo. Se debe ver la relación del Id_nivel que le agregue al usuario. Se debe interpretar como hace la tabla de niveles para buscar de acuerdo a su puntaje (id correspondiente). Esto mismo se supone que se debe hacer con el id_facultad. Se aclara que id_nivel e id_facultad son nuevos campos agregados a la tabla de usuarios.

4º reunión: En el día 13/11/17 Se tuvo problemas con iniciar sesión, crear cuenta. Pero se resolvió de modo que las historias iniciar sesión, crear cuenta, cerrar sesión, están terminadas. Al poder terminar estas, se pudo resolver el problema del despliegue de la lista de facultades. El nivel se vera después. Falta crear pregunta, ver una pregunta, listar preguntas y por ultimo crear respuesta.

5º reunión: En el día 14/11/17 se creo la historia de usuario, crear pregunta y ver una pregunta. Se realizaron las validaciones correspondientes con respecto a los casos de no completar los campos correspondientes, avisando por pantalla un cartel o un mensaje en el campo de como debería completarlo. Y se le pudo dar un formato agradable a la vista con los botones correspondientes. Por lo tanto, falta las siguientes historias de usuario: listar preguntas y por ultimo crear respuesta.

6º reunión: En el día 15/11/17 se creo la historia de usuario, listar preguntas. Por lo tanto, falta crear una respuesta o varias para una pregunta determinada. Hubo complicaciones con esta ultima ya que aparece como error id de la pregunta (question_id) no existente. Falta poco para terminarla.

7º reunión: En el día 16/11/17 se creo la historia de usuario, crear una respuesta. Y se realizaron cambios con respecto a el formato de la misma y las validaciones correspondientes. Por lo tanto, se pudieron completar todas las historias de usuario. Las cuales fueron terminadas en el tiempo establecido por el cliente y los desarrolladores.