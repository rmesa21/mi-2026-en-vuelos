# Mi 2026 en vuelos

Wrapped de vuelos gratis, sin registro y sin servidor: apuntas tus vuelos (fecha, origen, destino, aerolínea) y genera 8 tarjetas verticales de 1080×1920 para compartir: kilómetros, vueltas al mundo, sellos de aerolíneas, países, mapa y récords.

Todo es un único `index.html`. Los vuelos se guardan solo en el `localStorage` del navegador.

## Publicar en GitHub Pages

1. Crea un repositorio y sube `index.html`, `README.md` y `LICENSE`.
2. En el repositorio: Settings → Pages → Source: «Deploy from a branch», rama `main`, carpeta `/ (root)`.
3. En un minuto estará en `https://TU_USUARIO.github.io/NOMBRE_DEL_REPO/`.

## Qué calcula (y sus límites)

- Distancia: círculo máximo entre aeropuertos. La ruta real suele ser algo más larga.
- Horas en el aire: estimación (distancia a ~820 km/h más 27 min por vuelo).
- Países: los de los aeropuertos usados, incluidas las escalas.

## Datos

- Aeropuertos: [OurAirports](https://ourairports.com/data/) (dominio público), solo los que tienen código IATA.
- Mapa: Natural Earth 110m (dominio público).
- Aerolíneas: lista incluida a mano (más de cien). Si escribes otra, se acepta igualmente.
