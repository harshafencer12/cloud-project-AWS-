# OrbitGuard — Satellite Data Intelligence Platform

**An ISRO-focused, cloud-oriented satellite data exploration, orbital visualization and anomaly investigation platform.**

![Status: Review 01](https://img.shields.io/badge/Status-Review%2001-69E0DC?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=flat-square) ![WebGL](https://img.shields.io/badge/Graphics-WebGL-990000?style=flat-square) ![AWS](https://img.shields.io/badge/AWS-Planned-FF9900?style=flat-square)

> **Project status:** The interactive frontend prototype is implemented. Real orbital data, scientific-data ingestion, machine learning and AWS deployment are planned. This is an independent academic project, not an official ISRO service or a spacecraft control system.

![OrbitGuard launch experience](docs/screenshots/home.png)

## Table of contents

- [Project overview](#project-overview)
- [Problem statement and objectives](#problem-statement-and-objectives)
- [Features](#features)
- [Technology stack](#technology-stack)
- [Frontend architecture](#frontend-architecture)
- [How the 3D animations work](#how-the-3d-animations-work)
- [Mission catalog and public data sources](#mission-catalog-and-public-data-sources)
- [Anomaly detection and replay](#anomaly-detection-and-replay)
- [Proposed AWS architecture](#proposed-aws-architecture)
- [Repository structure](#repository-structure)
- [Getting started](#getting-started)
- [Review 1 demonstration](#review-1-demonstration)
- [Roadmap](#roadmap)
- [Cost, security and limitations](#cost-security-and-limitations)
- [Academic information and credits](#academic-information-and-credits)

## Project overview

OrbitGuard aims to bring public Indian space mission information, orbital visualization, scientific data discovery and anomaly investigation into one interface. The long-term goal is to automate the collection and processing of accessible satellite data using AWS and provide mission-specific analytics and historical replay.

Review 1 focuses on the presentation layer: a cinematic launch sequence, a procedural 3D orbital console, a searchable mission catalog and a simulated engineering telemetry workflow. The prototype is entirely software-based and does not require physical satellite hardware, antennas or sensors.

## Problem statement and objectives

Satellite observations are distributed across mission-specific archives, with different formats, access policies and release schedules. Orbital information, scientific measurements and engineering health telemetry are also distinct categories of data. A unified interface can make discovery and interpretation easier without implying access to restricted mission systems.

Objectives:

- Build an interactive and accessible frontend for exploring Indian space missions.
- Visualize Earth-orbiting and deep-space missions appropriately, distinguishing illustrative scenes from calculated positions.
- Integrate permitted public orbital and scientific data through modular source adapters.
- Design a serverless AWS pipeline for scheduled ingestion, validation, storage and retrieval.
- Investigate unusual observations using appropriate statistical or machine learning techniques, with historical replay and provenance.
- Keep development affordable by using local computing, free data products and carefully controlled cloud usage.

## Features

| Feature | Review 1 status |
| --- | --- |
| Procedurally generated conceptual rocket and spacecraft | Implemented |
| Scroll-driven exploded view, assembly and satellite reveal | Implemented |
| Rocket-shaped page progress indicator | Implemented |
| Interactive 3D Earth, orbit paths, drag, zoom, pause and reset | Implemented with illustrative positions |
| Separate Sun–Earth L1, lunar orbit and lunar surface scenes | Implemented as conceptual views |
| Searchable catalog of 10 mission/constellation entries | Implemented with manually curated metadata |
| UTC clock and public archive links | Implemented |
| Synthetic battery-voltage chart, threshold alert and replay | Implemented |
| Real orbital elements and SGP4 propagation | Planned |
| Public scientific-data ingestion and ML analytics | Planned |
| AWS services, persistent storage and REST APIs | Planned |

### Launch sequence

| Assembly | Satellite reveal |
| --- | --- |
| ![Rocket assembly](docs/screenshots/assembly.png) | ![Satellite reveal](docs/screenshots/deployment.png) |

### Orbital console

![Interactive orbital console](docs/screenshots/console.png)

The screenshots show the actual Review 1 frontend. The orbital positions and engineering readings displayed are demonstrations, not live spacecraft data.

## Technology stack

| Technology | Role |
| --- | --- |
| HTML5 | Semantic page structure, canvas and interactive controls |
| CSS3 | Responsive layout, dark visual system and sticky scrolling |
| Vanilla JavaScript (ES6+) | Application state, event handlers, procedural geometry and animation |
| WebGL | Browser-based 3D rendering, GPU acceleration when available |
| GLSL | Custom vertex and fragment shaders |
| Canvas 2D | CPU-based projection and rendering fallback |
| SVG | Telemetry chart and rocket progress indicator |
| Linear algebra and trigonometry | Object transformations, perspective and illustrative orbital motion |
| NASA Blue Marble texture | Bundled Earth surface image |
| Python HTTP server | Optional local static-file serving; not an application backend |

The current frontend has no npm dependencies, React, Three.js, GSAP, Blender models or CDN JavaScript. Planned technologies include satellite.js/SGP4, Python analytics and AWS serverless services; these are not installed or connected in this release.

Design palette: space black `#080B12`, deep space `#142634`, orbital cyan `#69E0DC`, launch orange `#FF9C55` and lunar white `#E8EEF3`.

## Frontend architecture

```mermaid
flowchart TD
    A[User scroll, pointer and selection events] --> B[JavaScript application state]
    B --> C[Geometry and transformation logic]
    B --> D[Mission filtering and replay logic]
    C --> E[WebGL renderer and GLSL shaders]
    C --> F[Canvas 2D fallback]
    D --> G[DOM and SVG updates]
    E --> H[Interactive frontend]
    F --> H
    G --> H
```

The browser owns all Review 1 state. The catalog is a JavaScript array, the telemetry series is generated locally and the animation loop reads the current scroll progress, camera and mission selection. No database or network API is required to run the prototype.

## How the 3D animations work

### 1. Procedural modelling

Rather than importing a prebuilt rocket, the application creates reusable meshes using mathematical geometry. Lathe meshes generate cylindrical bodies, curved fairings and bell-shaped nozzles; cuboids represent structural elements and solar panels; sphere and ring meshes represent celestial bodies and orbital paths. Each mesh consists of vertices, triangles, normals and texture coordinates as applicable.

This approach gives independent control over components, makes geometry reusable and avoids external 3D asset downloads or purchases. The trade-off is additional graphics programming and less photorealistic detail than professionally authored models. The launch vehicle is conceptual, not a dimensionally accurate ISRO CAD model.

### 2. Scroll-driven animation

The launch canvas remains visible through a sticky layout. `scrollUpdate()` calculates normalized progress through the launch section. `drawLaunch()` uses that progress to move the individual rocket components.

```javascript
const assembly = smooth(p / .48);
const deploy = smooth((p - .67) / .33);
// The rocket's exploded offset is 1 - assembly.
```

The `smooth()` function clamps its input to the interval [0, 1] and applies Smoothstep:

```text
smoothstep(t) = t²(3 - 2t)
```

At the beginning, the components are separated. They move toward their assembled positions as progress increases, reaching full assembly around 48% of the launch section. Deployment begins after roughly 67%: the rocket moves upward and the spacecraft is revealed. The separate SVG rocket indicator follows overall page scroll progress. These are interactive rendered scenes, not videos or physical flight simulations.

### 3. Rendering pipeline

```mermaid
flowchart LR
    A[Procedural mesh] --> B[Vertex buffers]
    B --> C[Vertex shader]
    C --> D[Rasterization]
    D --> E[Fragment shader]
    E --> F[Canvas frame]
```

The vertex shader transforms local vertices using model and view-projection matrices. The fragment shader computes colours, lighting and texture sampling. The renderer uses perspective, depth testing and lighting effects to create the 3D appearance.

```text
clip position = Projection × View × Model × local position
```

`requestAnimationFrame()` updates visible scenes. Geometry is reused, rendering resolution is limited and the software fallback is throttled. The fallback performs CPU projection and depth-sorted triangle drawing. Reduced-motion preferences are respected in parts of the animation; orbital motion starts paused when that preference is enabled.

### 4. Earth and orbital visualization

A spherical mesh is textured with a bundled NASA Blue Marble image using UV coordinates. Pointer movement changes camera azimuth and elevation, and zoom controls change camera distance.

The current `orbitPos()` function uses a simplified circular model:

```text
x = r cos(θ)
y = r sin(θ) sin(i)
z = r sin(θ) cos(i)
```

Here `r` is a visual radius, `θ` is the animated angular position and `i` is the demonstration inclination. The application derives illustrative latitude and longitude from these coordinates. These are not scientifically validated positions, velocities or orbital periods.

Future Earth-orbit tracking will use validated published orbital elements and SGP4, with UTC timestamps, source freshness and appropriate coordinate conversions. Deep-space missions require suitable mission-specific ephemerides; a conventional Earth-orbit TLE is not an appropriate substitute. Chandrayaan-3 is represented as a lunar surface mission, not an orbiting lander.

## Mission catalog and public data sources

The current catalog contains 10 entries, including a constellation-level entry for NavIC/NVS. It is a starting set, not an exhaustive list or a verification of operational status.

| Mission | Scientific or mission-data focus | Candidate portal |
| --- | --- | --- |
| EOS-06 (Oceansat-3) | Ocean colour, ocean winds and related products | [Bhoonidhi](https://bhoonidhi.nrsc.gov.in/), [MOSDAC](https://www.mosdac.gov.in/) |
| Aditya-L1 | Solar and space-environment observations | [PRADAN](https://pradan.issdc.gov.in/al1/index.xhtml) |
| Chandrayaan-2 | Lunar imaging and science | [PRADAN](https://pradan.issdc.gov.in/) |
| AstroSat | Multi-wavelength astronomy | [ISSDC](https://www.issdc.gov.in/) |
| XPoSat | X-ray polarimetry | [ISSDC](https://www.issdc.gov.in/) |
| INSAT-3DS | Meteorological observations | [MOSDAC](https://www.mosdac.gov.in/) |
| EOS-04 | Radar imaging | [Bhoonidhi](https://bhoonidhi.nrsc.gov.in/) |
| Resourcesat-2A | Land and resource observations | [Bhoonidhi](https://bhoonidhi.nrsc.gov.in/) |
| NavIC / NVS | Navigation system information | [ISRO](https://www.isro.gov.in/) |
| Chandrayaan-3 | Historical lunar surface science | [PRADAN](https://pradan.issdc.gov.in/) |

Additional candidate sources: [CelesTrak](https://celestrak.org/) for published orbital elements and [JPL Horizons](https://ssd.jpl.nasa.gov/horizons/) for supported ephemerides. Individual mission coverage and access must be verified before integration.

**Data policy:** Public orbital data, scientific observations and internal engineering telemetry are different. Public products may have registration requirements, embargoes, usage limits, fees or redistribution conditions. Only permitted free products will be selected. The current site links to archives; it does not download datasets. Estimated positions propagated from published elements are not direct live satellite transmissions. Internal health telemetry is not assumed to be public.

## Anomaly detection and replay

The prototype generates a deterministic synthetic sequence of 60 battery-voltage readings. A controlled voltage drop is injected to demonstrate a simple rule:

```javascript
const warn = voltage < 10;
```

The interface draws an SVG chart, displays the current reading and changes the alert status as the user plays or scrubs the sequence. The 10 V threshold is a demonstration parameter, not a real spacecraft safety threshold.

This is rule-based detection, not a trained ML model. Future scientific-data anomaly analysis will distinguish unusual physical phenomena from sensor faults where the data and labels permit. Historical replay should preserve event and arrival timestamps, identify missing or delayed records and avoid inventing missing observations. Proposed evaluation includes precision, recall, false alarms, processing latency and replay ordering.

## Proposed AWS architecture

```mermaid
flowchart TD
    A[Permitted public archives and orbital feeds] --> B[EventBridge scheduled collection]
    B --> C[Lambda source adapters]
    C --> D[SQS ingestion queue]
    D --> E[Lambda validation and processing]
    E --> F[S3 raw data archive]
    E --> G[DynamoDB mission metadata and incidents]
    F --> H[Python analytics - planned]
    H --> G
    G --> I[Lambda REST API]
    F --> I
    I --> J[API Gateway]
    J --> K[OrbitGuard frontend]
    L[CloudWatch and IAM] -. monitoring and permissions .-> E
```

| Service | Planned responsibility |
| --- | --- |
| Amazon EventBridge | Schedule data refreshes |
| AWS Lambda | Source adapters, validation, processing and API handlers |
| Amazon SQS | Buffer incoming records, support retries and dead-letter handling |
| Amazon S3 | Archive permitted raw scientific data |
| Amazon DynamoDB | Store mission metadata, timestamps and incident records |
| Amazon API Gateway | Expose controlled REST endpoints |
| Amazon CloudWatch | Logs, metrics and operational alarms |
| AWS IAM | Least-privilege service permissions |

Potential future APIs include mission listing, orbital-element retrieval, dataset metadata, incidents and replay. The final backend runtime, authentication and deployment approach will be selected after testing source access and cloud costs. **No AWS infrastructure has been deployed by this frontend package.**

## Repository structure

```text
cloud-project-AWS-/
├── index.html                 # Website entry point
├── style.css                  # Responsive layout and visual design
├── app.js                     # Renderer, animations, catalog and replay
├── OrbitGuard_Review1.html     # Self-contained offline demo
├── assets/
│   └── earth.jpg              # Bundled Earth texture
├── docs/
│   └── screenshots/
│       ├── home.png
│       ├── assembly.png
│       ├── deployment.png
│       └── console.png
├── .gitignore
└── README.md
```

## Getting started

Requirements: a modern browser (Chrome or Edge recommended), and optionally Python 3 and Git. No npm installation, API keys or AWS account are needed for the frontend.

```bash
git clone https://github.com/harshafencer12/cloud-project-AWS-.git
cd cloud-project-AWS-
```

Start a local static server on Windows:

```powershell
py -m http.server 5500
```

Alternatively, use `python -m http.server 5500` (or `python3` on Linux/macOS). Open <http://localhost:5500> in your browser. Stop the server with Ctrl+C.

For an offline demo, open `OrbitGuard_Review1.html` directly in the browser. The split source files are the preferred files for development. If they are changed, the standalone copy must be regenerated separately. Archive links require internet access.

If WebGL is unavailable, the application attempts its Canvas 2D software fallback. Browser hardware acceleration can improve rendering performance. If port 5500 is occupied, use a different port such as 5501.

## Review 1 demonstration

1. Open the landing page and scroll through the exploded rocket, assembly and satellite reveal.
2. Observe the rocket-shaped page progress indicator.
3. Enter the orbital console, select EOS-06, drag to rotate, zoom, pause and reset.
4. Select Aditya-L1 or Chandrayaan-3 to show the separate conceptual mission scenes.
5. Search and filter the mission catalog, then inspect a mission and its archive link.
6. Play or scrub the synthetic battery replay until the voltage drops below 10 V.
7. Explain the proposed AWS pipeline and identify what is implemented versus planned.

## Roadmap

- [x] Review 1: native browser frontend, procedural rendering and synthetic replay.
- [ ] Validate public data access, permissions, mission identifiers and update cadence.
- [ ] Integrate published orbital elements and SGP4 for supported Earth-orbit missions.
- [ ] Add validated ephemerides or historical views for supported deep-space missions.
- [ ] Implement source adapters, scheduled ingestion, storage and APIs on AWS.
- [ ] Add mission-specific scientific visualizations with data provenance and timestamps.
- [ ] Evaluate anomaly detection models on appropriate datasets and test historical replay.
- [ ] Add integration tests, observability, access controls and cost monitoring.

## Cost, security and limitations

- The local frontend runs without paid software or paid APIs. The development target is zero additional out-of-pocket cost, assuming existing hardware and internet access.
- AWS free allowances and credits depend on the account and service. Storage, requests, data transfer and logging may incur charges. Review pricing before deployment; billing alerts do not guarantee a spending cap.
- Never commit credentials, API tokens, AWS configuration secrets or restricted datasets. Use environment variables and managed credentials for future backend work.
- All current orbit paths, scales, animations and engineering telemetry are illustrative. The UTC clock reflects browser time. No live ISRO feed, actual scientific dataset, trained ML model or cloud backend is connected.
- The frontend is not intended for navigation, flight control, safety-critical operations or authoritative spacecraft health assessment.
- The catalog and planned architecture can change as actual data access and technical feasibility are verified.

## Academic information and credits

| Field | Details |
| --- | --- |
| Project | OrbitGuard |
| Course | Cloud Infrastructure and Services (25CS2206E) |
| Institution | KLH University |
| Academic year | 2026–2027 |
| Student | P Venkata Harsha Vardhan |
| GitHub | [harshafencer12](https://github.com/harshafencer12) |

Earth texture: NASA Blue Marble Next Generation (BMNG), distributed with the Basemap data package and bundled in the original frontend. Other meshes and UI graphics are generated in code. Public data portal links are provided for discovery and do not imply affiliation or endorsement.

No repository-wide open-source license has been selected. Any future license must account for third-party assets and dataset-specific usage terms.
