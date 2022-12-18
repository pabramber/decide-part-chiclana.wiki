# decide-part-chiclana-3

* Grupo 3
* Curso escolar: 2022/2023
* Asignatura: Evolución y gestión de la configuración
* Milestone en el que se entrega la documentación: M3


## Miembros del equipo
| Miembro del equipo | Implicación |
| --- | --- |
| [García de la Vega García, Francisco](https://github.com/franciscogvg6) | N/A |
| [Marín Saltó, Roger](https://github.com/RogerMarin8) | N/A |
| [López Diaz, Sergio](https://github.com/serlopdia) | N/A |
| [Vega Rodríguez, Álvaro](https://github.com/alvvegrod) | N/A |
| Vidal Tevar, Gabriel | N/A |
| Ortiz Pagador, Alejandro | N/A |

## Enlaces de interés
* [Repositorio de código](https://github.com/pabramber/decide-part-chiclana)

## Índice
[1. Resumen ejecutivo](#1)  
[2. Descripción del sistema](#2)  
[3. Visión global del proceso de desarrollo](#3)   
[4. Entorno de desarrollo](#4)  
[5. Ejercicio de propuesta de cambio](#5)  
[6. Conclusiones y trabajo futuro](#6)   

### 1. Resumen ejecutivo <a name="1"></a>
</a> La funcionalidad de Censo que hemos implementado permite asociar a votaciones y votantes para que después en el módulo de Votación se pueda conocer quién puede votar en una votación u otra. En más profundidad, permitimos crear nuevos censos, importar ya existentes a partir de ficheros excel, filtrar por distintos atributos de los usuarios, exportar los usuarios de los censos a un excel, realizar importaciones con LDAP y hacer reuso del censo para otras votaciones. Además ofrecemos una interfaz intuitiva.

* ### Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
García de la Vega García, Francisco | 30 | 17 | 316 | 3 | 0 | Exportación de todos los censos a un excel.
[Marín Saltó, Roger](https://github.com/RogerMarin8) | 30 | 15 | 336 | 2 | 2 | Filtrado de censos por sus diferentes parámetros.
[López Diaz, Sergio](https://github.com/serlopdia) | 30 | 10 | 266 | 4 | 4 | Implementación de censos a partir de archivos excel.
[Vega Rodríguez, Álvaro](https://github.com/alvvegrod) | 40 | 38 | 400 | 2 | 1 | Frontend de la vista Censo y creación de censo.
Vidal Tevar, Gabriel | HH | XX | YY | ZZ | II | Importación de LDAP. (ABANDONÓ)
Ortiz Pagador, Alejandro | HH | XX | YY | ZZ | II | Reutilización de censos para diferentes votaciones. (ABANDONÓ)
**TOTAL** | 100 | 63 | 602 | 8 | 7 |

* ### Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:
* [decide-part-chiclana-1](https://github.com/pabramber/decide-part-chiclana): módulo de votación y cabina de votación
* [decide-part-chiclana-2](https://github.com/pabramber/decide-part-chiclana): autenticación, post procesado y visualización

### 2. Descripción del sistema <a name="2"></a>
Decide es una plataforma de voto electrónico seguro, que cumple una serie de garantías básicas, como la anonimidad y el secreto del voto. Está formado por varios módulos o subsistemas independientes conectados mediante API, simplificando los problemas y permitiendo la extensión en cualquier tecnología. Además, es un sistema de software libre con el código en GitHub (https://github.com/pabramber/decide-part-chiclana).

Cada subsistema se encarga de una tarea concreta en el sistema de voto, aunque puede haber tareas que impliquen la coordinación entre dos o más subsistemas. Estos subsistemas son:
* **Base:** Es el encargado de las funcionalidades comunes, teniendo un comportamiento similar al de una librería.
* **Autenticación:** Es el encargado de autenticar a los votantes, de manera que no vote más de una vez o de que el votante puede votar en esa votación.
* **Censo:** Es el encargado de controlar quién puede votar y quién no y quien lo ha hecho o no. Está relacionado con la autenticación, pero no es lo mismo, el censo es la autorización para votar en una votación en concreto, es decir, puede estar autorizado a entrar en el sistema a través de la autenticación, pero puede que no tengas autorización para votar en una determinada votación.
* **Votación:** Es el encargado de definir las preguntas y sus opciones.
* **Cabina de votación:** Es el encargado de la interfaz para votar, permitiendo al votante votar de la forma más sencilla posible.
* **Almacenamiento de votos:** Es el encargado de almacenar los votos cifrados en una base de datos, donde tenemos la relación directa de votante y voto. No se puede saber la intención de voto porque el voto estará cifrado en la base de datos, pero sí tendremos la información de quién ha votado y quién no.
* **Recuento:** Es el encargado de la parte criptográfica de una votación, de forma que no se pueda saber qué ha votado cada uno.
* **Post-procesado:** Es el encargado de traducir los datos tras el recuento a un resultado coherente con la votación.
* **Visualización de resultados:** Es el encargado de traducir los datos tras el post procesado a información más entendible.

A continuación, se muestra un esquema con la relación simplificada de cada subsistema: 
 
![esquema subsistemas ](https://github.com/pabramber/decide-part-chiclana/blob/master/resources/modulos.PNG)

Cambios realizados en el sistema:
En nuestro equipo (decide-part-chiclana-3) hemos realizado una nueva implementación de Censo, en específico, las siguientes funcionalidades:

1. **Frontend de administración de censo.** En la url "/census" ofrecemos un panel de administración del Censo en el que se puede acceder a todas las funcionalidades implementadas, tales como, addición de nuevas personas al Censo, importación y exportación de censo y filtrado y reutilización de censos.
2. **Grupos en censo para filtrado y agrupar.** Se crea una nueva vista donde se ven todos los votantes dentro del censo y además todos los filtros donde se podrán agrupar esos votantes de distintas maneras.
3. **Importación de censo desde excel.** Si lo desea, el administrador puede importar directamente un fichero excel que contenga los registros de censo nuevos que quiera importar, eso sí, estos ficheros deben encontrarse correctamente formateados según los campos de la base de datos del sistema.
4. **Exportación de censo.** Ofrecemos la posibilidad de extraer los datos de censo de la base de datos para que el usuario pueda editarlo externamente o utilizarlo para otros fines administrativos.

### 3. Visión global del proceso de desarrollo <a name="3"></a>
Para el reparto inicial de funcionalidades lo hicimos por deseo de cada desarrollador y por interés, al principio algunos desarrolladores del equipo no prestaban mucha atención al proyecto por tanto se lo comentamos y los que no prestaron excesiva atención fueron los últimos en escoger funcionalidades. También pensamos que esto es bueno para exprimir al máximo el potencial y la habilidad de cada desarrollador, aunque el grado dificultad de las funcionalidades de Censo no difieren mucho, consideramos que no habían funcionalidades mucho más difíciles o más fáciles que otras.

Cuando ya teníamos claro que iba a implementar cada uno, pasamos a pensar y valorar las dependencias con otras funcionalidades y como atacar estas ventajas e inconvenientes que surgieran. Todo esto se realizó en una reunión inicial entre los desarrolladores del equipo Censo. A partir de ahí, comenzamos a desarrollar con las ideas claras y de manera colaborativa con los demás, siempre avisábamos a través de las herramientas de comunicación de nuestro estado y avances cada vez que realizábamos algo nuevo o modificábamos algo, si tocaba algo de otro desarrollador, con anterioridad se le informaba del problema y se le consultaba.

Como herramientas de comunicación, hemos utilizado:
* **WhatsApp:** Aquí decidimos que lo suyo era disponer de un grupo global de todos los subgrupos del proyecto pero en el que solo se encontraran los representantes/coordinadores de cada decide-part, en nuestro caso, entró en ese grupo Álvaro Vega (coordinador) y Sergio López (desarrollador) pero que entró también ya que Álvaro a veces estaba demasiado ocupado y no podía prestar demasiada atención a WhatsApp. Esta decisión fue tomada porque pensamos que lo ideal era un grupo en el que se hablara poco para que el volumen de mensajes no fuera gigante y los mensajes importantes no se perdieran y fueran legibles por cada coordinador. Además de este grupo, cada decide-part contaba con otro grupo de WhatsApp con todos sus desarrolladores para poder informarse de las decisiones, problemas, etc. En general, poder llevar un seguimiento y control dentro de cada equipo.
* **Discord:** Discord nos brindó la posibilidad de crear servidores para poder realizar reuniones, llamadas privadas, compartir pantallas, intercambiar archivos y chatear. En esta herramienta si optamos por hacer un servidor con absolutamente todos los integrantes de este proyecto, consideramos que aquí el volumen de mensajes era más gestionable al contar con diferentes salas de chats según el tipo de mensajes que se quieran intercambiar, además contábamos con distintas salas de llamada. Aún así, cada decide-part-chiclana, decidió crear otro servidor a parte, ya que cada grupo consideró que no tenía por qué compartir archivos, mensajes que a otros grupos no le iban a incumbir/importar ni necesitar.

Además de emplear las herramientas hasta ahora nombradas, también hemos trabajado con:
* **GitHub Actions:** Para la integración continua (ver sección Gestión de la construcción e integración continua).
* **Codacy:** Para la gestión de la calidad. 
* **Docker:** Para el despliegue de contenedores.
* **Vagrant:** Para el despliegue en máquina virtuales.

Para terminar, exponemos un ejemplo de un cambio propuesto para el sistema y cómo hemos abordado todo el ciclo hasta tener ese cambio en producción:
Hablaremos de la funcionalidad de importación de censo:

1. Primeramente se debería de haber asignado esta tarea, como explicamos anteriormente, las funcionalidades se asignaron por preferencia, esta en concreto fue asignada a [Sergio López Díaz](https://github.com/serlopdia) porque pensó que podría llevarla correctamente.
2. Una vez asignada, se crea una issue en el tablero de del proyecto, se le asigna a Sergio, se le añaden etiqueta de estado de aceptada y opcionalmente una descripción.
3. Cuando Sergio empiece a realizar la tarea, cambiará la etiqueta a en trámite, y se pondrá a trabajar y a realizar sus cambios en el código.
4. Una vez la finalice, realizará su commit tal como se describe en la estandarización de la [gestión del código](https://github.com/pabramber/decide-part-chiclana/wiki/Gesti%C3%B3n-del-c%C3%B3digo), realizará el push desde su repositorio local a su rama de desarrollador en remoto, cambiará la etiqueta de la issue de en trámite a cerrada y pasará esta issue en el tablero a Done.
5. Después, Sergio, realizará una pull request a la rama de su grupo (decide-part-chiclana-3), que podrá valorar si aceptarla él mismo o avisar a cualquier otro integrante del grupo (decide-part-chiclana-3) para que se la revise.
6. Cuando ya se haya realizado un incremento funcional aceptable y con volumen, se hará una pull request a la rama "master", esta, igualmente la puede aceptar el que la realiza u otra persona del proyecto, aunque es preferible que la acepte otra persona y aún más, que pertenezca al mismo subgrupo.
7. Con todo esto, se podrá hacer otra pull request a la rama "deploy" para realizar el despliegue continuo en Render.

### 4. Entorno de desarrollo <a name="4"></a>
Los miembros del equipo de decide-part-chiclana-3 hemos optado por utilizar la misma configuración de Ubuntu para así intentar prevenir errores futuros debidos a versiones.

En cuanto la forma de editar el código fuente y visualizar los cambios realizados en Decide se ha decidido crear una carpeta encargada de contener el repositorio de Decide. Todos los miembros del equipo utilizan Visual Studio Code para la edición del código. Para visualizar los cambios sobre el código se ejecuta el archivo manage.py con el comando runserver y se busca la url indicada en el archivo local_settings.py.

Pasos a seguir para tener el entorno de desarrollo de forma funcional.
 1. Instalar una versión de Ubuntu, no importa si es en local o en una máquina virtual como podría ser VirtualBox.
  2. Instalar Python 3.8.
  3. Crear y activar un entorno virtual.
  4. Clonar repositorio de decide-part-chiclana.
  5. Instalar los requerimientos del proyecto. 
  6. Instalar Postgres.
  7. Abrir la línea de comando de Postgres. 
  8. Crear un usuario de Postgres.
  9. Crear una base de datos asociada a ese jugador.
  9. Configurar el archivo de local_settings.py con el usuario y base de datos que acabamos de crear. Configurar los puertos de salida y la url de ejecución de la apliación.
  10. Instalar Visual Studio Code. 
### 5. Ejercicio de propuesta de cambio <a name="5"></a>

La propuesta de cambio realizada en decide-part-chiclana-3 se puede ver en el módulo del censo. (url http://127.0.0.1:8000/census/)
<img width="1359" alt="Captura de pantalla 2022-12-18 a las 20 34 10" src="https://user-images.githubusercontent.com/114169000/208315848-31ade235-a948-42a8-ae23-33fe42873baf.png">

Allí podemos escoger las diferentes opciones del censo:
* **Crear un censo:**
<img width="1359" alt="Captura de pantalla 2022-12-18 a las 20 37 24" src="https://user-images.githubusercontent.com/114169000/208315942-7088dabb-1781-40c1-bfcc-b0cd82e4f4eb.png">
Y se añade directamente a la base de datos.

* **Ver un censo en concreto:**
* **Importar diferentes desde excel:**
* **Exportar los censos:**
* **Eliminar un censo:**
* **Filtrar los censos:**

Las otras dos opciones no funcionan debido al abandono del proyecto de dos participantes.
### 6. Conclusiones y trabajo futuro <a name="6"></a>

El proyecto decide ha sido la primera experiencia real utilizando código heredado. Hemos utilizado por primera vez tanto metodologías como herramientas, por ejemplo, el uso de entornos virtuales de desarrollo.

La parte más difícil de este proyecto ha sido la coordinación entre los distintos grupos. Aunque ya teníamos cierta experiencia, con el desarrollo de este proyecto hemos aprendido mucho más sobre esto. Desde el principio había que estar coordinados con los otros grupos, a parte, aprender la tecnología django y entender nuestra funcionalidad para realizarla lo mejor posible.

Decide-part-3 ha tenido que afrontar el abandono de 2 integrantes, cosa que no nos ha afectado en el desarrollo de código ya que cada uno tenía una funcionalidad y no dependíamos de ellas. A la hora de hacer la documentación si lo hemos notado ya que hemos tenido que realizarla entre los 4 integrantes que hemos quedado. En general, la comunicación ha sido buena y hemos actuado bien como equipo, nos hemos ayudado mutuamente y hemos repartido las tareas de manera equitativa. A la hora de las entregas todos los miembros hemos estado presente y no hemos tenido problemas entre nosotros.

Este proyecto real nos ha aportado madurez, sensatez y agilidad para la resolución de problemas cosa que nos resultará útil en nuestro futuro. 

En conclusión, destacamos la relación tanto interna en nuestro equipo como la externa entre los demás grupos a la hora de integrar dos o más funcionalidades. Relaciones que nos han permitido un buen desarrollo estructurado y evitar conflictos, elemento negativo en un proyecto.

Como trabajo futuro dentro de nuestro subgrupo de Censo, nos gustaría implementar las dos funcionalidades que no hemos podido implementar por el abandono de miembros y así tener la funcionalidad completa.


