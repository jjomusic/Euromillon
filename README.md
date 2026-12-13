# Euromillón con cabeza

App web personal, en un solo archivo (`index.html`, sin dependencias), para generar
combinaciones de Euromillones con estadísticas históricas y llevar el historial
de jugadas.

## Qué hace

- **Generador**: crea 2 combinaciones (5 números del 1 al 50 y 2 estrellas del 1
  al 12) con muestreo ponderado según las frecuencias históricas de diciembre de
  2026 (2.006 sorteos desde 2004; estrellas desde 2016). Tres estrategias:
  - **Calientes**: favorece los números que más han salido.
  - **Fríos**: favorece los que menos han salido.
  - **Equilibrada**: pesos suavizados y rechazo de patrones muy jugados (todos
    los números de cumpleaños, secuencias largas, poca variedad de decenas).
- Cada combinación se puede **copiar** y tiene un botón para jugarla en la web
  oficial de [Loterías y Apuestas](https://www.loteriasyapuestas.es/es/jugar/euromillones).
- **Historial**: guarda las combinaciones jugadas por fecha de sorteo (martes y
  viernes), con coste (2,50 €), estrategia y marca de pagada. Al introducir la
  combinación ganadora y el premio, calcula los aciertos y la categoría de cada
  jugada, y muestra el resumen: gastado, ganado, balance y sorteos jugados.
- Los datos se guardan en el `localStorage` del navegador (clave
  `euromillon-jugadas`): no hay servidor ni cuenta, y el historial vive en el
  dispositivo donde se usa la app.

## Cómo publicarla con GitHub Pages

1. En el repositorio, ve a **Settings → Pages**.
2. En *Build and deployment*, elige **Deploy from a branch**.
3. Selecciona la rama **main** y la carpeta **/root**, y guarda.
4. En un minuto la app estará en
   `https://jjomusic.github.io/euromillon-con-cabeza/`.

## Aviso

Las estadísticas describen el pasado, no predicen el futuro: cada combinación
tiene la misma probabilidad (1 entre 139.838.160 para el bote). Juega solo lo
que puedas permitirte.
