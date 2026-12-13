# Euromillón con cabeza

App web personal (`index.html` + `historico.json`, tipografía Plus Jakarta Sans
de Google Fonts), para generar combinaciones de Euromillones con estadísticas históricas y mostrar el histórico
público de jugadas. Publicada en https://jjomusic.github.io/Euromillon/

## Qué hace

- **Generador**: crea 2 combinaciones (5 números del 1 al 50 y 2 estrellas del 1
  al 12) con muestreo ponderado según las frecuencias históricas de diciembre de
  2026 (2.006 sorteos desde 2004; estrellas desde 2016). Tres estrategias:
  - **Calientes**: favorece los números que más han salido.
  - **Fríos**: favorece los que menos han salido.
  - **Equilibrada**: pesos suavizados y rechazo de patrones muy jugados (todos
    los números de cumpleaños, secuencias largas, poca variedad de decenas).
- Cada combinación se puede **copiar** (también las dos a la vez) y hay un
  botón para jugar en la web oficial de
  [Loterías y Apuestas](https://www.loteriasyapuestas.es/es/jugar/euromillones).
- **Estadísticas históricas**: números y estrellas calientes y fríos.
- **Histórico de jugadas** (solo lectura): carga `historico.json` y muestra el
  resumen (gastado, ganado, balance y sorteos jugados) y cada sorteo con su
  bote, la combinación ganadora, las combinaciones jugadas con los aciertos
  resaltados, la categoría y el premio.

## Flujo de juego

Solo se juega cuando el bote llega a **30 millones de euros**. Muse vigila el
bote antes de cada sorteo (martes y viernes); si llega a esa cifra, genera dos
combinaciones y se las pasa a Juanjo, que las juega y paga en la web oficial.
Tras el sorteo, Muse comprueba el resultado oficial, le avisa y actualiza
`historico.json` en este repositorio, que es público.

## Cómo publicarla con GitHub Pages

1. En el repositorio, ve a **Settings → Pages**.
2. En *Build and deployment*, elige **Deploy from a branch**.
3. Selecciona la rama **main** y la carpeta **/root**, y guarda.
4. En un minuto la app estará en `https://jjomusic.github.io/Euromillon/`.

## Aviso

Las estadísticas describen el pasado, no predicen el futuro: cada combinación
tiene la misma probabilidad (1 entre 139.838.160 para el bote). Juega solo lo
que puedas permitirte.
