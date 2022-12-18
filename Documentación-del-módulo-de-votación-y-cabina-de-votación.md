# decide-part-chiclana-1
* Grupo 3
* Curso escolar: 2022/2023
* Asignatura: Evolución y gestión de la configuración
## Miembros del equipo

| Miembro | Implicación |
| ------------- | ------------- |
| [Benítez Morales, Alberto](https://github.com/albertobemo7) | 10 |
| [Casamitjana Benítez, Juan José](https://github.com/JuanJoCasamitjana) | 10 |
| [García Oliva, Juan ](https://github.com/juangarcia16) | 10 |
| [Gavira Serrano, David](https://github.com/davidg43) | 10 |
| [Salazar Caballero, Alberto](https://github.com/albertsalazar) | 0 |
| [Toro Valle, Daniel](https://github.com/dantorval-us) | 10 |

## Enlaces de interés:
* [Repositorio de código](https://github.com/pabramber/decide-part-chiclana) 

## Índice
[1. Indicadores del proyecto](#1)  
[2. Integración con otros equipos](#2)  
[3. Resumen ejecutivo](#3)  
[4. Descripción del sistema](#4)  
[5. Visión global del proceso de desarrollo](#5)  
[6. Entorno de desarrollo](#6)  
[7. Ejercicio de propuesta de cambio](#7)  
[8. Conclusiones y trabajo futuro](#8)  

### 1. Indicadores del proyecto <a name="1"></a>

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Benítez Morales, Alberto](https://github.com/albertobemo7) | HH | 14 | 314 | 4 | II | 1. Listado de votaciones a cada usuario <br> 2. Envío email confirmación voto
[Casamitjana Benítez, Juan José](https://github.com/JuanJoCasamitjana) | 52 | 38 | 304 | 07 | 4 | 1. Generar una votación a partir de un archivo <br> 2. Votación de imagenes
[García Oliva, Juan ](https://github.com/juangarcia16) | 56 | 37 | 305 | 03 | 16 | 1. Implementar tipo de votación (deprecated) <br> 2. Implementar votación por preferencia <br> 3. Integrar votación por puntuación <br> 4. Configuración de despliegue en docker
[Gavira Serrano, David](https://github.com/davidg43) | 48 | 20 | 498 | 04 | 07 | 1. Comienzo y fin automatizado de votaciones.<br> 2. Modificación de filtros de votaciones.  
[Salazar Caballero, Alberto](https://github.com/albertsalazar) | HH | XX | YY | ZZ | II | _Descripción breve_
[Toro Valle, Daniel](https://github.com/dantorval-us) | 58 | 19 | 490 | 7 | 16 | 1. Votaciones de Sí/No.<br>  2. Almacenar en un fichero local los resultados de una votación.
**TOTAL** | tHH  | tXX | tYY | tZZ | tII |

Cabe mencionar que todos estos indicadores han sido obtenidos gracias a la herramienta git fame.

### 2. Integración con otros equipos <a name="2"></a>
Nuestra integración surge a raíz de la creación de un único repositorio para todos los subgrupos en el que hemos tenido que mantener una integración continua. Los equipos con los que se ha integrado y los motivos por lo que lo ha hecho son: 
* [decide-part-chiclana-2](https://github.com/pabramber/decide-part-chiclana): con este subgrupo hemos estado colaborando continuamente puesto que sus módulos asignados se encontraban íntimamente ligados a los nuestros. Para empezar se han encargado de la autenticación de usuario, que nosotros hemos utilizado para ofrecer a los usuarios un listado de las votaciones en las que pueden votar. También se han encargado de implementar las distintas funciones de postprocesado y permitir que nuestros tipos de votaciones fueran correctamente procesadas, así como, posteriormente visualizadas con gráficos y datos estadísticos.
* [decide-part-chiclana-3](https://github.com/pabramber/decide-part-chiclana): nuestra integración con este subgrupo se ha llevado a cabo simplemente por el módulo de censo, en el cual han realizado cambios para ofrecer mayor información de los votantes. Esta información ha sido integrado en nuestro módulo de cabina, en el listado de votaciones acorde a las votaciones en las que puede votar el usuario autenticado.

### 3. Resumen ejecutivo <a name="3"></a>
El subgrupo correspondiente a decide-part-chiclana-1 ha realizado un trabajo organizado sobre los módulos de votación y cabina. Como resultado se han creado nuevos tipos de votaciones (binarias, de puntuación, por preferencia, de imágenes) y funcionalidades interesantes como una fecha automática de fin de votación, envío de emails tras realizar un voto, listado de votaciones abiertas al usuario (interfaz), lectura de votaciones a partir de archivo y guardado de votaciones en archivos de textos. Estas funcionalidades han sido debidamente integradas con las de otros subgrupos, que trabajaron en módulos interrelacionados como postprocesado, visualización, censo y autenticación.

### 4. Descripción del sistema <a name="4"></a>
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
Con decide-part-chiclana-1 hemos llevado a cabo una evolución del proyecto Decide descrito anteriormente. Los cambios han sido realizados en los módulos de Votación y Cabina de votación, desarrollando las siguientes funcionalidades:  
1. **Votaciones para preguntas de “Sí” o “No”.** Mediante un menú desplegable en el panel de administración de las preguntas, es posible seleccionar este tipo de preguntas, de modo que se inserten automáticamente las opciones de “Sí” y “No”, y lo único que haya que rellenar sea la pregunta. Esta funcionalidad también controla que, en el caso de que se añadan otras opciones diferentes a “Sí” o “No”, éstas no se guarden.  
2. **Guardado de votación en un archivo del sistema.** Una vez que se ha hecho el recuento de una votación, es posible generar un archivo que se guardará en el servidor con los datos de ésta desde el panel de administración de las votaciones. Además, en la vista de cada votación se ha añadido la posibilidad de que abra este fichero en una ventana nueva del navegador y así poder descargarla.  
3. **Listado de votaciones.** Una nueva vista con enlace 'booth/' en la que un usuario que ha iniciado sesión puede ver las votaciones abiertas en las que tiene permitido votar. Si no ha iniciado sesión se le redirigirá a una ventana de inicio de sesión.
4. **Envio confirmacón voto.** El usuario recibirá un email confirmando que su voto ha sido registrado correctamente a la dirección de correo electrónico establecido es su cuenta
5. **Generación de una votación a partir de un archivo.** El administrador podrá subir un archivo de texto con la información necesaria para generar una votación de forma automática. 
6. **Votación de tipo imagen.** Se podrá generar un pregunta en la que las opciones sean imágenes, estas imágenes no se almacenan localmente así que tienen que ser proporcionadas a partir de URIs.
7. **Votación por preferencia.** Esta nueva votación permite crear una pregunta a la cual le introduciremos sus posibles opciones y cuando guardemos la pregunta se crearán automáticamente todas las posibles ordenaciones de las opciones introducidas, para que así el usuario pueda elegir la que encaja con su mayor preferencia.
8. **Votación por puntuación.** Este tipo de votación permite crear rápidamente votaciones en las que la pregunta tiene como posibles opciones los valores entre 0 y 10. Estas opciones son creadas automáticamente cuando se crea la pregunta.
9. **Programación de inicio y fin automático de votación.** Se establecen dos campos nuevos a la clase votación para programar la fecha de inicio y de fin. Periódicamente estos campos serán comprobados cada minuto por el crontab, si la fecha de programación es igual o menor que la actual, modificará la fecha inicio o fin de la votacion. 
10. **Creacion de Crontab.** Para que el crontab funcione correctamente, antes de runear el servidor se debe realizar el siguiente comando: 
**./manage.py crontab add**; de esta manera se crea la tarea automatizada.
### 5. Visión global del proceso de desarrollo <a name="5"></a>
Para desarrollar el proyecto, a nivel interno del subequipo de decide-part-chiclana-1, lo primero que hicimos fue repartir las 6 primeras funcionalidades de manera aleatoria con la herramienta de sorteos online https://echaloasuerte.com/. Tomamos esta decisión porque ningún miembro tenía especial interés en hacer una funcionalidad concreta, ya que ninguno teníamos demasiados conocimientos sobre Django e íbamos un poco a ciegas. Además, nos ahorraba posibles disputas. Las siguientes funcionalidades se las autoasignaba cada uno a medida que se iban ocurriendo.  

Una vez que cada miembro tenía claro cuál era su parte a desarrollar, se ha trabajado de manera colaborativa, de modo que hemos intercambiado ideas y conocimientos para facilitar el trabajo de los demás, y, en caso de que algún miembro tuviera problemas con su parte, ser ayudado por el resto para seguir avanzando hacia el objetivo común.  

Para trabajar de manera conjunta, hemos usado las siguientes herramientas:
* **WhatsApp:** Mediante un grupo formado por todos los integrantes del equipo, se he llevado a cabo el seguimiento y control del proyecto.  
* **Discord:** A través de un servidor de esta herramienta, hemos realizado una serie de llamadas para solucionar las incidencias que nos han surgido durante el desarrollo del proyecto, consultar dudas al resto del equipo o intercambiar cualquier información relacionada con el proyecto.  

A nivel general de decide-part-chiclana, nos hemos comunicado de igual manera a través de otro grupo de WhatsApp, con algunos representantes de cada subequipo, para propuestas y consultas breves y seguimiento y control general del proyecto y del mismo servidor de Discord para reuniones en las que podían participar todos los integrantes. Así hemos evitado conflictos o desacuerdos debidos a problemas de comunicación.  

La decisión de no estar todos presentes en el grupo general de Whatsapp fue tomada para reducir el volumen de mensajes y así evitar divagar. Los representantes de cada grupo hacían de enlace entre cada parte. Los representantes de decide-part-chiclana-1 han sido Juan García Oliva y Alberto Benítez Morales, elegidos por iniciativa propia y respaldados por los demás miembros.  

Además de emplear las herramientas hasta ahora nombradas, también hemos trabajado con:
* **GitHub Actions:** Para la integración continua (ver sección Gestión de la construcción e integración continua).
* **Codacy:** Para la gestión de la calidad. 
* **Docker:** Para el despliegue de contenedores.
* **Vagrant:** Para el despliegue en máquina virtuales.

Para terminar, exponemos un ejemplo de un cambio propuesto para el sistema y cómo hemos abordado todo el ciclo hasta tener ese cambio en producción:

El cambio en cuestión es el de la creación de Votaciones para preguntas de “Sí” o “No”.

1. Lo primero es asignar esta tarea a un miembro del equipo, y para ello se echa a suertes como se explicó anteriormente o se autoasigna si no es una de las funcionalidades pensadas inicialmente.
2. Una vez que está asignada a un miembro, se crea una issue en el tablero de GitHub de github de nuestro grupo (decide-part-chiclana-1), la persona a la que está asignada, y, opcionalmente, una descripción de dicha tarea.
3. A continuación, se desarrolla dicha tarea y pasa a la parte de “In progress”.
4. Una vez desarrollada esta tarea, se realiza un commit con el formato acordado (ver sección “Gestión del código fuente”).
5. Después, se hace push a la rama correspondiente (la del miembro que ha desarrollado la funcionalidad) y se pasa esta issue a “Done”.
6. A continuación, se hace una pull request a la rama de “decide-part-chiclana-1” que puede aceptar tanto el autor de dicha pull request como cualquier otro miembro del equipo si así lo solicita el primero.
7. Por último, una vez que hay varias issues en “Done”, se hace una pull request a la rama “master”, que de igual manera que en paso anterior, la puede aceptar tanto un miembro de decide-part-chiclana-1 como cualquier otro de decide-part-chiclana-2 o decide-part-chiclana-3 si así se solicita.



### 6. Entorno de desarrollo <a name="6"></a>
El desarrollo del proyecto se ha realizado en un  entorno virtual "Pyenv", método que han usado todos los miembros del equipo. Para la creación del espacio virtual se debe ejecutar la siguiente linea en consola:

    Python3 -m venv nombreEntorno

Una vez ya se ha creado el entorno se activa de la sigueinte forma:

    source nombreEntorno/bin/activate

Una vez hecho esto ya tenemos el entorno listo.
Tras este primer paso se realiza la instalación de los requisitos del proyecto.Las versiones usadas han sido las marcadas en el fichero requirements.txt, que son las siguientes:
* Django 2.0
* pycryptodome 3.6.6
* djangorestframework 3.7.7
* django-cors-headers 2.1.0
* requests 2.18.4
* django-filter 1.1.0
* psycopg2 2.8.4
* django-rest-swagger 2.2.0
* coverage 4.5.2
* django-nose 1.4.6
* jsonnet 0.12.1
* selenium
* social-auth-app-django
* django-import-export 2.0
* tablib 3.1
* django-allauth
* django-crontab

Para la preparación del entorno debemos usar el archivo requirements,txt con el sigueinte comando:

    pip install -r requirements.txt

Una vez hecho todo esto el entorno esta listo para trabajar.

### 7. Ejercicio de propuesta de cambio <a name="7"></a>
1. **Copia de seguridad.** Se recopilarán todas las votaciones en un archivo de tipo jsony con una función se generará un clave de encriptación segura a partir de una frase conocida, los datos encriptados se guardarán en un servicio de almacenamiento de datos. Adicionalmente se podrá añadir una segunda función que comprimirá los datos con opciones y generará un hash para comprobar la integridad de los datos.

### 8. Conclusiones y trabajo futuro <a name="8"></a>
A modo de conclusión, podemos destacar el inmenso aprendizaje adquirido a la hora de afrontar no solo un sistema heredado, como el que se nos presenta, sino también la facilidad del trabajo en equipo en este tipo de entornos gracias a la disponibilidad de útiles herramientas que nos permiten mantener una ágil comunicación, una integración continua cómoda y eficiente así como diversas formas de despligue de la aplicación.

Nuestra propuesta de cambio para años futuros consiste en un nuevo tipo de votación que no hemos podido abordar debido a la falta de tiempo, en gran medida a causa del adelanto de la evaluación de enero a diciembre. Este nuevo tipo de votación recibe el nombre de **votación libre** y consiste en la creación de una votación en la que los distintos usuarios pueden participar activamente incorporando nuevas posibilidades.

Por ejemplo, en una votación cuya pregunta fuera **¿Cuál es tu mascota favorita?**, inicialmente podríamos ofrecer tres opciones: perro, gato o hámster. En este nuevo tipo de votación tendríamos una cuarta opción, en la que el usuario podría añadir una nueva opción (ejemplo: conejo), de tal forma que al siguiente usuario que participara en la votación le aparecerían las cuatro alternativas descritas, además de la posibilidad de añadir una nueva.

Estas votaciones fomentarían en gran medida la participación, la innovación y la creatividad de los usuarios, además de ofrecer datos de lo más interesantes. Sin embargo, plantea algunas dificultades que complican su implementación:
* Los usuarios podrían escribir cualquier cadena de texto, por lo que habría que llevar un control de términos no permitidos o válidos.
* El esquema actual de decide implica que una misma pregunta pueda ser usada por varias votaciones. Pero este tipo de votación requiere que cada pregunta sea utilizada por una única votación para no ensuciar el registro de opciones. Habría que plantear un nuevo esquema.

Sin embargo, todas estas complicaciones no crean más que un mundo de ingeniosas ideas y posibilidades que esperamos puedan ser navegadas en un futuro próximo de esta asignatura.
