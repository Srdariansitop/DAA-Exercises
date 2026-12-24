# Pregunta 4: 

**[implementar y medir]** Hay $n$ montones de piedras en fila. Mezclar dos montones vecinos cuesta la suma de los dos, y se quiere mezclarlos todos en uno con costo mínimo. Escribe la DP sobre intervalos, implementa la versión cúbica y la de Knuth, compáralas en instancias al azar y mide las evaluaciones para $n = 10, \dots, 160$. La recurrencia es $c(i, j) = w(i, j) + \min_{i<k<j} (c(i, k) + c(k, j))$, con el corte compartido. ¿Qué cambia en los Lemas 1 y 2?
