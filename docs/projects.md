# Project menu

Each team builds one connected product through the semester. Pick a track in
session 0 and order its parts. From session 1, every lab runs on your own product.

- How the project is run and graded: [process.md](process.md)
- The pitch at the end: [final_project.md](final_project.md)

## The six tracks

Each track starts from a client brief: a problem, a user and limits. It is not a
feature list. Your [proposal](templates/proposal.md) answers it.

### A. Irrigation node

GreenField, a farm-technology startup, wants soil sensors and valves that a farmer
runs from a phone. The user is a farmer with no technician nearby. Limits: nodes
live on batteries for a season, and the valve closes on any failure. Full brief:
[scenario.md](scenario.md).

### B. Drone balance arm

A small drone maker wants a bench rig, a one-axis arm with two propellers, that
streams its telemetry and takes new gains over the network. The user is a test
engineer. Limits: the arm is clamped to the bench and never flies; the motors stop
when the link is lost.

### C. Differential robot

A warehouse wants low-cost carts that report where they are and take commands as a
fleet. The user is a shift supervisor. Limits: the carts move between routers
without losing commands, and stop when the link is lost.

### D. Industrial cell

A small factory wants the counters and alarms of a machine that speaks Modbus RTU
on a dashboard. The user is a maintenance technician. Limits: 12–24 V DC, the
plant network stays apart from the office network, and the emergency stop works
without any network.

### E. Pet wearable tracker

A pet-care company wants a collar-size tracker that reports activity and warns the
owner when the pet leaves a safe zone. The user is a pet owner. Limits: small,
light, days of battery life on one cell, and updates over the air.

### F. Vehicle telematics unit

A fleet operator wants a unit that reads the vehicle's CAN bus, adds position and
motion, and loses no data when the uplink is down. The user is a fleet manager. A
second board plays the vehicle. Limits: every unit has its own identity, and data
is stored and forwarded.

Tracks E and F are generic products of their kind. They copy no real product.

| Track | Sensor → actuator | IoT content |
|---|---|---|
| A | Soil or flow sensor → pump and valve | Sensor and valve nodes on Thread, battery life, fleet dashboard |
| B | IMU → two motors | Live telemetry and remote gain tuning over CoAP |
| C | Wheel encoders, distance sensor → two motors | Moving Thread nodes: roaming between routers, fleet commands, signal mapping |
| D | Proximity sensor, emergency stop → stepper | Modbus to Thread gateway, machine counters, alarms |
| E | IMU, GNSS → buzzer | Sleepy end device, measured battery budget, geofence alerts, update over the air |
| F | CAN frames, IMU → alarm output | Store and forward, fleet telemetry, remote configuration, device identity |

## Your own idea

A team can bring its own product. It is approved by the end of session 0, against
the same checklist.

## Checklist every project meets

| | Your product has |
|---|---|
| Real hardware | One real sensor and one real actuator |
| Network | Three or more nodes on Thread, one of them on a battery with measured current |
| Failure | It survives the chaos drill of Lab 8 |
| Evidence | Border Router, DTLS and dashboard shown working |
| Agent-built part | One part built by an AI agent from your spec, and measured against it ([process.md](process.md#ai-rule)) |

## The labs on your project

| Session | Lab | On your project |
|---|---|---|
| 0 | HTTP and MQTT | Any Wi-Fi board. Pick the track, order the parts, write the proposal |
| 1 | Radio | **Kit check.** Measure where your product will live: a corridor, a field, a workshop, or on the moving robot or collar |
| 2 | Thread mesh | Give the roles to your parts: which node routes and which one sleeps |
| 3 | CoAP | The resources are your real sensor and your real actuator |
| 4 | Real sensors | **Design review.** The trust audit runs on the sensor your product depends on |
| 5 | Border Router | The same lab; your data crosses the boundary |
| 6 | DTLS | The threat model is written for your actuator's command |
| 7 | Fleet | **Verification.** A battery node with the INA219 reports real voltage and current; the dashboard shows your data |
| 8 | Integration | The fail-safe acts on your real actuator: the motor stops or the valve closes |
| Final | Pitch | **Acceptance.** The working system, then the pitch |

## Parts

Each pair keeps the course kit of the [README](../README.md#hardware). Each team
adds the pack of its track and, for the battery node, an INA219 current monitor,
a TP4056 charger and a one-cell LiPo battery. Reference prices in COP, read on the
shops' pages on December 18, 2026 (pack A: July 2026). Check price and stock
before buying, and write a second source in your proposal.

| Pack | Parts, with the price read and the shop | Read so far | Still to price |
|---|---|---|---|
| Every team | INA219 $7,497 (Vistronica); TP4056 $4,500 (Ferretrónica) | ≈ $12,000 | One-cell LiPo battery |
| A | Mini pump, motor driver, flow sensor, DS18B20, servo | $50,000–90,000 | — |
| B | MPU6050 IMU $15,470 (Sigma Electrónica); two A2212 brushless motors $42,007 each and two 30 A ESCs $33,023 each (Vistronica) | ≈ $165,000 | Propellers and guards, 12 V current-limited supply, the arm and its clamp |
| C | Two-wheel chassis with gear motors and encoder discs $37,300 (Electronilab); TB6612FNG driver $7,081 (Vistronica) | ≈ $45,000 | Two optical encoder detectors, a distance sensor, batteries |
| D | NEMA 17 stepper $62,900 (Electronilab, out of stock on the day); A4988 driver $8,000 (Ferretrónica); inductive sensor LJ12A3-4-Z/BX $21,300 and two MAX485 modules at $5,900 (Electronilab) | ≈ $104,000 | Emergency-stop button, relay, 12 V supply |
| E | MPU6050 $15,470 (Sigma Electrónica); NEO-6M GNSS $35,500 (Electronilab) | ≈ $51,000 | Buzzer |
| F | Two SN65HVD230 CAN transceivers at $17,900 and NEO-6M $35,500 (Electronilab); MPU6050 $15,470 (Sigma Electrónica) | ≈ $87,000 | microSD module, a second board to play the vehicle |

Other local shops: Didácticas Electrónicas, Suconel.

## Bench safety

- **Every track:** the actuator is powered from its own supply, never from a GPIO
  or the board's 3V3 pin. A LiPo battery is charged only through its charger
  module, and never left charging alone.
- **Track B:** propeller guards, the arm clamped to the bench, eye protection and
  a current-limited supply.
- **Track D:** 12–24 V DC only. No mains wiring.
