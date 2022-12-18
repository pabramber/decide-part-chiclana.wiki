# Documento del proyecto
* Grupo: 2
* Curso escolar: 2022/23
* Asignatura: Evolución y gestión de la configuración




**Índice**   
1. [Resumen ejecutivo](#id1)
2. [Indicadores del proyecto](#id2)
3. [Integración con otros equipos](#id3)
4. [Descripción del sistema](#id4)
5. [Visión global del proceso de desarrollo](#id5)
6. [Entorno de desarrollo](#id6)
7. [Gestión de incidencias](#id7)
8. [Gestión del código fuente](#id8)
9. [Gestión de la construcción e integración continua](#id9)
10. [Gestión de liberaciones, despliegue y entregas](#id10)
11. [Ejercicio de propuesta de cambio](#id11)
12. [Conclusiones y trabajo futuro](#id12)

## Resumen ejecutivo<a name="id1">
</a>Los nuevas funcionalidades que hemos decido implementar hacen que el sistema sea más  funcional a las necesidades de las personas, ya que hemos empleados distintos algoritmos de procesado para los recuentos de votos, autenticación con usuario y redes sociales, una api de usuarios, una página principal para mejorar la visualización y accesibilidad de la aplicación, vistas de registro y login además de gráficas para la correcta visualización de votos electorales.

## Indicadores del proyecto<a name="id2">
| Miembro del equipo        | Horas       | Commits       | LoC          | Tests | Issues | Incremento |
|---------------------------|-------------|---------------|--------------|-------|--------|------------|
| Gallardo Roco, Raúl       | 55           | 20            | 406          | 6     | 3      | Funciones de postprocesado Borda y Hare, envio de email al registrarse y autenticacion por Google y Facebook.          |
| Gómez Arias, Nuria        | 40           | 19            | 334          | 4     | 1      | Implementados 2 métodos de postporcesado y añadidas gráficas para la visualización de postporcesado         |
| Ortiz Guerra, Juan Antonio| 47           | 27            | 419          | 12     | 1      | Realizada Api de Usuarios, con todos los métodos CRUD del mismo.          |
| Páez Páez, Jesús          | 41          | 21            | 364          | 6     | 1      | Implementados 3 métodos de postprocesado y 2 gráficas para la visualización de votos          |
| Piñero Calera, Borja      | 50           | 33            | 970          | 10     | 3      | Vistas de registro y login, sistema de comprobacion de contraseñas, vista principal de usuario con votaciones activas          |
| Ramos Berciano, Pablo     | 63           | 31            | 407          | 2     | 2      | Funciones de postpresado DHONDT y DROOP, añadido de gráficas nuevas y configuración del repositorio (actions, render, etc)          |
| TOTAL                     | 296           | 151           | 2898         | 40     | 9      | -          |

### 2.1.- Evidencias de los indicadores
A continuación se muestran enlaces de las evidencias de estos indicadores o la forma de la que se han calculado.

#### 2.1.1.- Cálculo de LoC
Para obtener el número exacto de LoC se ha ejecutado el comando git fame, el cual muestra una lista que sigue el siguiente formato:

<p>Active files: AA</p>
<p>Active lines: BB</p>
Se muestra a continucación una tabla con el nombre de cada usuario y el número de líneas de codigo, de commits y de ficheros modificados; así como una distribución en tanto por cien de los mismos.

## Integración con otros equipos<a name="id3">
</a>Se ha decidido integrarse conjuntamente todos los equipos que conforman decide-part-chiclana. La integración entre los equipos es mediante un repositorio común denominado [decide-part-chiclana](https://github.com/pabramber/decide-part-chiclana.git). Está integración se ha hecho posible gracias a los coordinadores de cada grupo que han tenido reuniones periódicas para establecer y coordinar correctamente el repositorio.

Dentro del repositorio cada equipo tiene su rama, cada miembro de los equipos tiene su propia rama para sus feature. La gestión de está integración se encuentra definida paso a paso en el documento de [Gestión de la construcción e integración continua](https://github.com/pabramber/decide-part-chiclana/wiki/Gestión-de-la-construcción-e-integración-continua).

## Descripción del sistema<a name="id4"></a>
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

### Cambios desarrollados para el proyecto:  
Con decide-part-chiclana-2 hemos llevado a cabo una evolución del proyecto Decide descrito anteriormente. Los cambios han sido realizados en los módulos de autenticación, post-procesado y visualización, desarrollando las siguientes funcionalidades:  
1. **Autenticación y registro a través de htmls.** Se han creado vistas estáticas con las que te puedes logar y registrar, de forma que se validan distintas restricciones en estos formularios.
![imagen](https://user-images.githubusercontent.com/99967600/206994381-a4b6630b-c450-4225-a261-1222b755ac8b.png)
![imagen](https://user-images.githubusercontent.com/99967600/206994446-4a08df4b-f5a8-4034-868d-f293aa05ec9b.png)
  
2. **Autenticación a través de redes sociales.** Como se ha visto en la imagen anterior, existe la posibilidad de autenticarse usando tanto una cuenta de Google como de Facebook.

3. **Vista con todas las votaciones por votar de usuario autenticado.** En la página de inicio se muestra las votaciones propias que tiene el usuario logado.  
![imagen](https://user-images.githubusercontent.com/99967600/206995671-33197931-5c97-423e-a431-31d4697fb587.png)

4. **Api para usurio.** Api que dispone varios endpoints que permite disintas operaciones CRUD para los usuarios.

5. **Varias funciones de postprocesado.** Se han implementado nuevas funciones de postprocesado como DHONDT, DROOP, borda para votaciones de preferencia, etc.
![imagen](https://user-images.githubusercontent.com/99967600/206997296-1f4638ab-0220-4ba9-8d25-7a6d11fe72b6.png)

6. **Más gráficas en visualizado.** Se han añadido más gráficas para visualizar los resultados.
![imagen](https://user-images.githubusercontent.com/99967600/206997684-4e199bc0-3d64-4956-a7a9-2a5b3fcf744f.png)
![imagen](https://user-images.githubusercontent.com/99967600/206997863-cffadde0-c0f4-466b-8abe-618aef8a3e3d.png)
![imagen](https://user-images.githubusercontent.com/99967600/206997940-cc8c061f-c909-4487-9882-935aede210d8.png)
![imagen](https://user-images.githubusercontent.com/99967600/206998010-40627575-695a-4b43-b7e3-e63ff1eaa2e2.png)
![imagen](https://user-images.githubusercontent.com/99967600/206998131-2bd28638-6e16-4361-890e-bf6ca360cfa4.png)
![imagen](https://user-images.githubusercontent.com/99967600/206998217-e5ee8cb6-89fc-4d59-bd43-d6e1fbc7cca5.png)
![imagen](https://user-images.githubusercontent.com/99967600/206998312-c97d2944-5f3a-4165-b70d-2b9e2b361700.png)
![imagen](https://user-images.githubusercontent.com/99967600/206998392-e9cee2ad-7b39-4c83-aa1a-c047ae0200cc.png)
![imagen](https://user-images.githubusercontent.com/99967600/206998485-4de1139c-120c-4870-aeb4-4abe733c7ce7.png)


## Visión global del proceso de desarrollo<a name="id5"></a>
Para desarrollar el proyecto, a nivel interno del subequipo de decide-part-chiclana-2, se realizo una repartición de las tareas sugeridas en la wiki, que son las tareas que están asignadas en el tablero del equipo.

Para trabajar de manera conjunta, hemos usado las siguientes herramientas:
* **WhatsApp:** Mediante un grupo formado por todos los integrantes del equipo, se he llevado a cabo el seguimiento y control del proyecto.  
* **Discord:** A través de un servidor de esta herramienta, hemos realizado una serie de llamadas para solucionar las incidencias que nos han surgido durante el desarrollo del proyecto, consultar dudas al resto del equipo o intercambiar cualquier información relacionada con el proyecto.
* **Issues:** Una vez definida la gestión de incidencias, se empezó a usar las propias herramientas que proporciona Github.
* **Tablero:** Además de las issues, se empezó a usar el tablero.

Además de emplear las herramientas hasta ahora nombradas, también hemos trabajado con:
* **GitHub Actions:** Para la integración continua (ver sección Gestión de la construcción e integración continua).
* **Codacy:** Para la gestión de la calidad. 
* **Docker:** Para el despliegue de contenedores.
* **Vagrant:** Para el despliegue en máquina virtuales.

Para terminar, exponemos un ejemplo de un cambio propuesto para el sistema y cómo hemos abordado todo el ciclo hasta tener ese cambio en producción:

1. Lo primero es asignar esta tarea a un miembro del equipo, y para ello se echa a suertes como se explicó anteriormente o se autoasigna si no es una de las funcionalidades pensadas inicialmente.
2. Una vez que está asignada a un miembro, se crea una issue en el tablero de GitHub de github la persona a la que está asignada.
3. A continuación, se desarrolla dicha tarea y pasa a la parte de “In progress”.
4. Una vez desarrollada esta tarea, se realiza un commit con el formato acordado (ver sección “Gestión del código fuente”).
5. Después, se hace push a la rama correspondiente (la del miembro que ha desarrollado la funcionalidad) y se pasa esta issue a “Done”.
6. A continuación, se siguen los pasos para integrar los cambios según la sección "Gestión del código fuente".

## Entorno de desarrollo<a name="id6">
</a>Todos los miembros de decide-part-chihclana-2 han usado el mismo entorno de desarrllo con algunas variaciones. Cuatros de los integrante tiene como sistema operativo Ubuntu 20.04 instalado en una partición aparte de su ordenador. Otro miembro usa Ubuntu desde un disco duro externo y el último miembro usa WSL, una máquina virtual que emula Ubuntu sobre un sistema Windows 11. Todos los integrantes tiene instalado Git en sus dispositivos con el fin de poder trabajar en conjunto. El IDE usado por todos los miembros ha sido Visual Studio Code.
Para disponer de un entorno de desarrollo desde cero hay que realizar los siguientes pasos:
* Tener un sistema operativo Ubuntu, a ser posible en su versión 20.04 e instalado en el disco duro de nuestro ordenador
* Tener git instalado y habernos clonado el repositorio
* Disponer de un editor de código, en nuestro caso Visual Studio Code
* Tener instalado python y disponer de un entorno virtual creado
* Cargar el entorno virtual de python para usarlo en el desarrollo
* Instalar todos los requisitos del sistema mediante pip y el fichero requirements.txt
* Crear la base de datos y el usuario gestor de la base de datos
* Crear la base de datos postgres y el usuario gestor de la base de datos
* Configurar el local_settings de nuestro proyecto clonado con los datos de la base de datos creada
* Aplicar las migraciones
* Ejecutar el proyecto

Las herramientas usadas han sido:
* Ubuntu 20.04: como sistema operativo
* WSL: como tecnología de virtualización de Ubuntu
* Git: como gestor del código
* GitHub: como gestor del código en remoto
* Visual Studio Code: como IDE
* Pip: como gestor de paquetes Python
* Postgres: como base de datos
* Locust: como entorno de desarrollo de tests de carga
* Selenium: como entorno de desarrollo de tests de vistas
* Selenium IDE: como extensión para grabar los pasos de los tests de vistas


## Gestión de incidencias<a name="id7">
La gestión de incidencias se realizó entre los miembros de decide-part-chiclana. Enlace a la información: [Gestión de incidencias](https://github.com/pabramber/decide-part-chiclana/wiki/Gestión-de-incidencias)

## Gestión del código fuente<a name="id8">
La gestión del código fuente se realizó entre los miembros de decide-part-chiclana. Enlace a la información: [Gestión del código fuente](https://github.com/pabramber/decide-part-chiclana/wiki/Gestión-del-código)

## Gestión de la construcción e integración continua<a name="id9">
La gestión de la construcción e integración continua se realizó entre los miembros de decide-part-chiclana. Enlace a la información: [Gestión de la construcción e integración continua](https://github.com/pabramber/decide-part-chiclana/wiki/Gestión-de-la-construcción-e-integración-continua)

## Gestión de liberaciones, despliegue y entregas<a name="id10">
La gestión de de liberaciones, despliegue y entregas se realizó entre los miembros de decide-part-chiclana. Enlace a la información: [Gestión de liberaciones, despliegue y entregas](https://github.com/pabramber/decide-part-chiclana/wiki/Gestión-de-las-liberaciones,-despliegue-y-entregas)
## Ejercicio de propuesta de cambio<a name="id11">
</a>Proponer un cambio en decide-part-chiclana implica crear una issue de tipo change como viene definido en [Gestión de incidencias](https://github.com/pabramber/decide-part-chiclana/wiki/Gestión-de-incidencias). A modo de ejemplo tenemos esta issue: [Issue 154](https://github.com/pabramber/decide-part-chiclana/issues/154)

## Conclusiones y trabajo futuro<a name="id12">
</a></a>El proyecto decide ha sido la primera aproximación real que hemos tenido para enfrentarnos a la tarea de evolucionar código fuente heredado, en un lenguaje de programación desconocido para la mayoría de los miembros del equipo y empleando metodología de trabajo novedosa, como son los entornos virtuales de desarrollo.

Además de a la evolución tecnológica, el desafío de coordinarnos entre distintos grupos de desarrolladores, teniendo que relacionarnos unos con otros, entender los requisitos solicitados, la arquitectura de Django y sobre todo, la difícil tarea de tomar decisiones y afrontar de manera autónoma los problemas que se nos han ido presentando a lo largo de estos meses de trabajo.

Precisamente, la parte más complicada del trabajo entre diferentes equipos es la coordinación y la cohesión interna de cada subgrupo.

En decide-part-chiclana, hemos sido afortunados en este última aspecto ya que todos hemos colaborado en el desarrollo de un entorno de trabajo adecuado y donde ha primado la cooperatividad y el compañerismo a la hora de la toma de decisiones y el desarrollo de las tareas de desarrollo. Compañerismo que viene denotado por tomar en conjunto todas las decisiones importantes, tanto positivas, como la configuración del entorno de trabajo, la política de commits, aportando información y colaborando en la redacción de los contenidos que sirvieran de vehículo para el correcto funcionamiento del proyecto. También hemos estado involucrados activamente en las decisiones más difíciles, como la configuración del sistema de integración continua y el despliegue en Render.

Sin lugar a dudas, esta simulación tan real no puede más que aportarnos ese grado de madurez, sensatez, agilidad para la resolución de los problemas, que necesitaremos en breve al término del curso actual.

Estas conclusiones del proyecto realmente son un análisis de las buenas y malas decisiones que hemos tomado durante el desarrollo del mismo. Ideas clave que podrían resumir la experiencia de trabajo en equipo en el grupo de decide-part-chiclana:

Una buena relación interna de los miembros del equipo y externa con los demás compañeros, contribuyen a que le proyecto sea realizable en el tiempo estipulado, ya que favorece la implicación de todas las personas en el mismo. Una planificación adecuada ayuda a no delegar en pocas personas y a prevenir fallos desafortunados en momentos cruciales, como el despliegue.

Como trabajo futuro dentro de nuestro subgrupo de visualización, nos gustaría implementar el maquetado completo de la web, así como el desarrollo de una aplicación móvil que pueda acercar la toma de decisiones, votaciones, en definitiva, la democracia, a las personas, para que así consigamos un mundo más ecuánime y cooperativo.

