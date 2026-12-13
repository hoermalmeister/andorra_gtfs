# Andorra GTFS Feed 🇦🇩

Automatically generated GTFS data for night and day bus routes in Andorra (Mou-te). The feed is automatically updated every Sunday.

## Local test with MOTIS

`motis/` contains a script that runs a local [MOTIS 2](https://github.com/motis-project/motis) routing server on this feed: it downloads MOTIS, the OpenStreetMap extract of Andorra from Geofabrik and the current `andorra_gtfs.zip`, writes `config.yml` and starts the server.

```powershell
# Windows
powershell -ExecutionPolicy Bypass -File motis\run.ps1
powershell -ExecutionPolicy Bypass -File motis\run.ps1 -RtUrl https://<railway-domain>/trip_updates.pb
```

```bash
# Linux / macOS
./motis/run.sh
RT_URL=https://<railway-domain>/trip_updates.pb ./motis/run.sh
```

Then open http://localhost:8080. Everything is stored in `motis/work/` (ignored by git). MOTIS uses GTFS-RT **Trip Updates** only (vehicle positions are ignored), so pass the `trip_updates.pb` URL. Stops outside Andorra have no street network in this extract, so walking legs there are limited.

### MOTIS on Railway (web)

`motis/Dockerfile` + `motis/start.sh` run MOTIS as a public web service: on start it downloads the map and the current GTFS, imports them and serves the web UI and API. Every 6 hours it checks for a new GTFS and re-imports only the timetable.

Railway cannot reach download.geofabrik.de, so the **Update OSM extract for MOTIS** workflow republishes the Andorra extract as the release asset `osm/region.osm.pbf` (monthly).

0. **Actions → Update OSM extract for MOTIS → Run workflow** once before the first deploy.
1. In your Railway project: **+ New → GitHub Repo → `andorra_gtfs`**.
2. **Variables**: `RAILWAY_DOCKERFILE_PATH` = `/motis/Dockerfile`, `PORT` = `8080`, optionally `RT_URL` = `https://<realtime-domain>/trip_updates.pb`.
3. **Volume**: attach a volume mounted at `/data`.
4. **Settings**: no healthcheck; Watch Paths `/motis/**` so weekly data commits do not rebuild the image.
5. **Networking → Generate Domain** (port 8080).

## License

This data is provided under the **CC BY-NC-SA 4.0** license.

[![CC BY-NC-SA 4.0](https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
