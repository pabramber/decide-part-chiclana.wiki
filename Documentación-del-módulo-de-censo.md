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
García de la Vega García, Francisco | HH | XX | YY | ZZ | II | Exportación de todos los censos a un excel.
[Marín Saltó, Roger](https://github.com/RogerMarin8) | HH | XX | YY | ZZ | II | Filtrado de censos por sus diferentes parámetros.
[López Diaz, Sergio](https://github.com/serlopdia) | 30 | 10 | 266 | 4 | 0 | Implementación de censos a partir de archivos excel.
[Vega Rodríguez, Álvaro](https://github.com/alvvegrod) | HH | XX | YY | ZZ | II | Frontend de la vista Censo y creación de censo.
Vidal Tevar, Gabriel | HH | XX | YY | ZZ | II | Importación de LDAP.
Ortiz Pagador, Alejandro | HH | XX | YY | ZZ | II | Reutilización de censos para diferentes votaciones. (ABANDONÓ)
**TOTAL** | tHH  | tXX | tYY | tZZ | tII |

* ### Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:
* [decide-part-chiclana-1](https://github.com/pabramber/decide-part-chiclana): módulo de votación y cabina de votación
* [decide-part-chiclana-2](https://github.com/pabramber/decide-part-chiclana): autenticación, post procesado y visualización

### 2. Descripción del sistema <a name="2"></a>
El censo se encarga.....

Cambios realizados en el sistema:
* Frontend de administración de censo
* Grupos en censo para filtrado y agrupar: Se crea una nueva vista donde se ven todos los votantes dentro del censo y además todos los filtros donde se podrán agrupar esos votantes de distintas maneras.
* Importación de censo desde excel
* Exportación de censo

### 3. Visión global del proceso de desarrollo <a name="3"></a>
### 4. Entorno de desarrollo <a name="4"></a>
### 5. Ejercicio de propuesta de cambio <a name="5"></a>
### 6. Conclusiones y trabajo futuro <a name="6"></a>


