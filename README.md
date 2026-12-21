# IoT Systems Design — UNAL 4201327

A course about **networked embedded systems**: how a sensor node reaches a radio, a mesh,
an application protocol, a gateway and finally a person, and what each layer costs in
energy, latency and trust. Each team builds one connected product on the
**ESP32-C6** with **Zephyr** and **OpenThread**, from the radio up to a dashboard, and
documents it against **ISO/IEC 30141:2024**. Every design claim cites a measurement from
the team's own boards. Taught at the Universidad Nacional de Colombia, Sede Manizales.
All course material is in English; classroom delivery is bilingual, and the
[glossary](docs/glossary.md) explains every term.

## Project — one product per team

Each team of four picks one product from the [project menu](docs/projects.md) by the
end of session 0 and builds it all semester for a client, with real parts:

| Track | Product |
|---|---|
| A | Irrigation node (the worked example, [GreenField briefing](docs/scenario.md)) |
| B | Drone balance arm |
| C | Differential robot |
| D | Industrial cell |
| E | Pet wearable tracker |
| F | Vehicle telematics unit |

The labs are the same for every team; from Lab 1 each one runs on the team's product.
The lab memos keep the GreenField stakeholders: Samuel (architect), Gustavo (product),
Edwin (field operations), Edward (security) and Daniela (the pilot farmer). Read them
as your client's. The system grows through the semester:

1. A minimal node on Wi-Fi, first over HTTP, then over MQTT (Lab 0, on any Wi-Fi board).
2. The product's nodes: the 802.15.4 radio, a self-healing Thread mesh, CoAP and
   CBOR contracts, and real sensors that say when they can be trusted (Labs 1–4).
3. The mesh joined to the Internet through a Border Router, then secured and updated over
   the air (Labs 5–6).
4. The dashboard the client looks at, and the integrated system (Labs 7–8), pitched in the
   [final project](docs/final_project.md).

The project runs like a client engagement, with four gates, tagged releases, pull
requests and a rule for AI tools: [docs/process.md](docs/process.md).

Deliverables are engineering documents, not lab reports: the **Design & Decision Record
(DDR)**, one per team and updated every lab ([template](docs/ddr_template.md),
[annotated guide](docs/ddr_guide.md)), with ADRs whose rationale is the team's own
measurements.

## Before you start

| You need | Where to review it |
|---|---|
| C on a microcontroller: GPIO, interrupts, a build and flash cycle | A prior embedded-systems course |
| IP addressing, TCP vs. UDP, `ping`, client and server | [Networking recap](docs/networking_recap.md), session 0 |
| A Linux shell (native or WSL2) and Git | [Setup](docs/setup.md) |

Setup: [docs/setup.md](docs/setup.md), done at home before the first lab. The first
two weeks are setup, on any board you have. The course board, your project's sensor and
its actuator are due at the kit check in session 1 (week 3); the rest of the pack by the
design review in session 4 (week 6).

## You will be able to

1. Characterize an 802.15.4 link (noise floor, RSSI and packet loss against distance) and choose a channel and a node spacing from the data.
2. Build a Thread mesh and measure what a hop costs and how long the mesh takes to heal.
3. Write CoAP and CBOR resource contracts, and choose confirmable or not, Observe and the poll period from measured latency and energy.
4. Integrate a real sensor and state, with evidence, when its reading can be trusted.
5. Join the mesh to Wi-Fi and the Internet through a Border Router, and measure what the boundary costs.
6. Secure the traffic, update firmware over the air, and present the data to its user.
7. Document an IoT system against ISO/IEC 30141:2024: domains, viewpoints and ADRs backed by measurements.

## Schedule

One session per lab: a talk, then the lab (2–3 h). Sessions 1–3 (weeks 3–5) pilot three blocks
of a 10-minute talk and 40 minutes of work; the class votes after session 3 on keeping it. Per-lab readings are in
[docs/references.md](docs/references.md) and [docs/theory_foundations.md](docs/theory_foundations.md).

