# Gestión del código
## Gestión del código fuente
La estructura del repositorio será la siguiente:
![image](https://user-images.githubusercontent.com/38310034/203776073-8b1cc5b1-ea24-4c7c-9780-42ee6f2bfc54.png)

* **Una rama deploy** en la cual están los incrementos funcionales de master una vez asegurado que todo funciona y con una configuración diferente para poder desplegarse automáticamente en master.
* **Una rama master** en la cual está la versión estable de la aplicación y únicamente recibirá merges desde las ramas grupales por parte de cada miembro.
* **Ramas grupales:** son ramificaciones que parten de master y nos sirve para dividirnos el trabajo en grupos de 6 miembros apoyando un desarrollo ágil y eficaz, las cuales se llamarán decide-part-chiclana-1, decide-part-chiclana-2, decide-part-chiclana-3.

* **Ramas personales:** parten de la rama grupal dependiendo de a qué grupo pertenezca el desarrollador. Los cambios se harán en esta rama para posteriormente hacer un merge a la rama grupal y finalmente a master siempre y cuando esté sin fallos.


## Plantilla para los commits, pull requests
`<type>(<scope>): <title>`<br>
 <br>
`<body>`<br>
`type: feat, fix, test, conf`<br>
`scope: init, update, end`<br>

* Type: se indica si el commit es de una funcionalidad, un arreglo en fallos de código, para incluir tests o de configuración.
* Scope: se indica si el commit es el primero de su tipo, si es una actualización o el cierre del mismo.
* Title: Breve y conciso. Expresa la idea general en una línea. Preferencia por participios, infinitivos y sustantivos.
* Body: Debe contar con un nivel de detalle suficiente como para que los demás miembros puedan comprender los cambios realizados.

Respecto a los commits de merge o revert, se dejarán por defecto. Indicar también que en caso de commits de configuración se podrán hacer directamente a la rama master o deploy, además como fixes que sean muy lógicos de solucionar (similar a los hotfixes de gitflow).

Además, deberán tenerse en cuenta las siete reglas a la hora de redactar un commit de git:
* Separa el título del cuerpo por una línea en blanco
* Limita el título a 50 caracteres
* Capitaliza el título
* No termina el título con un punto
* Utiliza el modo imperativo en el título
* Limita el cuerpo a 72 caracteres
* Utiliza el cuerpo para explicar qué y por qué vs cómo