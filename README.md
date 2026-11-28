# حَدَق Hadaq: Spring Boot backend (owner: Turki)

The Hadaq hub API rewritten in Spring Boot (Java 21) on MySQL/MariaDB (`hadaq_db`). It is a drop-in
replacement for `services/api` (FastAPI) in [Hadaq-AgentX](https://github.com/oShuail/Hadaq-AgentX): same port
(8000), same paths, same snake_case JSON, same MQTT topics and the same `/ws/live` websocket, so the web app, the
agents, the sensor simulator, the camera simulator and the vision worker work against it unchanged.
`contracts/README.md` in the team repo is the source of truth.

## Run

1. Start XAMPP MySQL (MariaDB). The database `hadaq_db` and its tables are created on first start.
2. Optional: the MQTT broker (`docker compose up -d mqtt` in the team repo). Without it the API works over HTTP
   (set `MQTT_ENABLED=false` to silence the retry log).
3. Run `HadaqApplication` in IntelliJ, or `./mvnw spring-boot:run`. API on http://localhost:8000.

Then run the team's services as usual (`make agents`, `make sensors`, `make camera`, `make vision`, `make web`).

| Setting (env var) | Default | What |
| --- | --- | --- |
| `DB_URL` / `DB_USER` / `DB_PASSWORD` | `jdbc:mariadb://localhost:3306/hadaq_db` / `root` / empty | Database. On a real MySQL server use `jdbc:mysql://...` |
| `MQTT_ENABLED`, `MQTT_HOST`, `MQTT_PORT` | `true`, `localhost`, `1883` | Broker |
| `AGENTS_URL`, `AGENTS_ENABLED` | `http://localhost:8100`, `true` | Where events are forwarded |
| `API_PUBLIC_URL` | `http://localhost:8000` | Base of `file_url` in photos |
| `PRIVACY_BLUR` | `true` | Hide faces before a photo is stored (YuNet, OpenCV) |
| `HADAQ_REGISTRY` | the copy in `src/main/resources/contracts/` | Point at the team repo's `contracts/building_b01.json` |

Local XAMPP is MariaDB 10.4. Use `jdbc:mariadb://`: the MySQL driver silently drops the microseconds of every time
on MariaDB, which breaks event order and sensor trends.

## Built-in demo (like https://hadaq.vercel.app)

The hosted demo runs the sensor simulator, camera simulator and mock vision worker next to the API in one container.
This backend has the same thing built in (package `Demo`, ports of Saleh's `wall_model.py` / `sensor_sim.py` and
Abdurhmn's `demo_frames.py` / `camera_sim.py` / mock detector / worker), so the app alone shows:

- **Live sensors**: the 9 B01 sensors every 2 s at 720x (one day per two minutes), reacting to `storm_started`,
  `storm_ended`, `sensor_fault`, `new_crack`, `demo_reset` (so Activity's two-minute sensor run works)
- **Camera**: a synthetic B01-CAM01 frame every 15 s (baseline; growing damage after `new_crack`), faces checked
- **Detections**: the mock detector's 6 findings, mapped to zones, new / grown / unchanged against the last photo
- **Risk**: a first storm simulation at startup when none exists, so the risk grid is filled

Everything it makes is `synthetic`. Switch parts off when the real thing runs:

| Env var | Turn off when |
| --- | --- |
| `DEMO_ENABLED=false` | all of it |
| `DEMO_SENSORS=false` | the Python `sensor_sim.py` runs (else readings come twice) |
| `DEMO_INCLUDE_REAL=false` | the real ESP32 brick node sends S01 to S03 |
| `DEMO_CAMERA=false` | `camera_sim` or real photos are uploaded |
| `DEMO_VISION=false` | the real RF-DETR vision worker runs |

The agents' chat and automatic damage reports still need the agents service (`make agents`, `HADAQ_LLM=mock`), as on
Render, where it runs in the same container.

## Frontend (`frontend/`)

The team's web app (`apps/web` from Hadaq-AgentX: React + three.js 3D twin of Diriyah, building pages, damage map,
sensors, camera, agent chat), copied as is. It talks to this backend on http://localhost:8000 and to the agents on
http://localhost:8100 (change them in `frontend/.env.local`, see `.env.example`). It reads the building registry from
the backend's copy (`src/main/resources/contracts/building_b01.json`), so both use the same file.

```bash
cd frontend
npm ci          # once
npm run dev     # http://localhost:5173
npm run build   # typecheck + production build
```

To see live data, run the team's services from the Hadaq-AgentX repo against this backend: `make agents`
(`HADAQ_LLM=mock` works without a key), `make sensors`, `make camera`, `make vision`.

## Layers

| Package | What |
| --- | --- |
| `Controller` | Routes from `contracts/README.md` (health, buildings, readings, sensors, zones, devices, events, photos, detections, simulations, risk, evidence, demo sensor run) |
| `Service` | Logic: readings and the moisture rule, sensor health, events (stored once, live, MQTT, agents), photos and face hiding, detections, simulations, risk, evidence, devices, the two-minute demo run, the MQTT bridge, the live hub |
| `Repository` | Spring Data JPA |
| `Entity` | `sensor_readings`, `events`, `photos`, `detections`, `simulation_runs`, `evidence` (+ JSON converters) |
| `DTOIn` / `DTOOut` | Validated requests / responses (the contract shapes) |
| `Enum` | Contract values (`provenance`, event types, kinds, ...) written lowercase on the wire |
| `Simulation` | Port of Basma's `hadaq_sim`: `bucket_v0` moisture model, monitoring rule, ABC risk |
| `Mapper`, `Model`, `Util` | Entity and DTO mapping, registry models, IDs and zone IDs, times |
| `Api`, `Advice`, `Config` | `ApiException` / `ApiResponse`, `ControllerAdvice`, security (open in Round 1), CORS, websocket, executors |

Errors come back as `{"message": "..."}` with 400 (bad input), 404 (unknown building, sensor, zone, photo, run,
evidence) or 503 (the sensor run without the simulator).

## Tests

`./mvnw test` (uses its own database `hadaq_test_db`, never `hadaq_db`):

- `SimulationParityTest`: the Java moisture model, weather, risk and monitoring rule give the same numbers as the
  Python engine (`src/test/resources/golden/sim_golden.json` was produced by running `hadaq_sim`).
- `ApiContractTest`: every route, field name, status code and event the contract describes.
- `LiveSocketTest`: a reading reaches a browser on `/ws/live`.
- `SensorHealthServiceTest`: ok, suspect, fault, stale, stuck vs calm wall, trends.

Honesty: the simulation, risk bands and sensor thresholds are the team's ASSUMED demo values, ported unchanged.
