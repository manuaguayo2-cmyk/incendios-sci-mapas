# Mapas de Chile para Incendios SCI

Mapas de relieve, vegetación, caminos, ríos y poblados de Chile, en cuadrículas de 1° × 1°. Los usa la aplicación Incendios SCI, que los baja desde aquí cuando el usuario lo pide y después trabaja sin señal.

**Si usas la aplicación, no necesitas bajar nada a mano:** elige tu zona o tu región dentro de ella.

## Qué hay

Los archivos están en [Releases](../../releases), una entrega por versión de los mapas. Cada cuadrícula lleva el nombre de su esquina suroeste (`S37W073` va de 37° a 36° sur y de 73° a 72° oeste) y tiene cuatro archivos:

| Archivo | Contenido |
|---|---|
| `…-dem.i16.zst` | Relieve |
| `…-comb.u8.zst` | Tipo de combustible |
| `…-fuente.u8.zst` | De dónde salió cada celda de combustible |
| `…-osm.geojson.zst` | Caminos, ríos y poblados |

`indice.json` trae el tamaño y el SHA-256 de cada archivo. Los `.zst` están comprimidos con Zstandard.

## Antes de usarlos

- **No son mapas oficiales** ni reemplazan la cartografía ni las instrucciones de los organismos de emergencia.
- El tipo de combustible es una **traducción supuesta** de la cobertura satelital de 2021, sin validar con CONAF ni en terreno. No incluye el catastro de CONAF.
- Pueden faltar caminos, ríos o poblados, o haber cambiado.
- Se entregan tal como están, sin garantía.

## Créditos y licencias

**Relieve: Copernicus DEM GLO-30.** © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved.

Datos adaptados (reproyectados y remuestreados): produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved.

Las organizaciones a cargo del programa Copernicus, por ley o por delegación, no asumen ninguna responsabilidad por el uso del Copernicus WorldDEM-30. Quien vuelva a distribuir este relieve, adaptado o no, debe mantener estos avisos y no dar a entender que esas organizaciones o Airbus lo respaldan. [Licencia](https://docs.sentinel-hub.com/api/latest/static/files/data/dem/resources/license/License-COPDEM-30.pdf).

**Combustible: ESA WorldCover 2021.** © ESA WorldCover project 2021 / Contains modified Copernicus Sentinel data (2021) processed by ESA WorldCover consortium. Licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Datos adaptados (remuestreados y reclasificados en tipos de combustible).

**Caminos, ríos y poblados: OpenStreetMap.** © colaboradores de OpenStreetMap. Datos adaptados (seleccionados y recortados), bajo la [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Si publicas algo derivado de ellos, mantén esta atribución y la misma licencia. Más en [openstreetmap.org/copyright](https://www.openstreetmap.org/copyright).
