# AI-Powered Smart City Disaster Monitoring & Decision Support System

> Real-Time Monitoring • Early Warning • Resource Allocation • Congestion Detection

Built for the **Spectra Hackathon** by Team **ARGS**.

**Problem statement:** *Smart Disaster Management and Decision Support System* (Domain: Smart City, Sr. No. 3). An AI-powered, integrated decision-support platform that continuously monitors disaster risks (floods, landslides, heatwaves, earthquakes), generates early-warning alerts, recommends optimal allocation of emergency resources (rescue teams, ambulances, shelters, relief supplies), and provides real-time situational awareness.

---

## The Problem

Smart cities face floods, landslides, heatwaves, earthquakes and other climate-induced hazards, but:

- There is **no centralized view** of city-wide conditions across multiple parameters.
- Multiple parameters must be tracked at once, which is impractical manually.
- Risks are often identified **too late**, after they have already escalated.
- Emergency responders lack data-driven guidance, so allocating ambulances, rescue teams and shelters becomes guesswork.

## Our Solution

One dashboard that turns raw sensor data into actionable emergency response:

**Data Collection → Data Processing → Risk Detection → Alert Generation → Resource Dispatch**

| Capability | What it does |
|---|---|
| **Real-time monitoring** | Live readings and trend charts for seismic activity, river level, rainfall and heat index, with Normal / Alert status |
| **Threshold-based alerts** | Alerts fire automatically when a reading crosses its threshold; a shared alert bell shows the latest alerts on every page |
| **City safety score** | Aggregate metric: the % of sensor types currently reporting normal |
| **Smart resource allocation** | When a disaster event is created, the nearest available ambulance, rescue team, shelter or relief truck is dispatched automatically |
| **Route planning** | Dijkstra shortest-path routing over a mock city graph; routes are drawn on a live map, styled per disaster type |
| **Congestion detection** | YOLOv8 analyses frames from a video feed; more than 5 cars in a frame triggers a congestion event and alert |

### Example decision flow

High flood risk in a zone: deploy rescue teams → prioritize ambulances → activate shelters → allocate supplies → communicate safe routes.

---

## Pages

| Route | Page | Description |
|---|---|---|
| `/` | Home | Summary cards: active alerts, active events, sensors online, resources available / dispatched |
| `/monitoring` | Monitoring | 4 live sensor charts, city safety score, alert history |
| `/response` | Response & Routing | Leaflet map with emoji markers for events and resources, per-disaster dashed and coloured routes, "Simulate Event" button, active events list |
| `/congestion` | Congestion Detection | Live video feed, per-frame detection counts, congestion alert log |

---

## Tech Stack

- **Backend:** Python, Flask, SQLite
- **Frontend:** Jinja templates, Tailwind CSS (CDN), Chart.js, Leaflet + OpenStreetMap
- **Computer vision:** YOLOv8 nano (`ultralytics`) via `yolov8n.pt`
- **Routing and allocation:** Dijkstra's algorithm over a mock city graph (Bangalore coordinates)

---

## How the Pieces Fit Together

```
[Sensors / Detection / Manual trigger] → [SQLite] → [Flask API routes]
        → [fetch() polling in browser] → [Chart.js / Leaflet UI]
        → [Shared Alert Feed]
```

Every disaster event created from the "Simulate Event" button flows through `event_sim.py`'s `simulate_disaster_event()`. That function is the single place that writes to `events` and `alerts`, and it immediately calls `routing.py` to dispatch the nearest available resource. Sensor threshold crossings write alerts from `sensor_sim.py`, and congestion detections write an event and alert from `detect_routes.py`.

---

## Project Structure

