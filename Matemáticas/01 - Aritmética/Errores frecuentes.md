# Errores frecuentes de aritmética

Registrar el error, su causa y una estrategia concreta para detectarlo.

## Errores por tema

- [[Teoría y fundamentos/02 - Jerarquía de operaciones]]
- [[Teoría y fundamentos/03 - Números negativos y ley de los signos]]
- [[Teoría y fundamentos/08 - Fracciones]]
- [[Teoría y fundamentos/10 - Potencias]]
- [[Teoría y fundamentos/11 - Raíces y radicales]]
- [[Teoría y fundamentos/06 - Mínimo común múltiplo]]
- [[Teoría y fundamentos/07 - Máximo común divisor]]

## Plantilla

### Error

- **Ejemplo incorrecto:**
- **Por qué parece plausible:**
- **Corrección:**
- **Cómo detectarlo:**

## Mínimo común múltiplo y máximo común divisor

### Intercambiar exponentes máximos y mínimos

- **Ejemplo incorrecto:** para $12=2^2\cdot3$ y $18=2\cdot3^2$, afirmar M.C.D.$=2^2\cdot3^2$.
- **Por qué parece plausible:** se recuerdan los factores, pero se intercambia qué exponente cabe en ambos números.
- **Corrección:** M.C.D.$=2\cdot3=6$; m.c.m.$=2^2\cdot3^2=36$.
- **Cómo detectarlo:** el M.C.D. debe dividir a cada número y no superar al menor.

### Omitir primos exclusivos al calcular el m.c.m.

- **Ejemplo incorrecto:** m.c.m.$(8,15)=1$ por no tener factores comunes.
- **Por qué parece plausible:** se aplica al m.c.m. la regla del M.C.D.
- **Corrección:** $8=2^3$, $15=3\cdot5$; m.c.m.$=2^3\cdot3\cdot5=120$.
- **Cómo detectarlo:** el m.c.m. debe ser divisible por todos los números iniciales.

### Multiplicar siempre los números para hallar el m.c.m.

- **Ejemplo incorrecto:** declarar que m.c.m.$(12,18)=216$ porque $12\cdot18=216$.
- **Por qué parece plausible:** el producto sí es múltiplo común.
- **Corrección:** $216$ no es el mínimo; el m.c.m. es $36$.
- **Cómo detectarlo:** busca con factores primos o múltiplos si existe un múltiplo común menor.

### Elegir solo por una palabra del enunciado

- **Ejemplo incorrecto:** usar m.c.m. cada vez que aparezca “coincidir”, aunque no haya periodos fijos.
- **Por qué parece plausible:** las coincidencias periódicas se resuelven con múltiplos comunes.
- **Corrección:** verifica que los sucesos se repiten con intervalos constantes y comienzo común; si no, construye otro modelo.
- **Cómo detectarlo:** explica qué representa cada número y la unidad del resultado.

### Calcular con unidades distintas

- **Ejemplo incorrecto:** hallar el M.C.D. de $2,4$ metros y $360$ centímetros como si fueran medidas en una misma unidad.
- **Por qué parece plausible:** se atiende a los valores numéricos y se omiten las unidades.
- **Corrección:** convierte $2,4$ m en $240$ cm; M.C.D.$(240,360)=120$ cm.
- **Cómo detectarlo:** anota y unifica las unidades antes de aplicar divisibilidad.
