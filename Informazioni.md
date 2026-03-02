# Tile server di Wikimedia Italia

## Stili disponibili

### Carto (italiano)

Localizzazione italiana di [OpenStreetMap Carto](https://github.com/gravitystorm/openstreetmap-carto), lo stile predefinito di OSM. Le etichette stradali, i nomi dei luoghi e altri testi sono visualizzati in italiano quando disponibili (oppure in inglese).

- **URL tile:** `https://tile.osmit.it/tiles/carto/{z}/{x}/{y}.png`
- **Copertura:** mondiale
- **Livelli di zoom:** 0–18

### Hiking (italiano)

Mappa topografica escursionistica con ombreggiatura, visualizzazione delle pendenze e curve di livello, derivata da dati DTM raster.

- **URL tile:** `https://tile.osmit.it/tiles/hiking/{z}/{x}/{y}.png`
- **Copertura:** Europa (limitata all'estensione dei dati DTM raster)
- **Livelli di zoom:** 0–18

> **Nota:** Le tile dello stile hiking italiano al di fuori dell'Europa non sono disponibili. Le richieste fuori area restituiscono un'immagine trasparente.

## Utilizzo

Nei seguenti esempi si può sostituire `carto` con `hiking` per lo stile hiking italiano.

### Leaflet

```javascript
// Carto (italiano)
L.tileLayer('https://tile.osmit.it/tiles/carto/{z}/{x}/{y}.png', {
  maxZoom: 18,
  attribution: '&copy; <a href="https://www.openstreetmap.org/">OpenStreetMap</a> contributors'
}).addTo(map);
```

Oltre a sostituire `carto` con `hiking` è possibile impostare dei limiti espliciti:

```javascript
// Escursionismo (italiano)
L.tileLayer('https://tile.osmit.it/tiles/hiking/{z}/{x}/{y}.png', {
  maxZoom: 18,
  attribution: '&copy; <a href="https://www.openstreetmap.org/">OpenStreetMap</a> contributors',
  bounds: L.latLngBounds(L.latLng(24.28, -55.96), L.latLng(72.30, 61.10))
}).addTo(map);
```

### MapLibre GL JS

```javascript
var map = new maplibregl.Map({
  style: {
    version: 8,
    sources: {
      'osmit-carto': {
        type: 'raster',
        tiles: ['https://tile.osmit.it/tiles/carto/{z}/{x}/{y}.png'],
        tileSize: 256,
        attribution: '&copy; <a href="https://www.openstreetmap.org/">OpenStreetMap</a> contributors'
      }
    },
    layers: [{
      id: 'osmit-carto',
      type: 'raster',
      source: 'osmit-carto'
    }]
  }
});
```

### OpenLayers

```javascript
new ol.layer.Tile({
  source: new ol.source.XYZ({
    url: 'https://tile.osmit.it/tiles/carto/{z}/{x}/{y}.png',
    attributions: '&copy; <a href="https://www.openstreetmap.org/">OpenStreetMap</a> contributors'
  })
});
```

### QGIS

1. Aprire **Layer → Aggiungi layer → Aggiungi tile XYZ**
2. Cliccare **Nuova connessione** e inserire:
   - **Nome:** OSMIT Carto (oppure Escursionismo)
   - **URL:** `https://tile.osmit.it/tiles/carto/{z}/{x}/{y}.png`
   - **Zoom massimo:** 18
3. Cliccare **OK**, poi **Connetti** e **Aggiungi**

### uMap

1. Cliccare **Modifica impostazioni mappa** (icona ingranaggio)
2. In **Tilelayer personalizzato**, inserire:
   - `https://tile.osmit.it/tiles/carto/{z}/{x}/{y}.png`

## Attribuzione

Tutte le tile sono basate su dati [OpenStreetMap](https://www.openstreetmap.org/), © contributori di OpenStreetMap. Lo stile hiking italiano include layer raster derivati da DTM (ombreggiatura, pendenze, curve di livello) da Copernicus.

## Uso corretto

Questo è un server tile comunitario gestito da [Wikimedia Italia](https://www.wikimedia.it/). Si prega di utilizzarlo responsabilmente:

- Memorizzare le tile in cache locale quando possibile
- Evitare il download massivo o lo scraping
- Per un uso intensivo, considerare l'installazione di una propria istanza, come descritto nel file README.md