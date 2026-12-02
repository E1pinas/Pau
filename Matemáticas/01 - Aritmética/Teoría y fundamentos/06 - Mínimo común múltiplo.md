# 06 - Mínimo común múltiplo

> [!abstract] Objetivo
> - Identificar múltiplos y hallar el mínimo común múltiplo de números naturales positivos.
> - Calcularlo por factorización o divisiones sucesivas y comprobar el resultado.
> - Reconocer situaciones de coincidencia periódica o denominadores comunes donde conviene usar el m.c.m.

## Conocimientos previos

- [[Aritmética]]
- [[01 - Operaciones básicas]]: múltiplos como productos.
- [[05 - Divisibilidad y números primos]]: criterios de divisibilidad y factorización prima.
- [[10 - Potencias]]: lectura de exponentes en una factorización.

## Ideas clave

- Un múltiplo de $a$ es un número que se obtiene como $a\cdot k$, con $k$ natural. Por ejemplo, $18$ es múltiplo de $6$ porque $18=6\cdot3$.
- Un múltiplo común de varios números es múltiplo de todos ellos.
- Para naturales positivos $a,b$, el **mínimo común múltiplo**, escrito $\operatorname{mcm}(a,b)$ o m.c.m., es el menor múltiplo común positivo.
- El m.c.m. siempre existe: por ejemplo, $ab$ es múltiplo común de $a$ y $b$. Además, es único.
- Si $a\mid b$, entonces $\operatorname{mcm}(a,b)=b$. Si $a=b$, el m.c.m. es $a$.
- Para elegir entre el m.c.m. y el M.C.D., piensa en la pregunta: buscar el primer encuentro de ciclos o una cantidad divisible por todos apunta al m.c.m.; repartir en grupos iguales lo más grandes posible o hallar una medida común máxima apunta al M.C.D.

## Desarrollo

### Por qué funciona la factorización

La descomposición en factores primos expresa cada número como producto único de primos. Para que un número sea múltiplo de varios números, debe contener todos los factores primos que aparecen en ellos. Si un primo aparece con exponentes distintos, hacen falta suficientes copias para cubrir el exponente mayor. Por eso se toma, de cada primo, el mayor exponente presente.

Para $a,b>0$, si

$$
a=\prod_p p^{\alpha_p},\qquad b=\prod_p p^{\beta_p},
$$

entonces

$$
\operatorname{mcm}(a,b)=\prod_p p^{\max(\alpha_p,\beta_p)},
$$

donde los primos ausentes tienen exponente cero. El resultado contiene exactamente lo necesario para ser múltiplo de ambos, sin factores sobrantes, así que es el menor múltiplo común positivo.

### Procedimiento por factores primos

1. Descompón cada número en factores primos.
2. Escribe una sola vez cada primo que aparezca en alguna descomposición.
3. Para cada primo, conserva el exponente mayor.
4. Multiplica las potencias obtenidas.
5. Comprueba que el resultado es divisible por cada número inicial; compáralo también con los múltiplos si son pequeños.

### Interpretación y límites

En problemas de sucesos periódicos, el m.c.m. da el menor tiempo o número de unidades en que los periodos vuelven a coincidir, si empiezan simultáneamente y se mantienen constantes. En fracciones, proporciona el menor denominador positivo que es múltiplo de los denominadores. No se debe aplicar sin modelar primero qué cantidades son ciclos o denominadores.

## Ejemplo resuelto

### Ejemplo 1: cálculo básico

Halla $\operatorname{mcm}(12,18)$.

1. Factorizamos: $12=2^2\cdot3$ y $18=2\cdot3^2$.
2. Tomamos el mayor exponente de cada primo: $2^2$ y $3^2$.
3. Multiplicamos: $2^2\cdot3^2=4\cdot9=36$.

**Comprobación:** $36:12=3$ y $36:18=2$. Los múltiplos comunes positivos empiezan por $36$, pues el resultado ya tiene todos los factores requeridos.

### Ejemplo 2: coincidencia de ciclos

