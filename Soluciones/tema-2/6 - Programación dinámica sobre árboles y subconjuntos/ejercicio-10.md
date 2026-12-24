# Pregunta 10: 

**[implementar y medir]** Corre el `held_karp` de §9 en tu máquina con $n$ creciente. ¿Hasta qué $n$ termina en menos de un minuto? Mide la memoria máxima en ese $n$ (con `tracemalloc` o con el sistema operativo) y compárala con la que predice la tabla, $2^{n-1} n$ números. Después supón una implementación compilada cien veces más rápida por transición, con 8 bytes por número: ¿qué se acaba primero, un minuto o la memoria de tu máquina, y en qué $n$? Reescribe el código por capas, como en el ejercicio 8, y mide de nuevo.
