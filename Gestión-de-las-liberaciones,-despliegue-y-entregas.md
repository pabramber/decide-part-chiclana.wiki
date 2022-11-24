Para el despliegue de nuestro proyecto se usará la herramienta render, la cual es una empresa que ofrece "Plataformas como servicios" y nos permite despreocuparnos de tareas de mantenimiento de infraestructura (por ejemplo de aprovisionamiento y administración de servidores) de las soluciones que ofrecen "Infraestructura como Servicio".

### Pasos para el despliegue
El despliegue de nuestro proyecto en render se realizará en la rama deploy, para así separar de la rama master, que se centrará en integrar, de forma continua, todos los cambios de los distintos módulos, y una vez que se hayan mezclados, se mergea con deploy. Además, en la rama deploy se llevará despliegue continuo, es decir, una vez preparada la versión para entrar en producción, bastará con mergear con deploy para que ya esté desplegada, sin necesidad de hacerlo manualmente.

Lo primero que hay 