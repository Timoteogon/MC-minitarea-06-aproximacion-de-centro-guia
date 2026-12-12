# Minitarea 6: la aproximación de centro guía

Minitarea 6 de Mecánica Celeste (2026-2), Universidad de Antioquia, profesor Jorge I. Zuluaga. Autor: Mateo Chavarria Gonzalez.

Se pone a prueba la aproximación de centro guía: la posición de un cuerpo en una órbita elíptica de excentricidad $e$ se obtiene combinando dos movimientos con el mismo movimiento medio, el de un punto $G$ (el centro guía) sobre una circunferencia centrada en el foco y el del cuerpo sobre una elipse alrededor de $G$. Se compara con la solución exacta de Kepler y se estudia cómo crece el error con la excentricidad.

## Qué hace

1. Calcula la trayectoria aproximada con el centro guía y la elipse rotada al sistema inercial, y la grafica junto a la circunferencia de $G$.
2. Anima el movimiento con `celluloid`.
3. Resuelve la ecuación de Kepler con `pymcel` y obtiene la trayectoria exacta.
4. Calcula el error entre las dos posiciones en cada instante, para $e = 0.1$ y para diez valores de $e$ entre 0.05 y 0.5.

## Resultado

| Excentricidad | Error máximo (en unidades de $a$) |
|---|---|
| 0.05 | 0.0025 |
| 0.1 | 0.0100 |
| 0.5 | 0.25 |

El error se anula en el periapsis y en el apoapsis ($M = 0, \pi, 2\pi$), es máximo cerca de $M = \pi/2$ y $3\pi/2$, y su máximo es cercano a $e^2$, consistente con una aproximación de primer orden en $e$.

## Contenido

| Archivo | Qué es |
|---|---|
| `La_aproximacion_de_centro_guia.ipynb` | Notebook de la minitarea. |
| `LICENSE` | Licencia MIT. |

## Cómo correrlo

Se escribió y corrió en Google Colab. Abre el notebook y ejecuta las celdas en orden; la primera instala `pymcel` y `celluloid`. NumPy, Matplotlib y Plotly ya vienen en Colab. La animación tarda un rato en generarse.

## Fuentes

- [pymcel](https://pypi.org/project/pymcel/), la librería del curso, para resolver la ecuación de Kepler.
- Murray y Dermott (1999), *Solar System Dynamics*, Cambridge University Press, para la aproximación de centro guía.
- Enunciado, presentaciones y notebooks de clase del curso (prof. Zuluaga).

## Uso de IA

Se usó Claude (Anthropic) como asistente para entender la derivación, depurar el código, escribir la animación y la gráfica de plotly. Los detalles están en la declaración del notebook.

## Licencia

MIT, © 2026 Mateo C. Gonzalez. Ver [`LICENSE`](LICENSE).
