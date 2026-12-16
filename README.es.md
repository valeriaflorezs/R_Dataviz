# Entregables de visualización de datos en R

[English](README.md) · **Español**

Ejercicios de manipulación y visualización de datos en R, publicados como libro Bookdown para el curso de Visualización de Datos de la Universidad del Norte.

## Contenido

| Ejercicio | Datos | Qué cubre |
|---|---|---|
| 1 | Incendios forestales (`StudyArea.csv`) | Filtrar incendios de Idaho, seleccionar y renombrar columnas, agrupar por causa y año, sumar acres quemados y graficar los totales |
| 2 | Atletas olímpicos (`athlete_events.csv`) | Medallas de 2016 en los cinco deportes principales: conteo, distribución de edad de los ganadores, equipos con más medallas por deporte y peso promedio por deporte y sexo |
| 3 | Población por estado de EE. UU. (`us_state_population.tsv`) | Datos ordenados: recopilación, distribución, separación y unión |
| 4 | Incendios forestales (`StudyArea.csv`) | Ejercicio de clase: histograma de acres quemados con `ggplot()` (ancho de celda 500), con fuerte sesgo a la derecha |

## Tecnologías

R · Bookdown · readr · dplyr · tidyverse · ggplot2 · plotly · reactable

## Cómo ejecutarlo

Abre el proyecto en RStudio y ejecuta `bookdown::render_book("index.Rmd")`. El libro se genera en `docs/` (listo para GitHub Pages).

## Autoras

- **Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
- Katherin Barrera López
