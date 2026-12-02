# 01 - Operaciones básicas

> [!abstract] Objetivo
> - Interpretar suma, resta, multiplicación y división como operaciones sobre cantidades.
> - Calcular con números naturales, enteros y decimales respetando el valor posicional y las restricciones de la división.
> - Comprobar resultados con la operación inversa y estimar si tienen sentido.

## Conocimientos previos

- [[Aritmética]]: ubicación de este tema en el recorrido.
- Valor posicional en el sistema decimal: unidades, decenas, centenas y cifras decimales.
- Manejo de los signos $+$, $-$, $\cdot$ y $:$.

## Ideas clave

- **Sumar** reúne cantidades o añade una cantidad a otra. En $a+b$, $a$ y $b$ son sumandos y el resultado es la suma.
- **Restar** calcula una diferencia o cuánto falta para pasar de una cantidad a otra. En $a-b$, $a$ es el minuendo y $b$ el sustraendo. La resta es la operación inversa de la suma: $a-b=c$ si y solo si $c+b=a$.
- **Multiplicar** puede interpretarse como suma repetida cuando el multiplicador es natural: $4\cdot 3=3+3+3+3$. También expresa escalamiento o el producto de cantidades. Sus factores son los números que se multiplican.
- **Dividir** reparte una cantidad en partes iguales o averigua cuántas veces cabe una cantidad en otra. Si $a:b=q$ sin resto, entonces $a=bq$. El dividendo es $a$, el divisor $b$ y el cociente $q$.
- La división entre cero **no está definida**: no existe un número $q$ que cumpla $a=0\cdot q$ cuando $a\ne0$; y $0:0$ no determina un cociente único.
- En una división entera con dividendo no negativo y divisor positivo, pueden aparecer cociente $q$ y resto $r$ tales que $a=bq+r$, con $0\le r<b$. Si $r=0$, la división es exacta.
- La suma y la multiplicación son conmutativas: $a+b=b+a$ y $ab=ba$. La resta y la división, en general, no lo son.
- Para números negativos se aplican además las convenciones de [[03 - Números negativos y ley de los signos]]. La jerarquía en expresiones combinadas se estudia en [[02 - Jerarquía de operaciones]].

## Desarrollo

### Suma y resta

En el sistema decimal, cada cifra representa unidades de un orden distinto. Para sumar o restar números escritos en columna se alinean las cifras por órdenes (unidades debajo de unidades, décimas debajo de décimas). En la suma, diez unidades de un orden forman una unidad del orden siguiente; por eso se lleva una unidad cuando una columna suma diez o más. En la resta, si una cifra no alcanza para quitar la correspondiente, se descompone una unidad del orden siguiente: una decena equivale a diez unidades, una unidad a diez décimas, etc.

La resta puede comprobarse sumando al resultado el sustraendo. Si se obtiene el minuendo, el cálculo es coherente. Esta comprobación detecta muchos errores, aunque no sustituye a revisar el planteamiento.

### Multiplicación

La multiplicación por una cifra se basa en la distributiva y en el valor posicional. Por ejemplo, multiplicar $23$ por $4$ equivale a calcular $(20+3)\cdot4=20\cdot4+3\cdot4$. Para multiplicadores de varias cifras, se descompone cada cifra según su posición; el producto parcial de las decenas representa decenas, por lo que queda desplazado un lugar en la cuenta tradicional.

Con decimales puede multiplicarse primero como si no hubiera comas y después colocar la coma para que el producto tenga tantas cifras decimales como suman las de los factores. Esto se justifica porque $1,2=12/10$ y $0,3=3/10$: el producto de los enteros $12\cdot3$ debe dividirse entre $10\cdot10$.

### División

La división es inversa de la multiplicación cuando es exacta. Para dividir $a$ entre $b$ se busca el número $q$ que cumple $bq=a$. Si no existe un cociente entero, puede expresarse como fracción o decimal, o bien registrar un resto en una división entera.

En la división larga se determina cuántas veces cabe el divisor en cada parte del dividendo sin sobrepasarla, se multiplica, se resta y se baja la cifra siguiente. El resto parcial debe ser menor que el divisor antes de continuar. Al terminar, siempre se puede comprobar con

$$
\text{dividendo}=\text{divisor}\cdot\text{cociente}+\text{resto}.
$$

Para dividir decimales por un divisor decimal, se multiplica dividendo y divisor por la misma potencia de diez hasta que el divisor sea entero. El cociente no cambia porque $(a\cdot k)/(b\cdot k)=a/b$, siempre que $b\ne0$ y $k\ne0$.

### Comprobación y estimación

Antes de operar, estima el orden de magnitud. Por ejemplo, $198\cdot 5$ debe estar cerca de $200\cdot5=1000$. Después comprueba usando la operación inversa: resta con suma, multiplicación con división y división con multiplicación más resto. La estimación permite detectar una coma mal colocada o un resultado desproporcionado.

## Ejemplo resuelto

### Ejemplo 1: suma y resta con decimales

Calcula $38,7+6,85-12,4$.