| Session | Talk | Lab | SOP | The DDR gains |
|---|---|---|---|---|
| 0 | [Networking recap](docs/networking_recap.md) · [ISO/IEC 30141](docs/iso_architecture.md) · [AI risks, 10 min](presentations/00_ai_risks.md) | [HTTP](labs/lab0_http.md) and [MQTT](labs/lab0_mqtt.md): one minimal IoT system, twice | — | Team, track, parts ordered; request/response vs. publish/subscribe |
| 1 | [deck](presentations/01_radio.md) | [The radio: channel, range, packet loss](labs/lab1.md) | [SOP-01](labs/sops/sop01_radio.md) | ADR-001 channel; PED/SCD map; capabilities table; **gate 1: kit check** |
| 2 | [deck](presentations/02_mesh.md) | [Thread mesh: addresses, hops, healing](labs/lab2.md) | [SOP-02](labs/sops/sop02_mesh.md) | ADR-002 topology; Thread roles |
| 3 | [deck](presentations/03_coap.md) | [CoAP: reading sensors, commanding valves](labs/lab3.md) | [SOP-03](labs/sops/sop03_coap.md) | ADR-003/004; the API contracts |
| 4 | [deck](presentations/04_sensors.md) | [Real sensors: can you trust the reading?](labs/lab4.md) | [SOP-04](labs/sops/sop04_sensors.md) | Trustworthiness audit, first pass; **gate 2: design review** |
| 5 | [deck](presentations/05_border_router.md) | [Border Router: the mesh meets the Internet](labs/lab5.md) | [SOP-05](labs/sops/sop05_border_router.md) | ADR-005; the four-network walk |
| 6 | [deck](presentations/06_security.md) | [A lock on the bytes: DTLS](labs/lab6.md) | [SOP-06](labs/sops/sop06_security.md) | ADR-006; STRIDE; trustworthiness audit, second pass |
| 7 | [deck](presentations/07_fleet.md) | [The fleet on one screen: telemetry, bridge, dashboard](labs/lab7.md) | [SOP-07](labs/sops/sop07_fleet.md) | ADR-007; OMD, RAID interchange; the Usage row; **gate 3: verification** |
| 8 | [deck](presentations/08_business.md) | [Integration](labs/lab8.md) | [SOP-08](labs/sops/sop08_golden_master.md) | All six domains; the IoT system pattern |
| — | — | [Final project: the pitch](docs/final_project.md) | — | The Business viewpoint; **gate 4: release and acceptance** |

