# ¿Dónde abrir la próxima sucursal de un gimnasio en CABA?

Análisis en Python que combina población y transporte público para recomendar en qué barrio de la Ciudad de Buenos Aires conviene abrir una sucursal.

**Resultado:** San Nicolás (70,02 puntos sobre 100), casi empatado con Monserrat (69,25). La Comuna 1 es la zona de mayor oportunidad.

![Índice de Oportunidad por barrio](img/ranking_barrios.png)

## Qué hace

1. **Limpia y controla** cuatro fuentes de datos: nulos, repetidos y totales.
2. **Ubica en su barrio** 90 estaciones de subte y 390 paradas de Metrobús a partir de sus coordenadas, con una función propia de punto en polígono.
3. **Calcula 10 indicadores** de demanda (población de 18 a 55 años) y conectividad (subte, Metrobús y líneas de colectivo).
4. **Arma un Índice de Oportunidad** de 0 a 100: 60 % demanda y 40 % conectividad.
5. **Prueba el resultado** con 12 combinaciones de pesos.

## Qué tan firme es la recomendación

San Nicolás queda primero en 8 de los 12 escenarios. En los otros 4, cuando el subte pesa igual que los demás transportes, gana Monserrat por muy poco.

![Índice según el peso de la demanda](img/sensibilidad.png)

## Limitaciones

- La demanda está medida por comuna, no por barrio: los barrios de una misma comuna comparten ese puntaje.
- No incluye competencia, precio de alquileres, seguridad ni circulación real de personas.

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
```

Abrí `analisis_gimnasio_caba.ipynb` en Jupyter y ejecutá todas las celdas. Los datos ya están en la carpeta `datos/` (ver `datos/LEEME.md`). En Google Colab, subí también esa carpeta.

## Herramientas

Python, pandas, NumPy, Matplotlib y Google Colab.

## Autoras

Sofía Grande e Iara Alfie. Trabajo Práctico de Taller de Programación II, Licenciatura en Negocios Digitales, UADE, noviembre de 2026.