1. Alineamos las comas y completamos con ceros: $38,70+6,85=45,55$.
2. Restamos alineando de nuevo: $45,55-12,40=33,15$.
3. Comprobamos la resta: $33,15+12,40=45,55$, que coincide con el valor anterior.

**Resultado:** $33,15$. La estimación $39+7-12\approx34$ confirma que el orden de magnitud es razonable.

### Ejemplo 2: reparto y división con resto

Se reparten $157$ cuadernos por igual entre $12$ grupos. ¿Cuántos recibe cada grupo y cuántos sobran?

1. Buscamos el mayor múltiplo de $12$ que no supere $157$: $12\cdot13=156$ y $12\cdot14=168>157$.
2. La diferencia es $157-156=1$.
3. Comprobamos: $12\cdot13+1=157$, y el resto $1$ cumple $0\le1<12$.

**Resultado:** cada grupo recibe $13$ cuadernos y sobra $1$. Si se pudieran repartir fracciones de cuaderno, el cociente sería $157/12=13+1/12$; el contexto determina cuál respuesta tiene sentido.

## Método rápido (si procede)

- Para sumar mentalmente, completa una cantidad redonda y compensa: $398+57=(400+57)-2=455$.
- Para multiplicar por $5$, multiplica por $10$ y divide entre $2$: $46\cdot5=460:2=230$.
- En divisiones, simplifica factores comunes solo cuando representes el cálculo como fracción: $84:12=(84/12)=7$. No se pueden cancelar cifras arbitrariamente: $84:12$ no se convierte en $4:2$ tachando los ochos y los unos.
- Los atajos no sustituyen a las restricciones: nunca se divide entre cero, y en un reparto discreto el resto debe interpretarse según lo que se reparte.

## Práctica

Resuelve sin calculadora primero y comprueba con la operación inversa o una estimación.

### Básicos

1. Calcula $468+257$.
2. Calcula $900-386$ y comprueba el resultado mediante una suma.

### Intermedios

3. Calcula $36\cdot24$ descomponiendo $24$ en decenas y unidades.
4. Calcula $8,4:0,7$. Explica por qué puedes transformar el divisor en un entero.

### Aplicación y transferencia

5. Una cinta de $18,6$ m se corta en trozos de $1,2$ m. ¿Cuántos trozos completos se obtienen y cuánta cinta sobra?
6. Una persona afirma que $245:8=30$ con resto $5$. Comprueba la afirmación con la relación entre dividendo, divisor, cociente y resto. Si es incorrecta, corrígela.

## Soluciones y pistas

1. **$725$.** Pista: suma por órdenes; $8+7=15$ unidades y lleva una decena. Comprobación posible: $725-257=468$.
2. **$514$.** Pista: calcula $900-300-80-6$. Comprobación: $514+386=900$.
3. **$864$.** Desarrollo: $36\cdot24=36\cdot(20+4)=720+144=864$. Comprobación: $864:24=36$.
4. **$12$.** Pista: multiplica ambos términos por $10$: $8,4:0,7=84:7=12$. Comprobación: $12\cdot0,7=8,4$.
5. **15 trozos completos y sobran $0,6$ m.** Pista: $18,6:1,2=186:12=15,5$; la parte entera cuenta los trozos completos y $0,5\cdot1,2=0,6$ m queda sin cortar.
6. **Es correcta.** Comprobación: $8\cdot30+5=245$ y el resto cumple $0\le5<8$.

## Errores frecuentes

- **Alinear a la derecha sin atender a la coma.** En $3,5+0,27$, no se coloca el $3$ debajo del $2$: se alinean las comas, se escribe $3,50+0,27=3,77$.
- **Cambiar el orden en una resta o división.** $9-4=5$, pero $4-9=-5$; $12:3=4$, pero $3:12=0,25$. No son operaciones conmutativas.
- **Olvidar el valor posicional al multiplicar por decenas.** En $23\cdot14$, el producto por $10$ es $230$, no $23$; por eso $23\cdot14=23\cdot4+23\cdot10=92+230=322$.
- **Mover la coma solo en uno de los términos al dividir decimales.** Para conservar el cociente hay que multiplicar dividendo y divisor por el mismo factor: $8,4:0,7=84:7$, no $8,4:7$.
- **Aceptar cualquier resto.** En una división entera con divisor positivo, el resto debe ser no negativo y menor que el divisor; si no, aún se puede aumentar el cociente.
- **Dividir entre cero.** La expresión $5:0$ no tiene resultado; no existe número que multiplicado por cero dé $5$.

## Conexiones

- [[02 - Jerarquía de operaciones]]: combina operaciones sin cambiar el orden convencional.
- [[03 - Números negativos y ley de los signos]]: amplía las operaciones a enteros negativos.
- [[04 - Propiedades de las operaciones]]: justifica reordenaciones y descomposiciones de cálculo.
- [[08 - Fracciones]] y [[09 - Números decimales]]: representan divisiones y amplían los procedimientos de cálculo.
- [[12 - Porcentajes]] y [[17 - Problemas de aplicación]]: traducen situaciones a operaciones y exigen comprobar si la respuesta encaja con el contexto.
