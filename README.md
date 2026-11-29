# RoadSense — Distributed Vehicle Vibration Monitoring

RoadSense is a containerized, event-driven platform for analyzing vehicle vibration from recorded inertial measurement unit (IMU) data. It replays sensor measurements from the [MUHOS dataset](https://m3s-kuura.github.io/muhos-dataset/), processes them into time-windowed vibration metrics, detects high-vibration events using a configurable threshold, and presents the results through a REST API and interactive dashboard.

The project demonstrates how an IoT-style data pipeline can be implemented using independently deployable microservices, MQTT messaging, persistent storage, and container orchestration. It supports both accelerated and real-time-paced playback of recorded data.

> **Scope:** RoadSense is an exploratory vibration monitoring system, not a validated pothole detector, road-defect classifier, or road-safety assessment tool. Its current input is recorded sensor data rather than a live vehicle connection.

## Features

- Replay timestamped Bosch IMU samples directly from MUHOS archives.
- Exchange raw samples, computed features, and events through authenticated MQTT over TLS.
- Compute one-second vibration features using source timestamps, median-baseline deviations, RMS and peak metrics.
- Detect high-vibration windows using a configurable rule (default RMS threshold: 100 mg).
- Persist sessions, replay runs, features, and events in PostgreSQL.
- Explore processing results through FastAPI and Streamlit.
- Run locally with Docker Compose or distribute the backend across CSC Rahti (Kubernetes/OpenShift).
- Retain broker, database, and processor state across normal restarts.

## Architecture

```mermaid
flowchart LR
    A["MUHOS IMU archive"] --> B["Sensor Replay"]
    B -->|Raw samples| C["Mosquitto MQTT"]
    C --> D["Signal Processor"]
    D -->|Features| C
    C --> E["Road Analyzer"]
    E -->|Events| C
    E --> F[("PostgreSQL")]
    F --> G["FastAPI"]
    G --> H["Streamlit dashboard"]
```

| Component | Responsibility |
| --- | --- |
| Sensor Replay | Reads the archive and publishes timestamped batches and a run-completion message |
| Mosquitto | Routes MQTT messages with authentication, TLS and persistence |
| Signal Processor | Calculates vibration features in one-second windows; maintains recovery state in SQLite |
| Road Analyzer | Applies threshold rules, stores results idempotently and publishes events |
| PostgreSQL | Stores sessions, runs, feature windows and events |
| FastAPI | Exposes a read-only REST API for querying results |
| Streamlit | Visualizes recorded sessions and replay results |

**Technology stack:** Python, MQTT, Eclipse Mosquitto, SQLite, PostgreSQL, FastAPI, Streamlit, Docker Compose, Kubernetes/OpenShift.

## Deployment options

| Mode | Local machine | CSC Rahti |
| --- | --- | --- |
| Fully local | All seven components | Not required |
| Distributed | Sensor Replay and Streamlit | Mosquitto, Signal Processor, Road Analyzer, PostgreSQL and FastAPI |

The distributed mode uses two authenticated, loopback-bound `oc port-forward` sessions to access private ClusterIP Services. MQTT retains certificate verification and authentication. Neither a public API nor a public broker is required.

## Getting started

### Prerequisites

- Linux machine with Git, Docker Engine, Docker Compose v2, Python 3 and OpenSSL.
- The MUHOS Bosch IMU archive downloaded separately from the [dataset website](https://m3s-kuura.github.io/muhos-dataset/).
- For distributed deployment only: an authorized Rahti project, the OpenShift CLI (`oc`), and container registry access.

Download `Bumpy Gravel - imu.tar` into a private directory such as `$HOME/datasets/roadsense`. The archive contains `imu/bosch_imu.csv` and is read directly without extraction.

The configured archive's expected SHA-256 is:

```text
91d37ad4de7106d5038ed7bffe1e373db65e0f4771865da8975a216e76ed34f3
```

Check the archive with `sha256sum "$HOME/datasets/roadsense/Bumpy Gravel - imu.tar"` before use.

### Run locally

Run these commands in Bash:

```bash
git clone https://github.com/Aliz-f/road-sense.git
cd road-sense

printf 'ROADSENSE_DATASET_ROOT=%s\n' "$HOME/datasets/roadsense" \
  > config/environments/local/.env

./tools/prepare_phase02_local.sh

COMPOSE=(
  docker compose
  --env-file config/environments/local/.env.phase02
  -f infrastructure/compose/local.compose.yaml
)
```

The preparation script generates local credentials and TLS material. If reusing an existing checkout, retain its existing environment and credentials.


Start the long-running services (the database migration runs through the Compose dependency chain):

```bash
"${COMPOSE[@]}" config --quiet
"${COMPOSE[@]}" up --build -d --wait \
  mqtt-broker postgres signal-processor road-analyzer api dashboard
```

Replay the first 1,536 samples using a unique run ID:

```bash
export RUN_ID="$(python3 -c 'import uuid; print(uuid.uuid4())')"

"${COMPOSE[@]}" run --rm --no-deps \
  -e RUN_ID="$RUN_ID" \
  -e MAX_SAMPLES=1536 \
  -e REPLAY_RATE=0 \
  -e BATCH_SIZE=64 \
  sensor-replay
```

Open [the dashboard](http://127.0.0.1:8501) and select the new replay run. Use a positive `REPLAY_RATE` for paced playback or `MAX_SAMPLES=0` for the complete recording.

The documented local reference run produced **19 feature windows and 5 high-vibration events from 1,536 samples**, using the default threshold and configured Bumpy Gravel archive. Results depend on the input recording and configuration.

### REST API

Interactive OpenAPI documentation: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

| Endpoint | Purpose |
| --- | --- |
| `GET /health/live` | Liveness |
| `GET /health/ready` | Readiness |
| `GET /api/v1/status` | Application status |
| `GET /api/v1/sessions` | Recorded sessions |
| `GET /api/v1/runs` | Replay runs |
| `GET /api/v1/runs/{run_id}/features` | Vibration features |
| `GET /api/v1/runs/{run_id}/events` | High-vibration events |

```bash
curl -fsS http://127.0.0.1:8000/health/ready
curl -fsS "http://127.0.0.1:8000/api/v1/runs/$RUN_ID/features?limit=500"
curl -fsS "http://127.0.0.1:8000/api/v1/runs/$RUN_ID/events?limit=500"
```

Stop the local application with `"${COMPOSE[@]}" down`. Named volumes are preserved; use volume deletion only when you intend to erase stored data.

### Distributed deployment

Follow the [Rahti deployment guide](docs/phase-06-deployment-guide.md) for image publishing, preflight checks, private credentials, manifest rendering, migration, application rollout, and laptop client configuration.

The backend is deployed to an existing authorized OpenShift project. Keep the two forwards running in separate terminals:

```bash
oc -n "$RAHTI_NAMESPACE" port-forward --address 127.0.0.1 service/mqtt-broker 18883:8883
```

```bash
oc -n "$RAHTI_NAMESPACE" port-forward --address 127.0.0.1 service/api 18000:8000
```

Use the guide's client Compose override to run Sensor Replay and Streamlit locally without starting a second backend. Verify cluster permissions, image pulls, storage and connectivity in the target environment.

## Repository layout

| Path | Contents |
| --- | --- |
| `services/` | Python microservices, Dockerfiles and service tests |
| `infrastructure/compose/` | Local stack and distributed client override |
| `infrastructure/rahti/` | OpenShift manifest templates |
| `config/` | Configuration and data contracts |
| `architecture/` | Architecture diagram sources |
| `tools/` | Setup and deployment automation |
| `tests/` | Integration and verification checks |
| `docs/` | Architecture, contracts and operational guidance |

## Documentation

- [Architecture and network boundaries](docs/architecture.md)
- [Data, MQTT, database and API contracts](docs/contracts.md)
- [Dataset profile](docs/dataset-profile.md)
- [Operations and recovery](docs/operations.md)
- [Distributed deployment](docs/phase-06-deployment-guide.md)
- [Architecture diagram source](architecture/road-sense.mmd)

## Security and data handling

- Keep dataset archives, generated credentials, private certificate keys, registry tokens and rendered manifests out of Git.
- MQTT uses authenticated TLS; do not disable certificate validation.
- PostgreSQL remains on private networks. The API has no application-level login and must not be exposed publicly without an additional access-control layer.
- Persistent volumes retain database, broker and processor recovery state.

## Dataset and attribution

RoadSense uses the [MUHOS dataset](https://m3s-kuura.github.io/muhos-dataset/). The recordings are distributed separately; refer to the dataset project's terms and attribution requirements.
