# Gestión del código
## Gestión del código fuente
La estructura del repositorio será la siguiente:
![image](https://user-images.githubusercontent.com/38310034/203776073-8b1cc5b1-ea24-4c7c-9780-42ee6f2bfc54.png)


* **Una rama master** en la cual está la versión estable de la aplicación y nadie podrá realizar commits directamente, solo lo tendrán permitidos los coordinadores de cada equipo haciendo una pull request desde las ramas grupales explicadas a continuación.
* **Ramas grupales:** son ramificaciones que parten de master y nos sirve para dividirnos el trabajo en grupos de 6 miembros apoyando un desarrollo ágil y eficaz, las cuales se llamarán decide-part-chiclana-1, decide-part-chiclana-2, decide-part-chiclana-3.

* **Ramas personales:** parten de la rama grupal dependiendo de a qué grupo pertenezca el desarrollador. Los cambios se harán en esta rama para posteriormente hacer un merge a la rama grupal y finalmente a master siempre y cuando esté sin fallos.

La persona encargada de realizar la característica pertinente tendrá que hacer una solicitud mediante pull-request a su coordinador del subgrupo. Una vez esta persona, o aquellas encargada de comprobar los pull-request, hayan verificado dicha petición, el coordinador realizará el merge a la rama correspondiente a su subgrupo. Para master, habrá consenso entre los distintos coordinadores para ver quien realiza dichas mezclas.


## Plantilla para los commits, pull requests
`<type>(<scope>): <title>`<br>
 <br>
`<body>`<br>
`type: feat, fix, test`<br>
`scope: init, update, end`<br>

* Type: se indica si el commit es de una funcionalidad, un arreglo en fallos de código o para incluir tests.
* Scope: se indica si el commit es el primero de su tipo, si es una actualización o el cierre del mismo.
* Title: Breve y conciso. Expresa la idea general en una línea. Preferencia por participios, infinitivos y sustantivos.
* Body: Debe contar con un nivel de detalle suficiente como para que los demás miembros puedan comprender los cambios realizados.
