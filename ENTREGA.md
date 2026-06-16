
# OpenSpec funcionando
  json-csv-converter  openspec --version
1.4.1


*Micro-tarea:* Creación de un conversor json a csv/excel 
*Pilar 1 — Herramienta:* ¿Cuál eliges?
 Claude. Porque vengo trabajando con ella y estoy a gusto con ella.
*Pilar 2 — Contexto:* ¿Qué información estás aportando? (lenguaje, framework, restricciones, ejemplos…)
 He indicado que sea un formato web, para poder subir los archivos más fácilmente y evitar la línea de comandos.
*Pilar 3 — Prompt:* ¿Cómo lo estructuras? (estilo, formato de salida, ejemplos…)
 Crea una interfaz web autocontenida en un único archivo HTML (con CSS y JS embebidos, sin framework ni backend) para convertir archivos JSON a CSV y a Excel. Debe funcionar abriéndola directamente en el navegador, sin servidor ni comandos. El principio fundamental es replicar el comportamiento de convertcsv.com/json-to-csv.htm: **NO interpretar, renombrar, traducir ni reordenar ningún dato. Las columnas se nombran exactamente igual que las claves del JSON y los valores salen tal cual.**

## Carga de archivos
- Zona de drag & drop + botón de selección. Permite subir **uno o varios** archivos .json/.jsonl a la vez.
- Si se suben varios, combina todas las filas en una sola salida, con la columna como **unión** de las claves de todos los archivos (orden de primera aparición).
- Muestra una lista de los archivos cargados con nº de filas/columnas detectadas y un botón para quitar cada uno. Si un archivo da error de parseo, indícalo en su fila sin romper el resto.

## Parseo de entrada
- JSON estándar: array de objetos [{...}], objeto único, u objeto con una sola propiedad que contiene el array (detección automática).
- JSONLines / MongoDB: un objeto JSON por línea.
- Campo de texto opcional "ruta del array" en notación de punto (ej. response.results) para indicar explícitamente qué array convertir.

## Aplanado fiel (sin renombrar ni reordenar)
- Objetos anidados → notación de punto conservando nombres originales: address.city. No normalices nada (lat se queda lat).
- Arrays anidados → índice numérico: tags.0, tags.1.
- GeoJSON y coordenadas anidadas: aplánalas como cualquier otro objeto (geometry.coordinates.0, geometry.coordinates.1), sin invertir orden ni crear columnas artificiales.
- Columnas = unión de todas las claves aplanadas en orden de primera aparición. Celdas vacías para claves ausentes. null→vacío, booleanos→true/false, números tal cual.

## Opciones de salida
- Selector de separador CSV: coma, punto y coma, tabulador, barra |, dos puntos.
- Checkbox "incluir fila de cabecera" (activado por defecto).
- Checkbox "quitar saltos de línea dentro de las celdas".
- Checkbox "BOM UTF-8" para compatibilidad con Excel (activado por defecto).
- Escapado CSV correcto (csv.QUOTE_MINIMAL: entrecomilla solo cuando el valor contiene el separador, comillas o saltos de línea; duplica las comillas internas). EOL CRLF.

## Exportación
- Botón **Descargar CSV** (genera el blob en el cliente).
- Botón **Descargar Excel** (.xlsx) usando la librería SheetJS (xlsx) cargada desde CDN (cdnjs). Hoja llamada "POIs".
- Nombre del archivo derivado del original; si hay varios, usa un nombre combinado.

## Vista previa y robustez
- Tabla de vista previa con las primeras ~50 filas tras cargar.
- Maneja JSON malformado, archivo vacío y array vacío con mensajes de error claros en la interfaz, sin usar localStorage/sessionStorage (mantén todo el estado en memoria).
- Toda la lógica de conversión en el cliente; ningún dato sale del navegador.

Cuida el diseño: interfaz limpia y profesional, responsive, con foco de teclado visible.

*Resultado:* ¿Funcionó a la primera o tuviste que iterar?
 Funcionó a la primera, aunque es posible que lo mejore con ideas que se me van ocurriendo, ya que es una herramienta que utilizo muy habitualmente.

## Observaciones de la exploración
No entiendo por qué a mi no se me ha generado un project.md
Muy claros los pasos que sigue (al menos en las distintos archivos de especificaciones)
Utiliza una estructura similar a Github y los PR, ¿no?