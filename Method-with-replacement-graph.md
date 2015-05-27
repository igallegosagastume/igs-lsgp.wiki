In this method, when a collision ocurrs at row-column (r,c), the algorithm seeks to free an element from the current row, that is also available in column c. It constructs a graph of possible replacement for every position in the row (per column). A chain of replacements take place until the selected element is freed and there are no repetitions in the row. Example:

\begin{verbatim}
          disp. col 5=[1,2,3,5]
3 1 5 2 0 4
2 3 4 1 5 0
4 5 2 3 1      disp. fila=[0]
\end{verbatim}

En este caso, los $x_i$ serían sólo: $x_1=0$ y los $y_j$ serían $1,2,3,5$. Como se ve, al ser estos conjuntos disjuntos, hay una colisión. En este punto se construye un grafo de reemplazos de la siguiente manera:

\begin{verbatim}
columna j | posibles reemplazos:
    0   --> [0,1,5]
    1   --> [0,2,4]
    2   --> [0,1,3]
    3   --> [0,4,5]
    4   --> [2,3,4]
    5   --> [1,2,3,5]
\end{verbatim}