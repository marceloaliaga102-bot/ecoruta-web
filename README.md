# EcoRuta — versión web

**Demo en vivo:** https://ecoruta-web.vercel.app/

Port completo de la app Android **EcoRuta** (APK `ecoruta-optimizada.apk`) a una aplicación web instalable. Calcula alternativas de movilidad para tus trayectos en Lima y las compara por **tiempo, costo y emisiones estimadas de CO₂**, usando estaciones y tarifas verificadas.

## Funciones incluidas

- **Inicio** con explicación de la app, fórmulas, fuentes de tarifas y cobertura.
- **Adónde vas**:
  - Búsqueda de destinos reales con sugerencias de OpenStreetMap (Nominatim).
  - Atajos a Plaza Mayor, UNMSM y Miraflores.
  - Ubicación GPS real como origen, con bridge nativo para la APK y `navigator.geolocation` para la web.
  - Mapa interactivo Leaflet/OpenStreetMap: toca para fijar destino y arrastra el marcador.
  - Cálculo de distancia y tiempo reales de caminata y bicicleta con OSRM.
  - Opción de ida y vuelta.
  - Tarjetas comparativas: caminata, bicicleta, Metro de Lima L1, Metropolitano y corredor complementario.
  - Verificación de cobertura con estaciones reales de OpenStreetMap.
- **Recomendaciones**: mejor opción según puntaje ponderado 40/30/30 (tiempo, costo, CO₂), explicación del porqué y alternativas.
- **Guía rápida de 7 pasos** (la misma de la app Android) con spotlight, Omitir y Siguiente; se guarda en `localStorage`.
- **Navegación inferior** Inicio / Adónde vas / Recomendaciones, con URLs (`#inicio`, `#adonde`, `#recomendaciones`).
- **PWA instalable**: manifest, iconos, service worker y funcionamiento offline de la interfaz.
- **Diseño responsive** para móvil y escritorio, con soporte de safe areas.

## Stack

- HTML, CSS y JavaScript sin build step.
- [Leaflet 1.9.4](https://leafletjs.com/) local (sin CDN).
- [Nominatim](https://nominatim.openstreetmap.org/) para geocodificación.
- [OSRM](https://routing.openstreetmap.de/) para rutas peatonales y en bicicleta.
- [OpenStreetMap](https://www.openstreetmap.org/copyright) para teselas y datos de estaciones.

## Estructura

```
index.html               Aplicación completa (UI + lógica)
manifest.webmanifest     Metadatos PWA
sw.js                    Service worker
vercel.json              Cabeceras y configuración de Vercel
icon-*.png, logo*.png    Iconos y marca
vendor/leaflet/          Leaflet local + imágenes de marcadores
```

## Desarrollo local

Al ser un sitio estático, basta con servirlo por HTTP (la geolocalización requiere un contexto seguro o `localhost`):

```bash
npx serve .
# o
python -m http.server 8080
```

Abre `http://localhost:8080`.

## Despliegue en Vercel

La versión de producción está desplegada en **https://ecoruta-web.vercel.app/** y conectada al repositorio [`marceloaliaga102-bot/ecoruta-web`](https://github.com/marceloaliaga102-bot/ecoruta-web): cada push a `main` genera un nuevo despliegue.

El proyecto no necesita build. En Vercel:

1. Importa el repositorio de GitHub.
2. Framework preset: **Other**.
3. Build command: vacío. Output directory: `.` (raíz).
4. Deploy.

También se puede desplegar desde la CLI:

```bash
npx vercel --prod
```

## Datos y límites

- Los tiempos de transporte público son orientativos: distancia ÷ velocidad promedio + espera. No incluyen tráfico en vivo.
- Caminata y bicicleta usan rutas reales de OSRM sobre OpenStreetMap.
- El costo y el CO₂e se muestran por pasajero para todo el trayecto.
- Los factores de CO₂e provienen de flotas del Reino Unido (DEFRA) y son proxies, no cifras oficiales de Lima.
- Solo se recomienda un medio si hay estaciones verificadas cerca del origen y del destino.
- Tarifas: Metro Línea 1 S/ 1.50 y Metropolitano S/ 3.20 (ATU, oct. 2026).
- Estaciones verificadas con OpenStreetMap al 18 nov. 2026.
- La recomendación es una guía con datos publicados; no es un itinerario en tiempo real.

Proyecto académico de movilidad sostenible · Lima, Perú.
