# Documento de Diseño

## Estructura de Datos
- **Arreglos Unidimensionales:** Se utilizan dos arreglos paralelos para procesar la secuencia de entrada (`log_equipos` y `log_eventos`).
- **Matriz Bidimensional:** Una matriz de 4x4 (Equipos x Tipos de Eventos) inicializada en ceros para acumular las incidencias.

## Lógica y Apuntadores
El cruce de datos se realiza calculando la dirección de memoria exacta de la celda correspondiente mediante aritmética de apuntadores, evitando sobrecargar la memoria con copias innecesarias:
`int *celda = ptr_matriz + (equipo * NUM_EVENTOS) + evento;`

## Justificación de la Regla de Detección
Se definió un umbral estático de **X = 3**. El criterio evalúa la suma exclusiva de los eventos `1` (Contraseña incorrecta) y `2` (Usuario inexistente). Se excluyen los accesos correctos, enfocándose puramente en los intentos reiterados de acceso no autorizado (posible Fuerza Bruta).