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

### 2. Observaciones de la exploración

1. **Desconexión temporal del flujo:** Lo que más me ha llamado la atención es la contradicción en el orden del ejercicio. Hemos lanzado el prompt de la Parte A de forma tradicional antes de tener OpenSpec. Al instalar el framework después en la Parte B, simplemente he visto cómo se creaba una estructura de carpetas vacía, pero me he quedado con la sensación de no haber visto el beneficio real ni cómo se aplica esto en el día a día.
2. **Estado actual del entorno:** Al inspeccionar el sandbox con comandos como `openspec status` o revisar las carpetas, veo que todo está limpio y en blanco. Entiendo que la estructura está ahí para ordenar el contexto y las tareas, pero al estar vacío, todavía no tengo una opinión clara de su utilidad real. 
3. **Expectativa para la sesión en directo:** Mi conclusión honesta tras explorar el sandbox es que es difícil valorar la herramienta sin haberla visto funcionar con un proyecto real. Me quedo con la duda de cómo se conecta el prompt que hicimos al principio con esta estructura de archivos, algo que espero terminar de entender y ver en funcionamiento durante las clases síncronas.