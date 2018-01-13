La gestión del cambio consiste en la coordinación de métodos y protocolos para asegurar un proceso eficiente de tratamiento de cambios en el código fuente, herramientas o metodologías empleadas. Definiendo dichos protocolos es posible resolver de forma organizada cualquier cambio que sea necesario hacer en el proyecto, ya sean mejoras, solución de errores encontrados durante fases de depuración, o sustitución de tecnologías, procesos o metodologías presentes en la versión actual.

# Gestión del cambio
El cambio en los proyectos llevados a cabo por el equipo de integración hace referencia a cualquier alteración de los medios necesarios para que la ejecución final de los sistemas integrados (portal de votaciones, plugins del portal de jornadas) se lleve a cabo. El cambio proviene de varias fuentes:
* Cambio en el código fuente debido a implementación de funcionalidades o sustitución de código existente.
* Cambio en las herramientas de gestión y uso del proyecto, código fuente o mecanismos de integración.
* Arreglo de errores descubiertos durante el proceso de depuración.

La principal herramienta de gestión del cambio son las incidencias de GitHub. Siguiendo un protocolo para la creación y asignación de incidencias, es posible organizar el proceso de implementación del cambio sin afectar al proceso general de evolución del proyecto.

Una vez que un miembro del equipo de desarrollo detecta un cambio necesario en su subsistema, o un error durante la depuración de código, puede adherirse a la guía de presentación y seguir el protocolo para que el equipo al completo tenga conocimiento del cambio, pueda discutirlo, aceptar o rechazarlo, y hacer público a nivel del proyecto general las decisiones tomadas con respecto al cambio.

# Gestión de incidencias
Las incidencias (issues) de GitHub son la herramienta mediante la cual el equipo de desarrollo aplica el protocolo de gestión a cualquier cambio que sea necesario implementar. El uso de incidencias es flexible y se adapta a las necesidades de cada proyecto, por lo cual hemos creado una plantilla de formato para presentar y gestionar incidencias, a fin de que todos los equipos de desarrollo tengan una base común en el ámbito de este proyecto. Como tal, el subproyecto de diseño del portal del sistema de votaciones y el repositorio del equipo de integración se adhieren a estos patrones.

## Formato de presentación de incidencias
Cuando un miembro de cualquier equipo de desarrollo presenta una incidencia, debe adherirse a la siguiente plantilla, desarrollada desde nuestro equipo de integración:

**Título:** título breve, ofreciendo una descripción útil sobre la incidencia.

**Prioridad:** a seleccionar entre distintos valores: urgente, alto, medio, bajo.

**Estado:** tres posibles valores: pendiente, en curso, finalizado. El primero indica que se ha publicado la incidencia, el segundo que se ha asignado a uno o más miembros del equipo para tratarla, y el tercero únicamente debe usarse una vez se haya completado la incidencia y verificado por el equipo de desarrollo.

**Descripción:** cuerpo principal de la incidencia, descripción detallada del cambio a realizar. Puede incluir cualquier información que el miembro del equipo responsable de encontrar y detallar la incidencia crea necesario para explicarla: imágenes, extractos de código, trazas de error, etc.

**Etiquetas:** etiquetas de GitHub para clasificar las incidencias. Las básicas de las que todo equipo debería disponer son:
* _enhancement:_ propuesta de mejora
* _bug:_ fallo encontrados en el sistema
* _help wanted:_ el miembro encargado ofrece a otros que ayuden a resolver la incidencia
* _question:_ a usar solo entre miembros del equipo; dudas o información sobre un commit en particular

Adicionalmente, se pueden añadir otros parámetros útiles a la incidencia, por ejemplo la rama a la que pertenece, si se trata de un cambio experimental o encontrado durante el trabajo individual de un miembro del equipo, o una lista de los subsistemas a los que la incidencia afecta, si se trata de un cambio que requiere de coordinación externa al equipo de desarrollo principal.

## Protocolo general de gestión de incidencias
Junto con la plantilla de presentación de incidencias, desde el equipo de integración y arquitectura hemos presentado un protocolo de gestión de incidencias para normalizar el flujo de trabajo de todos los equipos de desarrollo, así como homogeneizar las tareas de gestión del cambio y detección de errores en depuración.

Para llevar a cabo este proceso, es necesario que cada equipo de desarrollo elija al menos un encargado de gestión de incidencias, a fin de conseguir que el proceso se lleve a cabo correctamente. Si bien no es necesario que sea una sola persona, delegar las tareas de gestión del cambio en varios miembros a la vez puede llevar a confusión en la aplicación del protocolo.

Los pasos para gestionar una incidencia son los siguientes:
1. Un miembro del equipo de desarrollo detecta un cambio que garantiza el uso de una incidencia. Dicho miembro escribe un issue en GitHub siguiendo la guía de presentación.
2. Cuando se registra la incidencia, el gestor deberá evaluar la prioridad, asignar las etiquetas correspondientes (si faltasen) y al menos un responsable para resolver la incidencia.
3. Desde ese momento, se considerará que el responsable está trabajando en la incidencia cuando su tiempo de desarrollo lo permite. Si requiere ayuda, podrá usar la etiqueta "help wanted" para solicitarla de otros miembros de su propio equipo.
4. Una vez el responsable o conjunto de responsables resuelve la incidencia, podrá cerrarla en GitHub o mediante un commit. En caso de ser un commit, se deberá incluir en el cuerpo la línea "Closes #_id de la incidencia_".

## Gestión de incidencias internas
Para las incidencias internas a nuestro equipo de desarrollo, hemos seguido las propuestas de metodología de gestión del cambio descritas en apartados anteriores, con la única variación de tomar a todos los miembros del equipo como encargados de la gestión del cambio. Dado el amplio ámbito de gestión de los proyectos relacionados con este grupo, aplicar una visión global a la gestión del cambio resulta más eficiente que delegar en una única persona para controlar un proyecto, o ambos.

[Ejemplo de incidencia gestionada y cerrada.](https://github.com/EGC-G2-Trabajo-1718/portal-votaciones/issues/13)

## Gestión de incidencias externas
Dada la naturaleza del sistema del portal de votaciones, la intercooperación entre diferentes subsistemas para aplicar cambios al proyecto es necesaria a lo largo de su desarrollo. Todo equipo de desarrollo tiene la posibilidad de presentar incidencias para los siguientes casos de gestión:
* Se ha encontrado un cambio que afecta no solo al subsistema gestionado por el equipo, sino por uno o más subsistemas dentro del ámbito del mismo proyecto (portal de votaciones).
* Un equipo de desarrollo tiene una pregunta o necesita información sobre un subsistema con el cual está relacionado.
* Un equipo necesita ayuda por parte del equipo de integración y arquitectura, o el equipo de integración necesita aclaración sobre el trabajo de uno de los equipos de desarrollo.
La gestión de estas incidencias se realiza siguiendo el mismo protocolo, con el encargado de la gestión del cambio del equipo que recibe la incidencia realizando la labor de informante o asignando miembros de su propio equipo para ayudar si fuera necesario.

[Ejemplo de incidencia externa gestionada y cerrada por nuestro equipo.](https://github.com/EGC-G2-Trabajo-1718/integracion/issues/2)