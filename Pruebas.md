# Casos de Prueba

| ID | Descripción del caso | Datos de entrada (Simulados) | Resultado Esperado | Resultado Obtenido | Estatus |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Equipo supera el umbral (X=3) de fallos | PC-02 acumula 4 eventos de tipo "Usuario inexistente" (2) | El sistema marca a PC-02 como "SOSPECHOSO" | PC-02: SOSPECHOSO | Éxito |
| 2 | Equipo bajo el umbral | PC-01 con 1 evento de "Contraseña incorrecta" (1) y accesos correctos (0) | El sistema marca a PC-01 como "Normal" | PC-01: Normal | Éxito |
| 3 | Evento inválido (fuera de rango) | Evento con código 5 o -1 (los válidos son 0 a 3) | La función `esEventoValido` lo rechaza y no altera la matriz | Evento omitido correctamente | Éxito |
