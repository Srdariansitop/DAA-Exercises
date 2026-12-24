# Pregunta 7: 

**[modelar]** Se quiere partir un arreglo de $n$ enteros no negativos en $t$ bloques contiguos minimizando la suma de los cuadrados de las sumas de los bloques. Escribe la DP por capas de la §11. Demuestra que $C(j, i) = (P_i - P_j)^2$, con $P$ las sumas de prefijos, cumple la desigualdad del cuadrilátero, y adapta el Lema 2 para concluir que el corte óptimo no decrece. Implementa la optimización por divide y vencerás y demuestra que cuesta $O(t\, n \log n)$.
