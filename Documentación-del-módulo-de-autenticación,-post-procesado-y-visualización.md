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
| Gallardo Roco, Raúl       | -           | 20            | 413          | -     | -      | -          |
| Gómez Arias, Nuria        | -           | 19            | 344          | -     | -      | -          |
| Ortiz Guerra, Juan Antonio| -           | 27            | 419          | -     | -      | -          |
| Páez Páez, Jesús          | -           | 21            | 364          | -     | -      | -          |
| Piñero Calera, Borja      | -           | 33            | 969          | -     | -      | -          |
| Ramos Berciano, Pablo     | -           | 31            | 389          | -     | -      | -          |

### 2.1.- Evidencias de los indicadores
A continuación se muestran enlaces de las evidencias de estos indicadores o la forma de la que se han calculado.

#### 2.1.1.- Cálculo de LoC
Para obtener el número exacto de LoC se ha ejecutado el comando git fame, el cual muestra una lista que sigue el siguiente formato:

<p>Active files: AA</p>
<p>Active lines: BB</p>
Se muestra a continucación una tabla con el nombre de cada usuario y el número de líneas de codigo, de commits y de ficheros modificados; así como una distribución en tanto por cien de los mismos.

## Integración con otros equipos<a name="id3">
</a>Texto del segundo apartado
## Descripción del sistema<a name="id4">
</a>Texto del segundo apartado
## Visión global del proceso de desarrollo<a name="id5">
</a>Texto del segundo apartado
## Entorno de desarrollo<a name="id6">
</a>Todos los miembros de decide-part-chihclana-2 han usado el mismo entorno de desarrllo con algunas variaciones. Cuatros de los integrante tiene como sistema operativo Ubuntu 20.04 instalado en una partición aparte de su ordenador. Otro miembro usa Ubuntu desde un disco duro externo y el último miembro usa WSL, una máquina virtual que emula Ubuntu sobre un sistema Windows 11. Todos los integrantes tiene instalado Git en sus dispositivos con el fin de poder trabajar en conjunto. El IDE usado por todos los miembros ha sido Visual Studio Code.
Para disponer de un entorno de desarrollo desde cero hay que realizar los siguientes pasos:
* Tener un sistema operativo Ubuntu, a ser posible en su versión 20.04 e instalado en el disco duro de nuestro ordenador
* Tener git instalado y habernos clonado el repositorio
* Disponer de un editor de código, en nuestro caso Visual Studio Code
* Tener instalado python y disponer de un entorno virtual creado
* Cargar el entorno virtual de python para usarlo en el desarrollo
* Instalar todos los requisitos del sistema mediante pip y el fichero requirements.txt
* Crear la base de datos postgres y el usuario gestor de la base de datos
* Configurar el local_settings de nuestro proyecto clonado con los datos de la base de datos creada
* Aplicar las migraciones
* Ejecutar el proyecto

Las herramientas usadas han sido:
* Ubuntu 20.04: como sistema operativo
* WSL: como tecnología de virtualización de Ubuntu
* Git: como gestor del código
* GitHub: como gestor del código en remoto
* GitHub Actions: como herramienta para la integración continua
* Coverage: como herramienta de análisis de covertura de tests
* Codacy: como herramienta de inspección de código
* Visual Studio Code: como IDE
* Pip: como gestor de paquetes Python
* Postgres: como base de datos
* Locust: como entorno de desarrollo de tests de carga
* Selenium: como entorno de desarrollo de tests de vistas
* Selenium IDE: como extensión para grabar los pasos de los tests de vistas
* Docker: como herramienta de despligue en contenedores
* Vagrant: como gestor de máquinas virtuales para desplegar el proyecto
* Ansible: como aprovisionador de software para las máquinas virtuales que despliegan el proyecto

## Gestión de incidencias<a name="id7">
</a>Texto del segundo apartado
## Gestión del código fuente<a name="id8">
</a>Texto del segundo apartado
## Gestión de la construcción e integración continua<a name="id9">
</a>Texto del segundo apartado
## Gestión de liberaciones, despliegue y entregas<a name="id10">
</a>Texto del segundo apartado
## Ejercicio de propuesta de cambio<a name="id11">
</a>Texto del segundo apartado
## Conclusiones y trabajo futuro<a name="id12">
</a>Texto del segundo apartado


