# Credits and data licences

The code and documentation are under the [MIT licence](LICENSE). The map data is not: it is built
from open data with its own terms, set out here.

## Map data: ODbL 1.0

The Nijmegen, Arnhem and Market Garden maps contain information from OpenStreetMap, which is made
available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
The map data derived from it is available under the same licence:

- `scenarios/*/source/map.generated.json`
- the `map` section of each historical `scenario.json`

If you share a changed version of that data, keep it under the ODbL and keep the credits below.
The synthetic test map uses no outside data and is under the MIT licence.

## Sources to credit

| Source | Used for | Credit |
| --- | --- | --- |
| [OpenStreetMap](https://www.openstreetmap.org/copyright) | Rivers, canals, and woodland in Germany | © OpenStreetMap contributors, ODbL 1.0 |
| 1e Bosstatistiek, 1938–42 | Woodland in the Netherlands | Staatsbosbeheer, Stichting Bosdata and the Rijksdienst voor het Cultureel Erfgoed |
| EU-DEM 25 m | Hex elevations | Copernicus Land Monitoring Service, European Union |
| Copernicus DEM GLO-30 | Relief in the 3D view | Produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved |

Screenshots and videos that show a historical map need the credit too. A short form:

> Map data © OpenStreetMap contributors; woodland: Staatsbosbeheer, Stichting Bosdata, RCE;
> elevation: Copernicus.

## History

Each scenario lists its sources under `provenance`, and the research notes in
[docs/research](docs/research) and [docs/research-arnhem](docs/research-arnhem) cite them point by
point. Copyrighted books and transcriptions are cited for facts only.
