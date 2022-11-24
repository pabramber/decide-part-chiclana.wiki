Para el despliegue de nuestro proyecto se usará la herramienta render, la cual es una empresa que ofrece "Plataformas como servicios" y nos permite despreocuparnos de tareas de mantenimiento de infraestructura (por ejemplo de aprovisionamiento y administración de servidores) de las soluciones que ofrecen "Infraestructura como Servicio".

### Pasos para el despliegue
El despliegue de nuestro proyecto en render se realizará en la rama deploy, para así separar de la rama master, que se centrará en integrar, de forma continua, todos los cambios de los distintos módulos, y una vez que se hayan mezclados, se mergea con deploy. Además, en la rama deploy se llevará despliegue continuo, es decir, una vez preparada la versión para entrar en producción, bastará con mergear con deploy para que ya esté desplegada, sin necesidad de hacerlo manualmente.

Lo primero que hay que hacer será configurar nuestro settings.py, para ello, en caso de no estar ya, importamos os, que nos servirá para las variables que definamos en render.com

![imagen](https://user-images.githubusercontent.com/99967600/203758299-aba4bad7-4250-4224-a34e-e7882485a82e.png)

La primera variable que tenemos que modificar será `SECRET_KEY` pues no la queremos almacenar en el código en la puesta de producción, de forma que lo haremos con una variable en render (el parámetro default no es necesario ni conveniente).

![imagen](https://user-images.githubusercontent.com/99967600/203758794-80d2478f-48e8-48e5-aafc-911b77c42341.png)

Por otro lado, como ya está puesto en producción, tampoco debería devolver logs de debug en caso de que devuelva errores del tipo 500, por lo tanto, deberemos modificar la variable DEBUG. Para ello, en lugar de poner simplemente `DEBUG = 'False'`, lo realizaremos de la siguiente forma:

![imagen](https://user-images.githubusercontent.com/99967600/203759634-d72ec7a0-2a88-4f55-921c-a23cdbc8164e.png)

Es decir, en caso de que `'RENDER'` esté en las variables de entorno, estará en producción y por lo tanto valdrá `False`, mientras que si no está, será debido a que estamos en el entorno de desarrollo y queremos que nos muestre mensajes de log.

Por otra parte, tenemos que permitir el procesamiento de las peticiones de usuarios, por lo que hay que añadirlos a la variable de `ALLOWED_HOSTS`, lo cual, gracias a render, lo va añadiendo de forma automática de la siguiente forma:

![imagen](https://user-images.githubusercontent.com/99967600/203760515-203a9b86-f586-44af-90ce-5237cd8fa546.png)

Para la gestión de la base de datos, incluiremos una nueva dependencia al proyecto, `dj-database-url`, la cual, para que funcione con Django 2.0, debe de ser, como máximo, la versión 0.5.0, pues en la 1.0 es incompatible. Por tanto, una vez añadido a requirements.txt la línea `dj-database-url==0.5.0`, podemos configurar la parte de base de datos en nuestro settings.py. Lo primero antes de nada, importar dicha dependencia:

![imagen](https://user-images.githubusercontent.com/99967600/203761765-3b10c221-8842-4ed7-a241-d71dbd271fae.png)

Y configuramos la base de datos de la siguiente forma, según la documentacion de este paquete:

![imagen](https://user-images.githubusercontent.com/99967600/203761965-d54f9be3-2b3b-4ad6-9fa6-5f003b3fe8fe.png)

Nótese que la única modificación será modificar mysite por decide.

Ahora veremos para proporcionar los archivos estáticos, como el css. Para ello, usaremos otra dependencia, `whitenoise`, la cual basta con usar la última versión disponible, por lo que podemos añadir a requirements.txt únicamente `whitenoise`. Para que nos proporcione sus funcionalidades, hay que añadirlo a la variable `MIDDLEWARE`:

![imagen](https://user-images.githubusercontent.com/99967600/203762952-25d52e68-0168-41d7-bf47-f12eb2e5ced7.png)

Por último respecto a este paso, deberemos especificar la url, la ruta y el almacenamientos de dichos archivos:

![imagen](https://user-images.githubusercontent.com/99967600/203763173-50bbdb4c-fc77-4717-8516-49fa00031bdd.png)

Otros cambios relevantes para que funcione la puesta en marcha es modificar la variable `BASEURL` por la url que tendrá nuestra aplicación, que será 'https://decide-part-chiclana.onrender.com'. Nótese que lo único que cambia entre aplicaciones render es la primera parte, decide-part-chiclana, que será el nombre que le demos en render.com. Por las herramientas que nos da render, podríamos añadir más dominios, pero no es nuestro caso (pues deberíamos tener en nuestra propiedad el dominio DNS como tal).

El último cambio es añadir las APIS, que podemos copiar de cualquier otro local_settings que hay en el proyecto, cambiando las urls para que apunten a `BASEURL`.

![imagen](https://user-images.githubusercontent.com/99967600/203765031-56bb0c14-8c24-4ec0-950c-366d9eb57636.png)

Por último, para especificar la versión de python añadimos `PYTHON_VERSION = '3.7.10'`.

Con esto, ya habríamos configurado settings.py. Lo siguiente, será crear un build script:

![imagen](https://user-images.githubusercontent.com/99967600/203765751-b41e42c3-8234-4327-aaf8-f6eb93e66fc1.png)

Nótese que, estamos referenciando ../requirements.txt, esto es debido a que, posteriormente, cuando creemos el proyecto como tal en render.com, especificaremos que la carpeta que contiene el proyecto (no repositorio) es decide/, por lo que debemos referenciar a la carpeta padre, que es donde realmente está requirements.txt. IMPORTANTE, render.com no permite crear ningún tipo de conexión ssh con el plan gratuito, por lo que, en la primera ejecución deberemos añadir a este script la siguiente linea:

`echo "from django.contrib.auth import get_user_model; User = get_user_model(); User.objects.create_superuser('admin', 'admin@decide.com', '12complexpassword34')" | python manage.py shell`

Esto ejecuta la creación de un administrator, de forma que una vez ejecutado, ya estará almacenado en la base de datos y debemos eliminar dicha línea.

Para asegurarnos de que el script es ejecutable realizamos:

![imagen](https://user-images.githubusercontent.com/99967600/203767155-78dabe8f-9afe-482b-8d96-a5db6ee2ab19.png)

Por otro lado, para ejecutar la aplicación se usará, y deberemos añadir a requirements.txt, `gunicorn`. Con estos cambios ya podríamos hacer commit y pushear a remoto (en la rama deploy).

Primero nos autenticamos en render.com o nos creamos una cuenta. La página principal resultante es de la forma:

![imagen](https://user-images.githubusercontent.com/99967600/203772137-cfcc74eb-6fa6-4c18-a7f1-4104c4fe1b52.png)

Ahora debemos crear la base de datos PostgreSQL con el botón New PostgreSQL, e introducimos los datos que se nos muestra:

![imagen](https://user-images.githubusercontent.com/99967600/203773200-eb5a05d6-42d3-4c35-ab50-72feb175ffde.png)

Una vez creado, debemos copiar la siguiente variable, ya que se la introduciremos al entorno en nuestro proyecto:

![imagen](https://user-images.githubusercontent.com/99967600/203773645-a1b1089a-77d4-4eff-96b1-c32dd83bd35b.png)

A continuación le damos al botón New+ -> Web Service. Aquí, en caso de que no tengamos un link a nuestra cuenta de github, nos lo pedirá, pues en este paso se debe de especificar el repositorio:

![imagen](https://user-images.githubusercontent.com/99967600/203774163-59caa993-f59c-4c89-b07d-8222774f41b7.png)

Una vez seleccionado, nos lleva a la página para completar el Web Service:

![imagen](https://user-images.githubusercontent.com/99967600/203774518-eaeedad7-b839-427d-8eb4-f8041153a04c.png)
![imagen](https://user-images.githubusercontent.com/99967600/203774629-67bdcf25-5230-4431-ab6f-95a95208083f.png)
![imagen](https://user-images.githubusercontent.com/99967600/203793530-23977785-f9eb-4e7d-bcf0-0225dc8c0029.png)

Nota: --timeout 300 es necesario debido a que hacer el recuento toma considerablemente bastante tiempo.

Al final de esta página vienen los ajustes avanzados, donde tendremos que especificar las variables que se usarán en el settings.py:

![imagen](https://user-images.githubusercontent.com/99967600/203775456-f24b48bc-fbf4-49e0-9fb4-bfb4402cc1a3.png)

Para la `SECRET_KEY` basta con darle a generar. También dejaremos que que se despliegue automáticamente si detecta un push a la rama deploy:

![imagen](https://user-images.githubusercontent.com/99967600/203775702-a39c3dfb-fe0d-4348-afb7-414431fdd0a8.png)

Le damos a crear y nos muestra los logs desplegándose. Si todo ha salido bien, el resultado final es:

![imagen](https://user-images.githubusercontent.com/99967600/203781585-850006c9-2407-4841-acfd-b26e372ebb98.png)

A continuación, como ya se ha dicho anteriormente, eliminamos la linea que crea el administrador del build.sh, que, al haciendo push esta vez a deploy, se desplega de forma automática sin tener que hacer nada más.

### Proceso definido de entregas e identificación de las mismas
Cada una de las entregas se corresponde con una versión estable del proyecto, como se ha comentado en el apartado Gestión del código fuente estas versiones estables se almacenarán en la rama master. Una vez se haya conseguido estabilizar, se realizará un merge a deploy para que entre a producción automáticamente con el despliegue continuo.

Con respecto al versionado, otro elemento común a todos los equipos que conforman decide-part-chiclana, se realizará siguiendo la nomenclatura:

`X.Y.Z`:
* X: versiones mayores con cambios significativos
* Y: versiones menores con cambios pequeños
* Z: correciones de errores