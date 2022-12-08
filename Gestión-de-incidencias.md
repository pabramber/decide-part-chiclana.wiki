# Gestión de Incidencias

## Tipos de incidencias
En nuestra organización encontraremos fundamentalmente dos tipos de incidencias:
* **Errores**: son aquellas incidencias en las que se informa de un error que debe ser resuelto
* **De cambio**: en estas se informa de la necesidad de realizar una determinada funcionalidad, cambiar una ya existente, integrar una funcionalidad de un módulo con otra así como la generación de documentación relevante al proyecto.

## Etiquetas
Las etiquetas nos permiten añadir un mayor detalle visual a nuestras incidencias, clasificándolas de una forma sencilla a la par que se ofrece mayor información sobre ellas. Utilizaremos 3 tipos de etiquetas:

* **De estado**: pendiente (si se acaba de registrar pero aun no se ha procedido a resolver), aceptada (si un desarrollador decide resolverla), en trámite (si se está resolviendo), cerrada (si ya ha sido resuelta) y cancelada (si no se ha podido resolver y se ha optado por su abandono).
* **De prioridad**: alta (1 día), normal (3 días) o baja (7 días), siendo el número de días el tiempo que se espera para su resolución.
* **De alcance**: se refiere al módulo o módulos afectados (los módulos son los propios de decide: autenticación, votación, censo...)

# Procedimiento
## Registro de incidencia
- En este proceso un miembro del equipo deberá crear una issue con el formato:
**fix/change: Título** en su cabecera, además de un cuerpo en el que se explique claramente la incidencia.
- Adicionalmente, y si la incidencia se trata de un error, en el cuerpo se explicaría una guía paso a paso para reproducir el error, con objeto de facilitar al desarrollador su futura resolución.
- Además, se deben establecer las primeras etiquetas (alcance y prioridad). Recalcamos la etiqueta de estado _pendiente_, que indica que la incidencia aun no ha sido asignada a ningún desarrollador y se encuentra en espera de su aceptación.

## Resolución de incidencia
- Este proceso es la continuación del anterior y será realizado por otro miembro del equipo diferente al que realizó el registro.
- El primer paso será la auto-asignación de la issue al desarrollador y la adición de la etiqueta **aceptada**. En cuanto el desarrollador comience a tramitar su resolución deberá cambiar el estado de **aceptada** por **en trámite**.
- A continuación, el desarrollador deberá resolver la issue. Pueden ocurrir dos situaciones:
   * Resuelve exitosamente la issue. Entonces debe proceder a sustituir la etiqueda de estado por **terminada** y cerrar la issue.
   * No es capaz de hallar su resolución. Entonces sustituye la etiqueta de estado por **cancelada**, lo que dará posibilidad a otro desarrollador para continuar con el proceso de resolución.

****Nota aclarativa:**** es válido que un mismo desarrollador registre y resuelva una misma incidencia, aunque la gestión de incidencias aboga por la cooperación en la gestión de estas.





