# 07 - Máximo común divisor

> [!abstract] Objetivo
> - Reconocer divisores comunes y hallar el máximo común divisor de naturales positivos.
> - Calcularlo por factorización o divisiones sucesivas y verificarlo.
> - Aplicarlo a repartos iguales y a la partición de longitudes en unidades máximas sin sobrante.

## Conocimientos previos

- [[Aritmética]]
- [[01 - Operaciones básicas]]: productos y divisiones exactas.
- [[05 - Divisibilidad y números primos]]: divisores y factorización prima.
- [[10 - Potencias]]: exponentes en productos de primos.

## Ideas clave

- $d$ es divisor de $a$ si existe un entero $k$ tal que $a=dk$; para naturales positivos, la división es exacta.
- Un divisor común de $a$ y $b$ divide a ambos.
- Para $a,b>0$, el **máximo común divisor**, escrito $\operatorname{MCD}(a,b)$ o M.C.D., es el mayor divisor común positivo.
- El M.C.D. existe y es único: el conjunto de divisores comunes es finito y contiene al menos el $1$.
- Si $a\mid b$, entonces $\operatorname{MCD}(a,b)=a$. Si $a=b$, el M.C.D. es $a$.
- Para el M.C.D. se toman los factores primos comunes con el menor exponente, porque ningún divisor común puede contener más copias de un primo que el número que menos copias tiene.

## Desarrollo

### Fundamento con factores primos

Sean $a=\prod_p p^{\alpha_p}$ y $b=\prod_p p^{\beta_p}$. Un divisor común solo puede usar primos que aparezcan en ambas descomposiciones. Para cada primo compartido, el exponente debe ser como máximo el menor de $\alpha_p$ y $\beta_p$. Por ello,

$$
\operatorname{MCD}(a,b)=\prod_p p^{\min(\alpha_p,\beta_p)},
$$

omitiendo los primos cuyo exponente mínimo sea cero. Este producto divide a ambos y es divisible por cualquier divisor común; por tanto, es el mayor divisor común positivo.

### Procedimiento por factorización

1. Descompón cada número en factores primos.
2. Identifica los primos presentes en todas las descomposiciones.
3. Para cada primo común, conserva el menor exponente.
4. Multiplica esas potencias. Si no hay primos comunes, el M.C.D. es $1$.
5. Comprueba que el resultado divide a todos los números y que no puede aumentarse con otro factor común.

### Interpretación

Para cortar varias longitudes en trozos iguales lo más largos posible sin sobrante, el M.C.D. es el máximo tamaño entero que divide todas las longitudes expresadas en la misma unidad. Para repartir objetos idénticos en el mayor número de grupos iguales sin sobrantes, el M.C.D. de las cantidades da el máximo número de grupos. El planteamiento debe aclarar qué representa el divisor común.

## Ejemplo resuelto

### Ejemplo 1: cálculo básico

Halla $\operatorname{MCD}(48,60)$.

1. Factorizamos: $48=2^4\cdot3$ y $60=2^2\cdot3\cdot5$.
2. Los primos comunes son $2$ y $3$. Tomamos exponentes mínimos: $2^2\cdot3$.
3. Calculamos: $4\cdot3=12$.

**Comprobación:** $48:12=4$ y $60:12=5$. Los factores comunes posibles solo incluyen $2$ con exponente hasta $2$ y $3$ con exponente hasta $1$, así que no hay divisor común mayor.

### Ejemplo 2: cortar longitudes

Se tienen listones de $84$ cm y $126$ cm. Se quieren cortar trozos iguales, lo más largos posible, sin que sobre material. ¿Qué longitud tendrá cada trozo?

1. El largo buscado debe ser divisor de $84$ y de $126$.
2. Factorizamos: $84=2^2\cdot3\cdot7$ y $126=2\cdot3^2\cdot7$.
3. Tomamos los factores comunes con menor exponente: $2\cdot3\cdot7=42$.
4. Comprobamos: $84:42=2$ trozos y $126:42=3$ trozos.