```
smart-city/
├── app.py                  # Flask app, page routes, core API routes
├── database.py             # SQLite schema + get_db()
├── routing.py              # City graph, Dijkstra, dispatch, auto-resolve, resource seeding
├── detect.py               # YOLOv8 detection logic
├── detect_routes.py        # /api/detect blueprint
├── test_detect.py          # CLI sanity check for detection
├── yolov8n.pt              # YOLOv8 nano weights
├── requirements.txt
├── data_simulator/
│   ├── sensor_sim.py       # Continuous sensor readings (separate process)
│   ├── event_sim.py        # simulate_disaster_event(): single source of truth for creating events
│   └── __init__.py
├── templates/
│   ├── base.html           # Shared shell: nav, alert bell, Tailwind theme
│   ├── home.html
│   ├── monitoring.html
│   ├── response.html
│   └── congestion.html
└── static/
    ├── js/
    │   ├── alerts.js         # Shared alert bell polling
    │   ├── monitoring.js     # Sensor charts, score, alert history
    │   ├── response.js       # Map markers, routes, simulate button
    │   ├── map_template.js   # Leaflet helpers (createMap, addMarker, drawRoutes)
    │   ├── chart_template.js # Reusable chart helpers
    │   └── congestion.js     # Video frame capture → /api/detect
    └── videos/
        └── traffic_sample.mp4  # Sample traffic clip for the congestion demo
```

---

## Module Overview

| File(s) | What it does |
|---|---|
| `database.py`, `app.py`, `templates/base.html`, `templates/home.html`, `static/js/alerts.js`, `static/js/chart_template.js`, `static/js/map_template.js` | Schema, route registration, nav and alert bell shell, home page, reusable JS others build on, overall integration |
| `data_simulator/sensor_sim.py`, `templates/monitoring.html`, `static/js/monitoring.js` | Simulates seismic, river, rainfall and heat sensor readings; 4 live charts, safety score, alert history |
| `data_simulator/event_sim.py`, `routing.py`, `templates/response.html`, `static/js/response.js` | Fires disaster events, mock city graph with Dijkstra pathfinding, nearest-resource dispatch, map with routes |
| `detect.py`, `detect_routes.py`, `test_detect.py`, `templates/congestion.html`, `static/js/congestion.js` | YOLOv8 detection and the congestion trigger that feeds the event and alert system |

---

## Getting Started

### 1. Set up the environment

From the project root:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

The first run of anything using YOLOv8 (`test_detect.py` or the Flask app) may download `yolov8n.pt` (about 6 MB) if it is not already present, so do this on good wifi before the demo.

### 2. Start the web app

```bash
python app.py
```

The app runs at **http://localhost:5001** (port 5001 is used because macOS AirPlay Receiver occupies 5000). On startup it creates `smart_city.db` if it doesn't exist and seeds a starter fleet of resources: 2 ambulances, 2 rescue teams, 2 shelters and 1 relief truck.

### 3. Start the sensor simulator (separate terminal)

```bash
source venv/bin/activate
python data_simulator/sensor_sim.py
```

This writes a new reading for each sensor type every 5 seconds, with occasional spikes above threshold to simulate real risk events. Without it, the Monitoring page shows empty charts, but the rest of the app still works.

### 4. Add a traffic video (for the congestion page)

Download a traffic clip (an aerial or elevated angle with clearly separated cars works best for YOLO) and save it as:

```
static/videos/traffic_sample.mp4
```

To use your laptop webcam instead, set `USE_WEBCAM = true` at the top of `static/js/congestion.js`.

### 5. Reset the database

Stop the app, then:

```bash
rm smart_city.db
python app.py
```

Then visit:

- `http://localhost:5001/` for the overview
- `http://localhost:5001/monitoring` for live sensor charts
- `http://localhost:5001/response` for the map, "Simulate Event" button and resource dispatch
- `http://localhost:5001/congestion` for the congestion detection feed

---

## How It Works

### Sensors and alerts

| Sensor | Unit | Alert threshold |
|---|---|---|
| `seismic_activity` | magnitude | 4.0 |
| `river_level` | cm | 120 |
| `rainfall` | mm/hr | 60 |
| `heat_index` | °C | 40 |

When a reading crosses its threshold, a row is written to `alerts` and the sensor's status flips to `alert`.

