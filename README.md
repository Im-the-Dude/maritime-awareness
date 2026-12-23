# GLASS AIS – vessel movements on a globe

Interactive globe of space-based AIS ship reports (Sep 2016 – Jun 2017) received by the GLASS
Maritime Awareness Payload, with the ISS ground track and its AIS radio horizon.

* Play / pause, speed control, clickable timeline, UTC time code
* Drag to rotate, scroll / pinch / double-click to zoom, Globe or Flat map
* Ships glide between satellite fixes; hover or tap for vessel details, click for the full track
* Data: CRC-validated, de-duplicated, GPS-to-UTC corrected AIVDM; Nov 22 – Dec 31 2016 comes from the
  original processed output (no raw signal files survive for those days) and is marked as such
* Ship positions are thinned to at most one fix per vessel per 20 minutes to keep the download small
* GLASS spectrum-survey playback: pick a recording to jump to its ISS pass at real-time speed, with a ribbon
  along the ISS ground track coloured by AIS channel level each second and a scrolling waterfall
  (`data/surveys/`: a small index, plus one file per recording loaded only when it is picked); the waterfall
  pops out (⧉) into a window you can drag and resize, full screen on phones, with a sharper waterfall
  (`<id>_hi.js`, loaded only when popped out), and *Exit survey* restores normal playback
* Outlier fixes (outside the ISS's AIS footprint, or > 60 kn to and from both neighbours) were removed before
  publishing; trails show only the movement within the chosen trail time
* GLASS Data Log: its checked ship positions are merged into the tracks where the AIVDM files have no fix
  for that ship and second (the info panel names the source and virtual radio); positions with no ship ID
  can be shown as small squares coloured by virtual radio (`data/datalog_unid.js`, loaded only when that
  toggle is switched on), and a virtual-radio (VR 0-7) filter applies to both

The site is fully static (no build step, no server code). Total size is about the sum of `data/` + `lib/`.

## Publish on GitHub Pages

1. On github.com create a new **public** repository (e.g. `ais-globe`), without a README.
2. From this folder (the one containing `index.html`):

   ```
   git init
   git add .
   git commit -m "AIS globe viewer"
   git branch -M main
   git remote add origin https://github.com/<your-user>/ais-globe.git
   git push -u origin main
   ```

   (The browser "upload files" page also works: every file here is well under its 25 MB limit.
   Drag in the *contents* of this folder, including the `data` and `lib` folders.)
3. In the repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   Branch **main**, folder **/ (root)**, Save.
4. After a minute or two the site is live at `https://<your-user>.github.io/ais-globe/`.

## Try it locally first

The page fetches its data, so it must be served over http (double-clicking `index.html` will not work):

```
python -m http.server 8000
```

then open <http://localhost:8000/>.

## Credits

Map: Natural Earth via world-atlas. Satellite view (loaded only when selected): EOxCloudless https://cloudless.eox.at by EOX IT Services GmbH (Contains modified Copernicus Sentinel data 2024), CC BY-NC-SA 4.0 (non-commercial use), tiles via EOX::Maps (https://maps.eox.at); backdrop NASA Blue Marble Next Generation (Reto Stöckli, NASA Earth Observatory; public domain). Libraries: d3, topojson-client (ISC, see `lib/LICENSES.txt`).
ISS elements: Space-Track.org via IAU CPS SatChecker, propagated with SGP4.
Predicted sea routes (optional, off by default): searoute-py / Marnet network (Eurostat SeaRoute) and Natural Earth land; estimates, not recorded data.
