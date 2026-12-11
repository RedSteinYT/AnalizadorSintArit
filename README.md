# Analizador sintáctico de expresiones aritméticas

Analizador **descendente recursivo** que valida una expresión aritmética, calcula su valor y dibuja su **árbol de derivación** paso a paso. Todo corre en el navegador, sin instalar nada.

**[▶ Probarlo en línea](https://redsteinyt.github.io/AnalizadorSintArit/)**

![JavaScript](https://img.shields.io/badge/JavaScript-puro-F7DF1E?logo=javascript&logoColor=black)
![Sin dependencias](https://img.shields.io/badge/dependencias-ninguna-5ee08a)

<!-- Pon aquí una captura: guarda una imagen del árbol como docs/arbol.png y descomenta la línea de abajo. -->
<!-- ![Árbol de derivación](docs/arbol.png) -->

## Qué hace

- **Analizador léxico:** separa la entrada en números (enteros y decimales), identificadores, operadores `+ - * / ^` y paréntesis.
- **Analizador sintáctico:** una función por cada no terminal de la gramática, sin recursión por la izquierda.
- **Semántica:** calcula el resultado mientras analiza y respeta la precedencia de operadores.
- **Traza de derivación:** muestra cada expansión de la gramática y cada cálculo intermedio.
- **Árbol interactivo:** se abre en una ventana con zoom (botones o rueda del ratón) y se puede arrastrar.
- **Errores claros:** si la expresión no es válida, dice qué token esperaba y cuál encontró.
- **Tema claro y oscuro**, que se recuerda entre visitas.

## Gramática

```
E  → T E'
E' → + T E' | - T E' | ε
T  → P T'
T' → * P T' | / P T' | ε
P  → F P'
P' → ^ F P' | ε
F  → ( E ) | num | id
```

`+ -` tienen la menor precedencia, luego `* /` y por último `^`. Un identificador se acepta en la sintaxis y vale 0 en el cálculo.

## Ejemplo

Entrada: `(8-2)-(4-1)` → resultado `3`, con su traza y su árbol.

## Ejecutarlo en local

```bash
git clone https://github.com/RedSteinYT/AnalizadorSintArit.git
cd AnalizadorSintArit
# abre index.html en el navegador
```

## Estructura

```
index.html   interfaz: entrada, traza, resultado y ventana del árbol
parser.js    analizador léxico, sintáctico y semántico, árbol y zoom
style.css    estilos y temas claro y oscuro
```

---

Proyecto de curso, Escuela Profesional de Ingeniería de Software, UNMSM · 2026.
Autor: Luis Alejandro Castro Contreras ([@RedSteinYT](https://github.com/RedSteinYT)).
