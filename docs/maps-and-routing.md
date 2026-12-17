# Maps, routes, and ETA

The described RouteMe map and transport functionality includes the following.

## Map display

- Street, Satellite, and Terrain layers.
- OpenStreetMap and MapTiler services.
- Place search.
- Full-screen map mode.
- Street and landmark labels.

## Route management

- Community Admins can place stops on a map.
- Route paths can be snapped to roads.
- Alternative route suggestions can be shown.
- Routes and transport points are managed as separate entities.

## ETA and route progress

The described ETA approach estimates arrival using remaining route distance and estimated average speed. The project also describes sequential stop completion and a detour path when a vehicle goes off-route.

ETAs are approximate and may be affected by GPS freshness, route quality, traffic, and speed estimates. Do not present an estimate as a guaranteed arrival time.

## Services named in the project

- `flutter_map`
- OpenStreetMap
- MapTiler
- OSRM
- Nominatim

Check the current terms, attribution requirements, service limits, and deployment configuration for each provider before public release.
