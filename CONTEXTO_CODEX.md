# Contexto de trabajo para Codex — Repositorio PAU

## Propósito
Este repositorio es una base personal de conocimientos en Obsidian, sincronizada con GitHub, para recuperar fundamentos y estudiar progresivamente Matemáticas, Física y Química de cara a la PAU en España.

No es un proyecto de software. El contenido principal son notas educativas Markdown, no código. Codex debe actuar como profesor riguroso, editor técnico y mantenedor del repositorio.

## Perfil de aprendizaje
La persona que estudia lleva tiempo sin practicar algunas materias y necesita retomar desde cero cuando haga falta. Prefiere: teoría clara, comprensión del fundamento, ejemplos paso a paso, métodos eficientes con condiciones de uso, errores frecuentes, ejercicios progresivos y soluciones verificadas. No se debe dar por comprendido un tema simplemente por leer la explicación.

## Arquitectura actual
- `AGENTS.md`: instrucciones generales para agentes.
- `Matemáticas/01 - Aritmética/Aritmética.md`: índice y lista de progreso.
- `Matemáticas/01 - Aritmética/Teoría y fundamentos/`: 17 notas numeradas de operaciones básicas a problemas de aplicación.
- `Matemáticas/01 - Aritmética/Ejercicios resueltos.md`: recopilación de ejercicios guiados.
- `Matemáticas/01 - Aritmética/Ejercicios propuestos.md`: práctica autónoma.
- `Matemáticas/01 - Aritmética/Errores frecuentes.md`: registro de fallos típicos.
- `Matemáticas/01 - Aritmética/Fórmulas.md`, `Métodos de resolución.md` y `Trucos y atajos.md`: material de consulta.

## Prioridades
1. Completar, sin sustituir el esquema existente, las notas de teoría con contenido riguroso.
2. Añadir ejercicios con soluciones revisadas y nivel creciente.
3. Mantener el índice y los enlaces internos coherentes.
4. Cuando existan errores detectados durante el estudio, agregarlos a `Errores frecuentes.md` con explicación.
5. Ampliar a álgebra, física y química solo en tareas separadas y cuando tenga sentido curricular.

## Reglas de edición
- Lee el `AGENTS.md` raíz y los `AGENTS.md` más cercanos antes de modificar contenido.
- Inspecciona los archivos involucrados, trabaja con cambios acotados y conserva lo que ya sea correcto.
- No inventes ejercicios oficiales de PAU ni atribuciones a convocatorias.
- No modifiques configuración de Obsidian, ni elimines archivos sin permiso.
- Si hay una discrepancia matemática, corrígela con una justificación explícita.
- Usa español y LaTeX compatible con Obsidian.
- Tras cada tarea, informa de archivos cambiados, ejemplos incorporados, comprobaciones y limitaciones.

## Cómo pedir tareas a Codex
Usa peticiones específicas con archivo, resultado esperado y criterio de aceptación. Ejemplo:

> Lee `AGENTS.md`, `CONTEXTO_CODEX.md` y las instrucciones de la carpeta `Matemáticas/01 - Aritmética/Teoría y fundamentos`. Completa `01 - Operaciones básicas.md`, reemplazando los marcadores de posición por teoría precisa, 2 ejemplos resueltos, 6 ejercicios progresivos, soluciones comprobadas y errores frecuentes. Conserva su estructura y los enlaces. No cambies archivos ajenos al tema. Abre una pull request con un resumen de lo realizado.

## Criterio de finalización
Una nota está lista cuando: desarrolla el fundamento, muestra un procedimiento justificable, contiene práctica útil, sus soluciones son coherentes y no quedan espacios de plantilla.