**Respuesta:** cada trozo mide $42$ cm; es la mayor longitud que divide exactamente ambas medidas.

## Método rápido (si procede)

Si uno de los números divide al otro, el menor es el M.C.D. Si son cercanos o grandes, el algoritmo de Euclides suele evitar factorizar por completo: divide y repite con divisor y resto hasta obtener resto cero. Los detalles están en [[Métodos de resolución]]. No confundas el resto final cero con el M.C.D.: el M.C.D. es el último resto no nulo.

## Práctica

### Básicos

1. Halla $\operatorname{MCD}(18,30)$ listando divisores.
2. Halla $\operatorname{MCD}(28,42)$ mediante factores primos.

### Intermedios

3. Calcula $\operatorname{MCD}(84,126)$ por factorización.
4. Calcula $\operatorname{MCD}(252,198)$ mediante el algoritmo de Euclides.

### Aplicación y transferencia

5. Se quieren empaquetar $48$ lápices rojos y $60$ azules en el mayor número posible de paquetes idénticos, sin que sobre ninguno. ¿Cuántos paquetes se forman y cuántos lápices de cada color contiene cada paquete?
6. Dos cintas de $2,4$ m y $3,6$ m se cortan en trozos iguales, de longitud máxima, sin sobrante. ¿Cuál es la longitud de cada trozo? Expresa las longitudes en centímetros antes de calcular.

## Soluciones y pistas

1. **6.** Pista: compara los divisores de cada número; los comunes son $1,2,3,6$.
2. **14.** $28=2^2\cdot7$ y $42=2\cdot3\cdot7$; producto común mínimo de exponentes: $2\cdot7=14$.
3. **42.** $84=2^2\cdot3\cdot7$, $126=2\cdot3^2\cdot7$; M.C.D. $=2\cdot3\cdot7=42$.
4. **18.** Desarrollo: $252=198\cdot1+54$; $198=54\cdot3+36$; $54=36\cdot1+18$; $36=18\cdot2+0$. El último resto no nulo es $18$. Comprobación: $252:18=14$ y $198:18=11$.
5. **12 paquetes**, con $4$ lápices rojos y $5$ azules en cada uno. El máximo número de paquetes iguales es $\operatorname{MCD}(48,60)=12$; $48:12=4$, $60:12=5$.
6. **120 cm (1,2 m).** En centímetros son $240$ y $360$; $\operatorname{MCD}(240,360)=120$. Ambos cocientes son enteros: $2$ y $3$.

## Errores frecuentes

- **Tomar factores no comunes.** En el M.C.D.$(12,35)$ no hay primos comunes, así que el resultado es $1$, no $2\cdot3\cdot5\cdot7$.
- **Tomar el mayor exponente.** En el M.C.D.$(48,60)$ se elige $2^2$, no $2^4$; el mayor exponente corresponde al m.c.m.
- **Confundir “mayor divisor común” con “mayor número”.** El M.C.D. nunca supera al menor de los números; debe dividir exactamente a ambos.
- **No unificar las unidades en longitudes.** No se calcula el M.C.D. de $2,4$ y $360$ si las cantidades representan metros y centímetros; convierte primero a una misma unidad.
- **Usar M.C.D. para buscar la primera coincidencia de ciclos.** Los ciclos suelen requerir m.c.m.; confirma qué representa el número buscado.

## Conexiones

- [[05 - Divisibilidad y números primos]]: aporta divisores y factorización prima.
- [[06 - Mínimo común múltiplo]]: selecciona exponentes máximos y resuelve coincidencias periódicas.
- [[08 - Fracciones]]: el M.C.D. permite simplificar numerador y denominador.
- [[17 - Problemas de aplicación]]: ayuda a traducir repartos y particiones a divisores comunes.
- [[Métodos de resolución]] y [[Fórmulas]]: reúnen algoritmos y relaciones útiles.
