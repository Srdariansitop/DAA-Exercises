# Pregunta 11: 

**[implementar y medir]** El oráculo `cabe` de la §8 cuesta $O(n)$ por consulta, y el goloso de tareas cuesta $O(n^2)$. Implementa otra versión: cada tarea aceptada se coloca en la casilla libre más tardía que no pase su plazo, y se rechaza si no hay ninguna; encuentra esa casilla con un union-find sobre las casillas. Demuestra que acepta las mismas tareas que `tareas`, y compara los tiempos de las dos para $n = 10^3, 10^4, 10^5$ con plazos y penalizaciones al azar. La versión cuadrática tardaría casi una hora con $n = 10^5$: mídela hasta $10^4$ y extrapola.
