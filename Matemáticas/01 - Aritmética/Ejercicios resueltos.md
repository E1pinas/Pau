# Ejercicios resueltos de aritmética

Soluciones desarrolladas para aprender el razonamiento, no solo el resultado.

## Ejercicios por tema

- [[Teoría y fundamentos/01 - Operaciones básicas]]
- [[Teoría y fundamentos/08 - Fracciones]]
- [[Teoría y fundamentos/12 - Porcentajes]]
- [[Teoría y fundamentos/17 - Problemas de aplicación]]
- [[Teoría y fundamentos/06 - Mínimo común múltiplo]]
- [[Teoría y fundamentos/07 - Máximo común divisor]]

## Plantilla

### Enunciado

### Resolución paso a paso

### Comprobación

### Idea clave y error que evitar

## Mínimo común múltiplo y máximo común divisor

### Ejemplo 1 — hallar m.c.m. y M.C.D. de 72 y 120

Factorizamos: $72=2^3\cdot3^2$ y $120=2^3\cdot3\cdot5$. Para el M.C.D. usamos primos comunes con exponentes mínimos: $2^3\cdot3=24$. Para el m.c.m. usamos todos los primos con exponentes máximos: $2^3\cdot3^2\cdot5=360$.

**Comprobación:** $24$ divide a ambos y $360$ es divisible por ambos. Además, $24\cdot360=8640=72\cdot120$.

**Idea clave y error que evitar:** el M.C.D. toma exponentes mínimos comunes; el m.c.m. toma exponentes máximos de todos los primos presentes.

### Ejemplo 2 — algoritmo de Euclides

Calcula M.C.D.$(414,276)$:

$$
414=276\cdot1+138,\quad 276=138\cdot2+0.
$$

El último resto no nulo es $138$. Se comprueba que $414=3\cdot138$ y $276=2\cdot138$.

### Ejemplo 3 — periodos

Dos máquinas completan ciclos cada $14$ y $35$ minutos. Factorizando, $14=2\cdot7$, $35=5\cdot7$ y m.c.m.$(14,35)=2\cdot5\cdot7=70$. Coinciden de nuevo a los $70$ minutos: son $5$ ciclos de la primera y $2$ de la segunda. Se supone que sus periodos son fijos y empiezan a la vez.

### Ejemplo 4 — partición máxima

Barras de $90$ cm y $150$ cm se cortan en piezas iguales sin sobrantes. $90=2\cdot3^2\cdot5$ y $150=2\cdot3\cdot5^2$, así que M.C.D.$=2\cdot3\cdot5=30$ cm. Se obtienen $3$ piezas de la primera y $5$ de la segunda.
