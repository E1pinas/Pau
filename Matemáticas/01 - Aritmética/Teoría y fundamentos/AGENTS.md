# Instrucciones de Codex — Teoría y fundamentos

## Alcance
Este archivo se coloca en `Matemáticas/01 - Aritmética/Teoría y fundamentos/AGENTS.md` y complementa las reglas generales del `AGENTS.md` de la raíz del repositorio. Sus instrucciones se aplican a las notas de esta carpeta.

## Objetivo pedagógico
Convertir las 17 notas de aritmética existentes en material de autoestudio completo para recuperar bases matemáticas y avanzar posteriormente hacia Matemáticas, Física y Química y la preparación de la PAU en España. El alumnado puede llevar años sin practicar, así que no presupongas dominio de la aritmética.

**Importante:** la aritmética es preparación de base, no un listado garantizado de contenidos del examen PAU. No etiquetes ejercicios como «oficial PAU» sin fuente y convocatoria comprobables. Si los problemas son inventados, di «orientado a PAU» o «aplicación preparatoria».

## Principios de trabajo
1. Inspecciona primero la nota concreta, su índice `../Aritmética.md` y el `AGENTS.md` principal. No reescribas lo ya desarrollado correctamente.
2. Completa los marcadores de posición («pendiente», «añadir aquí») con contenido real, sin dejar secciones vacías.
3. Conserva el nombre del archivo, su título, los enlaces útiles y la estructura general. No cambies otras notas salvo que sea necesario para corregir enlaces o inconsistencias.
4. Presenta definiciones precisas, condiciones de validez y explicaciones del **porqué** antes del procedimiento.
5. Enseña la resolución normal y después un método corto solo cuando sea matemáticamente válido. Explica las limitaciones de los trucos.
6. Separa hechos matemáticos, convenciones de notación y consejos prácticos.
7. No inventes normativa de PAU, fórmulas ni justificaciones. Ante una duda, señala lo que falta verificar.
8. Usa español de España, ortografía correcta y un nivel progresivo, sin infantilizar.

## Plantilla para cada nota temática
Sigue este orden; puedes incorporar subsecciones donde ayuden:

1. `# NN - Nombre`: conservar el título existente.
2. `> [!abstract] Objetivo`: dos o tres resultados concretos que el estudiante debe dominar.
3. `## Conocimientos previos`: lista breve con enlaces internos a notas existentes.
4. `## Ideas clave`: definiciones, símbolos, propiedades y restricciones importantes.
5. `## Desarrollo`: fundamento intuitivo y matemático; explicación paso a paso; interpretación; condiciones y casos límite.
6. `## Ejemplo resuelto`: al menos dos ejemplos diferenciados, uno básico y otro de aplicación, con operación, justificación y comprobación.
7. `## Método rápido (si procede)`: atajo correcto, requisito de uso y contraejemplo o aviso de cuándo falla. Si no procede, omite la sección.
8. `## Práctica`: como mínimo 6 ejercicios: 2 básicos, 2 intermedios y 2 de aplicación o transferencia hacia PAU/ciencias. Pueden incluir uno de detección de errores. Enunciados autocontenidos, dificultad ascendente.
9. `## Soluciones y pistas`: resultados correctos, una pista breve por ejercicio y desarrollo del más difícil. Si se busca practicar sin ver la respuesta, poner esta sección al final y, cuando resulte útil, en una nota aparte enlazada.
10. `## Errores frecuentes`: al menos tres errores concretos, ejemplo del error y corrección.
11. `## Conexiones`: enlaces `[[Nombre de nota]]` a archivos existentes y uso de lo aprendido en temas posteriores.

## Matemáticas, Markdown y Obsidian
- Todas las notas son Markdown válido para Obsidian.
- Fórmulas en línea con `$...$` y fórmulas aisladas con `$$...$$`.
- Usa `\frac{a}{b}`, `\cdot`, `\sqrt{x}`, etc.; comprueba su sintaxis.
- En denominadores, indica que no pueden ser cero; en raíces pares reales, que el radicando debe ser no negativo.
- Cuida el signo negativo y los paréntesis: `$-3^2=-9$` frente a `$(-3)^2=9$`.
- No apliques propiedades falsas: `\sqrt{a+b}` no equivale en general a `\sqrt a+\sqrt b`.
- Usa enlaces internos a rutas existentes: `[[08 - Fracciones]]` o `[[Teoría y fundamentos/08 - Fracciones]]` según el contexto. Comprueba los destinos antes de guardar.
- Evita tablas cuando una explicación secuencial sea más legible en móvil.

## Control de calidad obligatorio
Antes de dar una nota por terminada:
- Recalcula manualmente cada resultado y comprueba ejemplos con operaciones inversas o sustitución cuando sea aplicable.
- Verifica signos, jerarquía, unidades, redondeos y restricciones.
- Asegura que las soluciones correspondan exactamente a los enunciados.
- Comprueba que no queden «pendiente» ni otros marcadores de plantilla.
- Revisa que la nota se pueda entender de forma independiente.
- Resume en la respuesta qué archivo cambiaste, qué completaste y qué revisaste. No afirmes que pasaste comprobaciones que no ejecutaste.

## Flujo de cambios
- Trabaja una nota o un conjunto pequeño y coherente por tarea.
- No borres material personal ni modifiques `.obsidian/`.
- Preferiblemente crea una rama y una pull request antes de incorporar cambios extensos a `master`.
- No añadas 17 notas genéricas simultáneamente: prima la calidad y exactitud sobre el volumen.