Teams of four, formed in the first week, each made of two pairs: pairs do Labs 1–6,
the team does the project, Labs 7–8 and the final ([process](docs/process.md#teams)).
Each lab ends by adding its ADR to the DDR in class. A Spanish summary of every lab is
in [labs/resumen_es.md](labs/resumen_es.md).

### Week by week

One three-hour session a week, for 14 weeks. Session 0 takes two weeks, and three
weeks have no new lab: the team works on its product in class.

| Week | Session | In class | Project |
|---|---|---|---|
| 1 | 0 | Networking recap, ISO/IEC 30141, AI risks; Lab 0 over HTTP | Teams formed; track picked; first parts ordered |
| 2 | 0 | Lab 0 over MQTT | Proposal approved; setup finished, on any board |
| 3 | 1 | Lab 1: the radio | **Gate 1: kit check** |
| 4 | 2 | Lab 2: Thread mesh | Roles of your nodes decided |
| 5 | 3 | Lab 3: CoAP | Your sensor and actuator answer over CoAP |
| 6 | 4 | Lab 4: real sensors | **Gate 2: design review**; the rest of the pack on the bench |
| 7 | — | Project week | The client's change request answered; DDR up to date |
| 8 | 5 | Lab 5: Border Router | — |
| 9 | 6 | Lab 6: DTLS | Threat model of your actuator's command |
| 10 | 7 | Lab 7: the fleet | **Gate 3: verification**, with the battery budget |
| 11 | 8 | Lab 8: integration | Fail-safe on your real actuator |
| 12 | — | Project week | Drills on your own product; Business Case draft |
| 13 | — | Dry run | Acceptance test and pitch rehearsed; one team reviews another |
| 14 | Final | The acceptance test, then the pitch | **Gate 4: release and acceptance** |

## Assessment

| Component | Weight |
|---|---|
| Lab implementations, each graded by its rubric: does it work, does it meet the targets | 40 % |
| DDR: architectural reasoning, ISO/IEC 30141 mapping, ADRs | 25 % |
| Final project: the working system through its four gates 15 %, the Business Case and the pitch 15 % | 30 % |
| Participation | 5 % |

AI tools are allowed and declared in the DDR (tool and what it did). Every measured value
comes from your team's hardware: a number an AI wrote is not evidence. The full rule is
in [docs/process.md](docs/process.md#ai-rule). Reports may be written in Spanish or English.

## Hardware

Per pair: three or more **ESP32-C6** boards (DevKitC-1, DevKitM-1 or Super Mini; mixing
is fine), one temperature sensor (DS18B20, DHT22, DHT11 or BMP280) with a breadboard and
jumpers, and for Lab 5 an **ESP32-S3-DevKitC-1 with PSRAM** (N8R8 or N16R8) as the Border
Router host, with one of the C6 boards as its radio.

Per team: the project pack of your track (its sensor, its actuator and their driver),
and for every team an INA219 current sensor, a TP4056 charger and a small LiPo cell for
the battery budget of Lab 7. Parts and prices are in the
[project menu](docs/projects.md#parts).

## Toolchain

Zephyr is pinned in [west.yml](west.yml) (main of 2026-09-01, `2f0bc11`, Zephyr SDK
1.0.1), with OpenThread from Zephyr's module; the course is validated on that revision
(dates and boards per session in [coursekit.toml](coursekit.toml)). Host tools are
Python 3 (aiocoap, cbor2, Flask, paho-mqtt). Every push builds all the firmware and
checks the documents ([.github/workflows/ci.yml](.github/workflows/ci.yml); locally:
[scripts/build_all.sh](scripts/build_all.sh)).

## References

- **ISO/IEC 30141:2024**, *Internet of Things (IoT) — Reference architecture*. Copyrighted
  and not redistributed here; get it from [ISO](https://www.iso.org/search.html?q=ISO%2FIEC%2030141).
  Its six **viewpoints** (Foundational, Business, Usage, Functional, Trustworthiness,
  Construction) are not the Functional viewpoint's six **domains** (PED, SCD, ASD, OMD,
  UD, RAID): [docs/iso_architecture.md](docs/iso_architecture.md) keeps them apart.
- R. Herrero, *Practical Internet of Things Networking: Understanding IoT Layered
  Architecture*, Springer, 2023.
- The RFCs each lab cites (6282, 7252, 7641, 8949, 4862, 6146, …), the
  [OpenThread CLI reference](https://openthread.io/reference/cli/commands) and the
  [Zephyr documentation](https://docs.zephyrproject.org).
- Lookups during a lab: [docs/references.md](docs/references.md) (cheat sheets, targets),
  [docs/glossary.md](docs/glossary.md), [docs/technology_landscape.md](docs/technology_landscape.md),
  [docs/ethics_sustainability.md](docs/ethics_sustainability.md).

## Repository layout

| Path | What it is |
|---|---|
| [labs/](labs/) | Lab guides (`lab0_http.md` … `lab8.md`) and their SOPs in [labs/sops/](labs/sops/) |
| [presentations/](presentations/) | Talks: Marp decks whose speaker notes are the script, with their figures in `img/` |
| [lectures/](lectures/) | Lecture scripts for the sessions that don't have a deck yet |
| [docs/](docs/) | Course documents: setup, project menu, process, team templates, scenario, ISO/IEC 30141 guide, DDR template, glossary, references |
| [firmware/](firmware/) | Zephyr applications, one per lab |
| [tools/](tools/) | Host-side Python: CoAP client, dashboards for HTTP, MQTT and CoAP, OTA server, end-to-end tests |
| [theme/](theme/) | The shared course-kit Marp theme |
| [coursekit.toml](coursekit.toml) | Maps the files to the [course standard](https://github.com/saacifuentesmu/course-kit/blob/main/STANDARD.md); `python3 ../course-kit/tools/coursekit.py lint .` checks them |

---

Maintained by Sam C · Universidad Nacional de Colombia, Sede Manizales.
