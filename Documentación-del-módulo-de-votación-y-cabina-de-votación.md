# decide-part-chiclana-1
* Grupo 3
* Curso escolar: 2022/2023
* Asignatura: Evolución y gestión de la configuración
## Miembros del equipo

| Miembro | Implicación |
| ------------- | ------------- |
| [Benítez Morales, Alberto](https://github.com/albertobemo7) | N/A |
| [Casamitjana Benítez, Juan José](https://github.com/JuanJoCasamitjana) | N/A |
| [García Oliva, Juan ](https://github.com/juangarcia16) | N/A |
| [Gavira Serrano, David](https://github.com/davidg43) | N/A |
| [Salazar Caballero, Alberto](https://github.com/albertsalazar) | N/A |
| [Toro Valle, Daniel](https://github.com/dantorval-us) | N/A |

## Enlaces de interés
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
[Benítez Morales, Alberto](https://github.com/albertobemo7) | HH | XX | YY | ZZ | II | _Descripción breve_
[Casamitjana Benítez, Juan José](https://github.com/JuanJoCasamitjana) | HH | XX | YY | ZZ | II | _Descripción breve_
[García Oliva, Juan ](https://github.com/juangarcia16) | HH | XX | YY | ZZ | II | _Descripción breve_ 
[Gavira Serrano, David](https://github.com/davidg43) | HH | XX | YY | ZZ | II | _Descripción breve_
[Salazar Caballero, Alberto](https://github.com/albertsalazar) | HH | XX | YY | ZZ | II | _Descripción breve_
[Toro Valle, Daniel](https://github.com/dantorval-us) | HH | XX | YY | ZZ | II | _Descripción breve_
**TOTAL** | tHH  | tXX | tYY | tZZ | tII |

### 2. Integración con otros equipos <a name="2"></a>
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración: 
* [decide-part-chiclana-2](https://github.com/pabramber/decide-part-chiclana): _breve descripción de la integración_ 
* [decide-part-chiclana-3](https://github.com/pabramber/decide-part-chiclana): _breve descripción de la integración_ 

### 3. Resumen ejecutivo <a name="3"></a>
El subgrupo correspondiente a decide-part-chiclana-1 ha realizado un trabajo organizado sobre los módulos de votación y cabina. Como resultado se han creado nuevos tipos de votaciones (binarias, de puntuación, por preferencia, de múltiples preguntas) y funcionalidades interesantes como una fecha automática de fin de votación, envío de emails tras realizar un voto, listado de votaciones abiertas al usuario... Estas funcionalidades han sido debidamente integradas con las de otros subgrupos, que trabajaron en módulos interrelacionados como postprocesado, visualización y censo.


### 4. Descripción del sistema <a name="4"></a>


### 5. Visión global del proceso de desarrollo <a name="5"></a>


### 6. Entorno de desarrollo <a name="6"></a>


### 7. Ejercicio de propuesta de cambio <a name="7"></a>


### 8. Conclusiones y trabajo futuro <a name="8"></a>
A modo de conclusión, podemos destacar el inmenso aprendizaje adquirido a la hora de afrontar no solo un sistema heredado, como el que se nos presenta, sino también la facilidad del trabajo en equipo en este tipo de entornos gracias a la disponibilidad de útiles herramientas que nos permiten mantener una ágil comunicación, una integración continua cómoda y eficiente así como diversas formas de despligue de la aplicación.

Nuestra propuesta de cambio para años futuros consiste en un nuevo tipo de votación que no hemos podido abordar debido a la falta de tiempo, en gran medida a causa del adelanto de la evaluación de enero a diciembre. Este nuevo tipo de votación recibe el nombre de **votación libre** y consiste en la creación de una votación en la que los distintos usuarios pueden participar activamente incorporando nuevas posibilidades.

Por ejemplo, en una votación cuya pregunta fuera **¿Cuál es tu mascota favorita?**, inicialmente podríamos ofrecer tres opciones: perro, gato o hámster. En este nuevo tipo de votación tendríamos una cuarta opción, en la que el usuario podría añadir una nueva opción (ejemplo: conejo), de tal forma que al siguiente usuario que participara en la votación le aparecerían las cuatro alternativas descritas, además de la posibilidad de añadir una nueva.

Estas votaciones fomentarían en gran medida la participación, la innovación y la creatividad de los usuarios, además de ofrecer datos de lo más interesantes. Sin embargo, plantea algunas dificultades que complican su implementación:
* Los usuarios podrían escribir cualquier cadena de texto, por lo que habría que llevar un control de términos no permitidos o válidos.
* El esquema actual de decide implica que una misma pregunta pueda ser usada por varias votaciones. Pero este tipo de votación requiere que cada pregunta sea utilizada por una única votación para no ensuciar el registro de opciones. Habría que plantear un nuevo esquema.

Sin embargo, todas estas complicaciones no crean más que un mundo de ingeniosas ideas y posibilidades que esperamos puedan ser navegadas en un futuro próximo de esta asignatura.
