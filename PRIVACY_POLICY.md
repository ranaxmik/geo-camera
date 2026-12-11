# Privacy Policy — Geo Location Camera

_Last updated: 2026-12-11_

Geo Location Camera ("the app") takes photos and prints the place, map, weather and time on them.
This policy explains what the app does with your data.

## Summary

- No ads. No analytics. No tracking. No accounts. No in-app purchases.
- Your photos stay on your device. They are never uploaded by the app.
- To look up your address, a map picture and the weather, the app sends your **current coordinates** to the public services listed below.

## Data the app uses

| Data | Why | Where it goes |
|---|---|---|
| Camera | Take photos | Stays on device |
| Precise / approximate location | Print address, coordinates, altitude and map on the photo | Used on device; coordinates are also sent to the services below |
| Photos | Saved to your gallery (Pictures/GeoCamera) | Stays on device; shared only when **you** tap Share |
| App settings (banner position, map style, language…) | Remember your choices | Stays on device |

The app reads your location **only while it is open** (no background location).

## Third-party services that receive your coordinates

The app has no server of its own. To build the photo banner it contacts:

1. **Android system geocoder / OpenStreetMap Nominatim** (`nominatim.openstreetmap.org`) — turns coordinates into an address. Receives: coordinates, your device language, standard network metadata (IP address).
2. **Open-Meteo** (`api.open-meteo.com`) — current weather for your coordinates. Receives: coordinates, IP address.
3. **Map tile servers** — OpenStreetMap (`tile.openstreetmap.org`), CARTO (fallback), OpenTopoMap (terrain), Esri World Imagery (satellite). Receive: the map tile numbers around your position (which approximate your location) and your IP address.

These services have their own privacy policies. The developer does not receive or store any of this data.

## Photo metadata

If you enable "Write GPS to photo EXIF", your photos contain your coordinates in their metadata. Turn it off in Settings if you plan to share photos publicly. Printed location text on the photo is always part of the image.

## Children

The app is not directed at children and collects no personal data from anyone.

## Data deletion

The app stores nothing on any server, so there is nothing to delete remotely. Uninstalling the app removes its settings. Photos remain in your gallery until you delete them (the in-app viewer has a Delete button).

## Changes

If this policy changes, the date above will be updated.

## Contact

Questions or requests: open an issue at https://github.com/ranaxmik/geo-camera/issues
