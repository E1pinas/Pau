# Métodos de resolución

Procedimientos generales. En cada método, indicar cuándo conviene usarlo, sus pasos y cómo comprobar el resultado.

## Métodos

- [[Teoría y fundamentos/08 - Fracciones]]
- [[Teoría y fundamentos/12 - Porcentajes]]
- [[Teoría y fundamentos/14 - Regla de tres]]
- [[Teoría y fundamentos/17 - Problemas de aplicación]]
- [[Teoría y fundamentos/06 - Mínimo común múltiplo]]
- [[Teoría y fundamentos/07 - Máximo común divisor]]

## Plantilla

### Nombre del método

- **Cuándo usarlo:**
- **Pasos:**
- **Ejemplo razonado:**
- **Comprobación:**
- **Limitaciones y errores típicos:**

## Mínimo común múltiplo y máximo común divisor

### Descomposición en factores primos

- **Cuándo usarlo:** con naturales positivos, especialmente cuando interesa ver qué factores comparten.
- **Pasos:** factoriza cada número; para el m.c.m. toma todos los primos con el mayor exponente; para el M.C.D. toma solo los primos comunes con el menor exponente. Multiplica las potencias seleccionadas.
- **Ejemplo razonado:** $72=2^3\cdot3^2$ y $120=2^3\cdot3\cdot5$. Entonces m.c.m.$(72,120)=2^3\cdot3^2\cdot5=360$ y M.C.D.$(72,120)=2^3\cdot3=24$.
- **Comprobación:** $360$ es divisible por ambos; $24$ divide a ambos. Los exponentes máximos y mínimos prueban que son respectivamente el menor múltiplo común y el mayor divisor común.
- **Limitaciones y errores típicos:** no mezcles máximos y mínimos. Para números grandes, Euclides suele ser más eficiente al hallar el M.C.D.

### Divisiones sucesivas (método simultáneo)

- **Cuándo usarlo:** para calcular el m.c.m. de varios números sin factorizar cada uno por separado.
- **Pasos:** coloca los números en una fila. Divide entre un primo que divida al menos a uno; los demás se copian sin cambio. Repite hasta que todos sean $1$. El producto de los divisores usados es el m.c.m.
- **Ejemplo razonado:** para $12,18,30$:

  $$
  \begin{array}{r|ccc}
  2 & 12 & 18 & 30\\
  2 & 6 & 9 & 15\\
  3 & 3 & 9 & 15\\
  3 & 1 & 3 & 5\\
  5 & 1 & 1 & 5\\
    & 1 & 1 & 1
  \end{array}
  $$

  Así, m.c.m.$(12,18,30)=2\cdot2\cdot3\cdot3\cdot5=180$.
- **Comprobación:** $180:12=15$, $180:18=10$ y $180:30=6$.
- **Limitaciones y errores típicos:** los números no divisibles por el primo de una fila se copian. Este procedimiento da el m.c.m.; no lo confundas con el M.C.D.

### Algoritmo de Euclides para el M.C.D.

- **Cuándo usarlo:** para el M.C.D. de dos enteros positivos, sobre todo si son grandes.
- **Fundamento:** si $a=bq+r$, los divisores comunes de $a,b$ son exactamente los de $b,r$, pues $r=a-bq$. Por tanto, M.C.D.$(a,b)=$ M.C.D.$(b,r)$.
- **Pasos:** divide el mayor por el menor; sustituye el par por divisor y resto; repite hasta resto cero. El último resto distinto de cero es el M.C.D.
- **Ejemplo razonado:** $252=198\cdot1+54$; $198=54\cdot3+36$; $54=36\cdot1+18$; $36=18\cdot2+0$. Luego M.C.D.$(252,198)=18$.
- **Comprobación:** $252=18\cdot14$ y $198=18\cdot11$; cada paso conserva los divisores comunes.
- **Limitaciones y errores típicos:** para varios números, calcula el M.C.D. sucesivamente por parejas. El resto cero no es la respuesta: se toma el último resto no nulo.
