*Micro-tarea:* Crear una Rúbrica en Moodle
*Pilar 1 — Herramienta: Voy a utiliza Claude, entre otra cosas porque la tengo de manera corporativa y segundo porque de todos las herramientas de la que dispongo, por la naturaleza de la tarea, creo que es la que mejor se adapta
*Pilar 2 — Contexto: El lenguaje que voy a emplear es PHP que es el lenguaje principal que empleamos para el desarrollo ya que creamos desarrollos extendidos de Moodle
Lo que necesitamos es que a partir de una definición dada por el usuario la aplicación, accediendo a la IA que tenga configurada, sepa definir una serie de criterios y puntuaciones que luego darán forma a nuestra rúbrica.
Además indicaremos que estructura ha de seguir estos criterios y puntuaciones para que posteriormente pueda invocar a los métodos de creación de la rúbrica
*Pilar 3 — Prompt:* ¿Cómo lo estructuras? 
Teniendo en cuenta que el usuario tiene un editor de texto donde puede crear la descripción de la rúbrica en texto plano, sin ninguna descripción y que la aplicación cuenta con acceso a la IA para que el usuario o la misma aplicación pueda realizar consultas, lo que deseamos es lo siguiente
"Con el texto plano recibido, pregúntale a la IA que tengas configurada los criterios y puntuaciones, devolviendo la estructura de la siguiente manera (…) y en json.
Comprueba que exista mínimo un criterio sino indica que ha habido algún error
Si ha habido algún error de conexión con la IA indícalo también
Antes de crear la rúbrica muestra la estructura final para que el usuario acepte
"

*Resultado:* ¿Funcionó a la primera o tuviste que iterar?
 Funcionó si, no se me ocurre otra mejora