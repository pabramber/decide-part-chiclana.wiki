## Índice
[1. Gestión de dependencias](#1)  
[2. Empaquetado](#2)  
[3. Versionado](#3)   
[4. Proceso de integración utilizado](#4)  
[5. Herramientas utilizadas](#5)  
[6. Indicadores de calidad](#6)

Para garantizar la adecuada gestión de las dependencias del [proyecto Decide](https://github.com/pabramber/decide-part-chiclana) y evitar problemas en el empaquetamiento del software que se entrega, se deben seguir las recomendaciones que se incluyen en los siguientes apartados.

### 1. Gestión de dependencias <a name="1"></a>

La **gestión de las dependencias** y sus **versiones** es una de las problemáticas de la entrega del código fuente.

Por este motivo, se hace necesario recoger las pautas a seguir para obtener y mantener los entregables de código fuente de las diferentes iteraciones funcionales que se van a realizar a lo largo de este proyecto.

Se identifican dos tipos de dependencias, las propias del proyecto y las externas por uso de librerías externas.

**requirements.txt**  
Como medida principal, las dependencias del proyecto se describirán en el fichero requirements.txt.
Por ejemplo para el módulo Census hecho por el subgrupo decide-part-chiclana-3, se ha tenido que hacer uso de las librerías django-import-export (2.0), tablib (0.14.0) y openpyxl (3.0.10).

**Librerías externas**
Hemos hecho uso de librerías de CSS para diferentes módulos, estos CSS se encuentran dentro de la carpeta static de cada módulo.
   
Para poder incluir dependencias en el requirements.txt e incluir CSS en la aplicación, se ha debido seguir una gestión de incidencias para ello.
Tal y como se indica en la parte de [Gestión de incidencias](https://github.com/pabramber/decide-part-chiclana/wiki/Gesti%C3%B3n-de-incidencias).

### 2. Empaquetado <a name="2"></a>
A través del workflow release creamos directamente las entregas y el empaquetado.
### 3. Versionado <a name="3"></a>
`X.Y.Z`:
* X: versiones mayores con cambios significativos
* Y: versiones menores con cambios pequeños
* Z: correciones de errores

### 4. Proceso de integración utilizado <a name="4"></a>

**Uso de ramas**  
La descripción de las ramas del sistema se detalla [aquí](https://github.com/pabramber/decide-part-chiclana/wiki/Gesti%C3%B3n-del-c%C3%B3digo).

**Merge de ramas**  
Cada  miembro tendrá su rama personal y se harán pull-requests sobre la rama principal del módulo que tenga asignado.

Ejemplo:

* decide-part-chiclana/tree/decide-part-chiclana-3: decide-part-chiclana-3 es la rama principal de un módulo
* decide-part-chiclana/tree/fragargar15: fragargar15 es una rama del proyecto decide-part-chiclana

La rama de cada miembro solicitará mediante pull-request su integración hacia la rama principal de su módulo, en este caso, decide-part-chiclana-3 correspondiente al módulo de Censo.

**Feat y Fix**  
Durante la semana, se permitirá desarrollo de nuevas funcionalidades (feat) y arreglo de errores (fix) de las ramas de los submódulos. Éstas se harán según lo descrito en la [Gestión del Código](https://github.com/pabramber/decide-part-chiclana/wiki/Gesti%C3%B3n-del-c%C3%B3digo), creando nuevas ramas a partir de la principal del submódulo y generando los correspondientes pull-requests de cada rama.

### 5. Herramientas utilizadas <a name="5"></a>
## Codacy

Con [codacy](https://app.codacy.com/gh/pabramber/decide-part-chiclana/dashboard?branch=master), el grupo se asegurará de que la calidad del código de cada push se encuentre dentro del marco de aceptación que ha decidido y especificado en este [documento](https://github.com/pabramber/decide-part-chiclana/wiki/Gesti%C3%B3n-de-la-construcci%C3%B3n-e-integraci%C3%B3n-continua).



En el **README.md** hemos incorporado los badges que provee codacy para reflejar el nivel de calidad del código generado.

![image](https://user-images.githubusercontent.com/80700847/203788878-397aa7ac-ad4c-4ee3-b9ce-268b2ada20df.png)

## Github Actions
Con Github Actions nos aseguramos que cada vez que se realiza push a la rama master el código pasa los test y migraciones necesarias para que el código que se integra de la forma correcta. Para ello configuramos un archivo llamado django.yml, encargado de instalar todas las dependencias y requerimientos que necesarios para el correcto funcionamiento de la aplicación, además de ejecutar los test y asegurarse que todos funcionan de forma correcta.

Además, con le archivo realease.yml llevamos a cabo el lanzamiento de las versiones.
## Render
Es una plataforma encargada de realizar los despliegue.

El milestone 3 del proyecto decide del subgrupo decide-part-chiclana, está desplegado [aquí](https://decide-part-chiclana.onrender.com).

### 6. Indicadores de calidad <a name="6"></a>
* **Variables no utilizadas:**
Las variables no utilizadas deben ser eliminadas del código fuente.

* **Imports no utilizadas:**
Las importaciones no utilizadas deben ser eliminadas del código fuente.

* **Métodos no utilizados:**
Los métodos no utilizados deben ser eliminados del código fuente.

* **Líneas demasiado largas (<80):**
Las líneas con una longitud mayor a 79 caracteres deben ser acortadas para estar dentro de este intervalo.

* **hardcoded-default password:**
Las contraseñas por defecto escritas en el código fuente deben ser eliminadas.

* **Añadir espacio al block-comment (#_):**
Añadir un espacio en blanco entre la almohadilla # y la primera letra del comentario.

* **Hacer pruebas de nuevas funcionalidades:**
Los nuevos incrementos funcionales deben tener al menos una prueba creada para obtener una buena cobertura de tests.