### Event → dispatch → route

1. A disaster event (`flood`, `landslide`, `earthquake` or `heatwave`) is created via the **Simulate Event** button (`POST /api/simulate-event`).
2. `simulate_disaster_event()` inserts the event and a matching alert.
3. `dispatch_nearest_resource()` finds the nearest **available** resource by shortest travel time on the city graph, marks it `dispatched`, and assigns it to the event.
4. `get_current_routes()` computes one route per dispatched resource, which `/api/route` returns for the map.

### Resource release

Events auto-resolve after `EVENT_RESOLVE_SECONDS` (set in `routing.py`). When an event resolves, its resource returns to `available`. The check runs whenever `/api/events`, `/api/resources` or `/api/route` is polled, so no background thread is needed.

> The fleet is finite (7 resources). If more events are active than there are available resources, the extra events have no assigned resource and no route.

### Congestion detection

`congestion.js` captures a frame from the video every 3 seconds and POSTs it to `/api/detect`. `detect.py` runs YOLOv8 and returns per-class counts. If more than 5 cars are detected, `detect_routes.py` inserts a `traffic` event and a high-severity alert.

---

## Testing Each Piece Independently

```bash
# Detection only, no Flask needed (use any street/traffic photo)
python test_detect.py path/to/traffic_image.jpg

# Fire one disaster event from the command line
python data_simulator/event_sim.py

# Full detection route test once app.py is running
curl -X POST -F "image=@path/to/traffic_image.jpg" http://localhost:5001/api/detect
```

---

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/alerts` | Latest 20 alerts |
| GET | `/api/summary` | `active_alerts`, `active_events`, `sensors_online`, `resources_available`, `resources_dispatched` |
| GET | `/api/sensors` | Latest readings grouped by sensor type |
| GET | `/api/score` | `score`, `normal`, `alerts` (overall city safety score) |
| GET | `/api/events` | Latest 20 events |
| GET | `/api/resources` | All resources with status and assignment |
| GET | `/api/route` | One route object per dispatched resource |
| POST | `/api/simulate-event` | Fire a random disaster event and dispatch a resource |
| POST | `/api/detect` | Upload an image (`image` form field), returns detections and `congestion_triggered` |

### Database tables

- `sensors`: `id, type, value, unit, status, timestamp`
- `events`: `id, type, location_lat, location_lng, description, status, timestamp`
- `alerts`: `id, source_module, message, severity, timestamp`
- `resources`: `id, type, name, location_lat, location_lng, status, assigned_event_id, timestamp`

---

## Notes for Demo Day

- If the problem statement changes slightly on the day, the parts most likely to need tweaking are the sensor types in `sensor_sim.py`'s `SENSOR_CONFIG` and the disaster categories in `event_sim.py`'s `DISASTER_TYPES` and `DESCRIPTIONS`. The schema, routes, charts, map, routing and detection are generic enough to stay as they are.
- Set `EVENT_RESOLVE_SECONDS` in `routing.py` to around 30 to 45 seconds for a live demo. Too low and events resolve before anyone sees a resource marked dispatched; too high and the fleet runs out.
- Keep 2 to 3 sample traffic images ready. If the live video or webcam misbehaves, `curl` against `/api/detect` with a pre-picked image is a safe fallback.
- Delete `smart_city.db` and restart before the demo for a clean fleet and an empty event list.

---

## Roadmap

These are part of the project vision but **not yet implemented**:

- **AI prediction engine:** a Random Forest model trained on historical or synthetic disaster-precursor data to estimate what may happen *next*, not only what is happening now.
- **Three-level early warning:** escalating Normal → Warning → Critical alerts (currently Normal / Alert).
- **Zone status view:** risk status broken down by geographic zone.
- **More realistic data generation:** sensor simulation with correlated, trending patterns (for example, rainfall building up before river level rises) instead of random spikes.
- **Real-world integration:** live IoT sensors, richer historical datasets and more advanced models.
