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

**librerías externas**
"Añadir"
### 2. Empaquetado <a name="2"></a>
### 3. Versionado <a name="3"></a>
**X-BUILD.**
* X: Número del mileston.

### 4. Proceso de integración utilizado <a name="4"></a>

**Uso de ramas**  
La descripción de las ramas del sistema se detalla [aquí](https://github.com/pabramber/decide-part-chiclana/wiki/Gesti%C3%B3n-del-c%C3%B3digo).

**Merge de ramas**  
Cada  miembro tendrá su rama personal y se harán pull-requests sobre la rama principal del módulo que tenga asignado.

Ejemplo:

* decide-part-chiclana/tree/decide-part-chiclana-3: decide-part-chiclana-3 es la rama principal de un módulo
* decide-part-chiclana/tree/fragargar15: fragargar15 es una rama del proyecto decide-part-chiclana

La rama de cada miembro solicitará mediante pull-request su integración hacia la rama principal de su módulo, en este caso, decide-part-chiclana-3 correspondiente al módulo de Censo.
### 5. Herramientas utilizadas <a name="5"></a>
### 6. Indicadores de calidad <a name="6"></a>