# Pregunta 3: 

Mejora el tiempo del FPTAS a $O(n^2/\varepsilon)$. Sea $G$ el valor que se obtiene metiendo los objetos que caben por orden decreciente de $v_i/p_i$ hasta el primero que no entra, y $L = \max(G, v_{\max})$. Usando la cota de la mochila fraccionaria del capítulo 20, §3, demuestra que $L \le \mathrm{OPT} \le 2L$. Después redondea con $\mu = \varepsilon L/n$ y demuestra la razón $1 - \varepsilon$ y el tiempo. Pista para el tiempo: ¿hasta qué valor redondeado hace falta llenar la tabla? ¿Por qué hace falta el $v_{\max}$ dentro del máximo?
