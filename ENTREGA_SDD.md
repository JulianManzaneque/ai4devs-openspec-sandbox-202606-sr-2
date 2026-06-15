# Ejercicio Previo: Instalar SDD en un proyecto limpio
**Estudiante:** Julián Manzaneque Torrejón

---

## Parte A — Repaso de los 3 Pilares

* **Micro-tarea:** Validador de formato de email en JavaScript que limpia espacios en blanco.
* **Pilar 1 — Herramienta:** Claude Code.
  * *¿Por qué esta y no otra?* Es la herramienta que utilizo actualmente en mi entorno de trabajo y la que usaré en mi día a día. Además, está considerada por los expertos como una de las IA más potentes y preparadas para el desarrollo de software actual.
* **Pilar 2 — Contexto:** El lenguaje de programación (JavaScript), la lógica de negocio requerida (la función debe ser inteligente y limpiar con `trim` los espacios que haya delante y detrás del string antes de validar) y el objetivo de la validación.
  * *¿Hay algo del contexto que has decidido omitir conscientemente?* He omitido la validación real del dominio en servidores DNS o la conexión con APIs externas; conscientemente me he limitado a validar únicamente que el formato sintáctico sea el correcto.
* **Pilar 3 — Prompt:** Con una instrucción directa que define el rol, las restricciones técnicas de la función (limpieza de espacios), y el formato de salida estricto (directo al código, sin explicaciones externas pero bien comentado por dentro).
  * *Prompt final lanzado:*
    > "Actúa como un desarrollador experto en JavaScript. Necesito una función llamada `isValidEmail` que reciba un string y valide si el formato de email es correcto.
    > 
    > Restricciones:
    > 1. La función debe ser inteligente: lo primero que debe hacer es limpiar los espacios en blanco que pueda haber delante y detrás del texto.
    > 2. Debe validar únicamente que el formato del email sea el correcto mediante una expresión regular estándar.
    > 3. Debe retornar un valor booleano (`true` o `false`).
    > 
    > Formato de salida: Devuelve exclusivamente el código limpio de la función dentro de un bloque de código Markdown. No agregues textos introductorios ni explicaciones fuera del código, pero asegúrate de que el código esté bien comentado por dentro explicando la lógica."
* **Resultado:** Funcionó perfectamente a la primera, devolviendo la función en JavaScript bien estructurada y con los comentarios internos solicitados.
  * *Una mejora si volviera a hacerlo:* Le pediría que no solo devuelva un booleano, sino que maneje excepciones de forma controlada; por ejemplo, que valide si el campo está completamente vacío o que devuelva un objeto con un mensaje específico indicando exactamente en qué parte falló la validación (si falta el arroba, si el dominio es inválido, etc.).

---

## Parte B — Instalación de OpenSpec en sandbox

### 1. Evidencias de instalación operativa

* **Versión de OpenSpec instalada:**
  ![Versión de OpenSpec](version.png)

* **Estructura del Sandbox:**
  ![Estructura de carpetas OpenSpec](estructura-carpetas.png)

### 2. Observaciones de la exploración

Todavia no tengo mucho que decir. No he terminado de entender bien el ejercicio ya que el prompt lo hemos lanzado antes (o eso he entendido) y después de instalar OpenSpec simplemente ha sido ver que ha creado la estructura de carpetas.