Dos luces parpadean cada $18$ y $24$ segundos. Si parpadean juntas ahora, ¿cuándo volverán a coincidir?

1. Factorizamos: $18=2\cdot3^2$ y $24=2^3\cdot3$.
2. Tomamos exponentes máximos: $\operatorname{mcm}(18,24)=2^3\cdot3^2=8\cdot9=72$.
3. Ambos periodos dividen $72$: $72:18=4$ ciclos y $72:24=3$ ciclos.

**Respuesta:** volverán a coincidir a los $72$ segundos, bajo la condición de que los periodos sean constantes y el origen temporal sea simultáneo.

## Método rápido (si procede)

Si los números son pequeños, enumera múltiplos ordenados hasta encontrar el primero común. Para números grandes, este método puede ser largo; usa factorización o divisiones sucesivas descritas en [[Métodos de resolución]]. Si uno divide al otro, el mayor es directamente el m.c.m.

## Práctica

### Básicos

1. Halla $\operatorname{mcm}(6,8)$ mediante listas de múltiplos.
2. Halla $\operatorname{mcm}(10,15)$ mediante factorización prima.

### Intermedios

3. Calcula $\operatorname{mcm}(24,36)$ y comprueba la divisibilidad por ambos números.
4. Calcula $\operatorname{mcm}(12,18,30)$ mediante factores primos.

### Aplicación y transferencia

5. Un autobús pasa por una parada cada $20$ minutos y otro cada $30$ minutos. Si pasan juntos a las 8:00, ¿cuándo volverán a pasar juntos?
6. ¿Cuál es el menor denominador común positivo de $\frac{5}{12}$ y $\frac{7}{18}$? Indica el m.c.m. de los denominadores; no es necesario sumar las fracciones.

## Soluciones y pistas

1. **24.** Pista: lista múltiplos de 6 y de 8 hasta el primero coincidente.
2. **30.** $10=2\cdot5$ y $15=3\cdot5$; toma cada primo con su mayor exponente: $2\cdot3\cdot5=30$.
3. **72.** $24=2^3\cdot3$, $36=2^2\cdot3^2$; m.c.m. $=2^3\cdot3^2=72$. $72:24=3$ y $72:36=2$.
4. **180.** $12=2^2\cdot3$, $18=2\cdot3^2$, $30=2\cdot3\cdot5$; m.c.m. $=2^2\cdot3^2\cdot5=180$.
5. **A las 9:00.** El intervalo es $\operatorname{mcm}(20,30)=60$ minutos; $8{:}00+60$ minutos $=9{:}00$.
6. **36.** $\operatorname{mcm}(12,18)=36$; es múltiplo de ambos denominadores y es el menor positivo que lo es.

## Errores frecuentes

- **Tomar solo los factores comunes.** Para el m.c.m. también se necesitan los factores que aparecen en un solo número: m.c.m.$(8,15)=2^3\cdot3\cdot5=120$.
- **Elegir el menor exponente.** Eso conduce al M.C.D. En m.c.m.$(12,18)$ se toman $2^2$ y $3^2$, no $2$ y $3$.
- **Multiplicar siempre los números.** $12\cdot18=216$ es múltiplo común, pero no mínimo; el m.c.m. es $36$.
- **Confundir “coincidir” con “repartir en partes máximas”.** La primera idea suele pedir m.c.m.; la segunda, M.C.D. Confirma la decisión con el significado de la respuesta.

## Conexiones

- [[05 - Divisibilidad y números primos]]: proporciona la factorización que sustenta el cálculo.
- [[07 - Máximo común divisor]]: comparte los factores primos, pero selecciona exponentes mínimos.
- [[08 - Fracciones]]: el m.c.m. de denominadores ayuda a buscar un denominador común.
- [[14 - Regla de tres]] y [[17 - Problemas de aplicación]]: ayudan a modelar situaciones periódicas y problemas verbales.
- [[Métodos de resolución]] y [[Fórmulas]]: reúnen procedimientos y relaciones de cálculo.
