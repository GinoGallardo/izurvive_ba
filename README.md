# izurvive_ba

Mapa de práctica de la Ciudad de Buenos Aires, armado para parecerse al estilo de [iZurvive](https://www.izurvive.com/) (Chernarus): calles amarillas, edificios claros, grilla numerada y fichas con foto al hacer clic.

No es el mapa oficial del juego ni usa sus imágenes. Es un ejercicio para probar mapas en el navegador sobre datos reales de la ciudad.

![Mapa de la Comuna 1 con el pin de ubicación](docs/mapa.jpg)

## Para qué se hizo

La idea fue aprender a mostrar un mapa interactivo sin armar un backend: teselas vectoriales, datos de OpenStreetMap, un listado oficial de bomberos y un pin propio que se guarda en el navegador.

## Cómo está hecho

Todo vive en un solo HTML (`index.html`) más `data.js` y las fotos de `img/`.

1. Leaflet dibuja la vista, la grilla de 250 m, los íconos, la medición y el pin de ubicación.
2. MapLibre, a través de `maplibre-gl-leaflet`, carga el estilo vectorial Bright de OpenFreeMap.
3. Al cargar el estilo se repintan las capas: fondo gris, edificios claros, calles amarillas, agua celeste y parques verdes, para acercarse al look de Chernarus.
4. `data.js` trae los cuarteles de bomberos (datos abiertos de la Ciudad) y hospitales (consulta a Overpass, guardada en el archivo para que el mapa no dependa de que la API esté libre).
5. Autos, fauna y fuentes de agua se reparten con una semilla fija dentro de cada comuna, así no cambian de lugar al recargar.
6. Comisarías, subtes, trenes, parques y bebederos se piden a Overpass. Si el servicio no responde, bomberos, hospitales, autos y fauna siguen visibles. La respuesta se guarda en `localStorage` una semana.
7. El pin naranja usa el GPS del navegador o un clic en el mapa. Se puede arrastrar, renombrar y borrar. También queda en `localStorage`.

## Tecnologías

- HTML, CSS y JavaScript, sin framework ni build
- [Leaflet](https://leafletjs.com/) 1.9.4
- [MapLibre GL JS](https://maplibre.org/) 5.24
- [@maplibre/maplibre-gl-leaflet](https://github.com/maplibre/maplibre-gl-leaflet) 0.1.4
- [OpenFreeMap](https://openfreemap.org/) (teselas vectoriales, esquema OpenMapTiles)
- [OpenStreetMap](https://www.openstreetmap.org/) y la [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API)
- Geolocation API y `localStorage`

## Infraestructura

No hay servidor de aplicación ni base de datos. Es un sitio estático.

| Pieza | Dónde corre |
| --- | --- |
| Página, datos y fotos | Archivos de este repo. En local se sirven con `python -m http.server` |
| Librerías | CDN (`cdnjs`, `unpkg`) |
| Mapa de fondo | `tiles.openfreemap.org` |
| Datos en vivo | `overpass.openstreetmap.fr`, con respaldo en `overpass-api.de` y `overpass.private.coffee` |
| Código | GitHub |

El navegador habla directo con las teselas y con Overpass. Por eso hace falta abrir la página por HTTP (no hace falta un backend propio) y tener internet para el mapa de fondo.

## Cómo se usa

Desde la carpeta del proyecto:

```bash
python -m http.server 8765
```

Abrí [http://127.0.0.1:8765](http://127.0.0.1:8765).

Para compartirlo, importá el repo en [Vercel](https://vercel.com/) (framework **Other**, sin comando de build). El sitio es estático: no hace falta el `python` ni una base de datos. Vercel publica `index.html` en la raíz, con HTTPS, así el GPS del pin también puede pedir permiso. Las teselas y Overpass se piden desde el navegador, igual que en local.

- **Mapas**: cambia entre las 15 comunas. El hash queda como `#c1`, `#c14`, etc.
- **Casillas de la izquierda**: prenden y apagan parques, agua, trenes, subte, bomberos, comisarías, fauna, villas, autos y hospitales.
- **Clic en un ícono**: abre la ficha con foto, nombre y tipo.
- **📍**: marca tu ubicación. Si el GPS no está disponible, el próximo clic en el mapa deja el pin. Arrastralo para moverlo; en la ficha se le cambia el nombre o se quita.
- **📏**: mide una polilínea en metros.
- **🎯**: vuelve a encuadrar la comuna.
- **Números de abajo**: coordenadas en metros desde la esquina suroeste de la comuna. Un clic las copia.
- **Capas de arriba a la derecha**: iZurvive (el estilo vectorial), Calles, Topográfico o Satélite.

## Datos y licencia

- Mapa y puntos de OpenStreetMap: [ODbL](https://www.openstreetmap.org/copyright), vía OpenFreeMap y Overpass.
- Cuarteles y destacamentos: datos abiertos del Gobierno de la Ciudad de Buenos Aires (CC BY).
- Autos, fauna y pozos repartidos al azar, y las fotos de las fichas, son de práctica. No representan objetos reales en esa coordenada.
- iZurvive es una marca de sus autores. Este repo solo imita el estilo visual con fines de estudio.
