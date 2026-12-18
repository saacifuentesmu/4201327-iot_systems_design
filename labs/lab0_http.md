# Lecture 1: Minimal IoT Implementation and Architecture

**Course:** IoT Systems Design  
**Target Hardware:** ESP32-C6 (Wi-Fi 6, Bluetooth 5, Zigbee/Thread)  
**Target Software:** Python (`tools/dashboard_http.py`)  
**Standard Reference:** ISO/IEC 30141:2024  

> **Setup session.** Any Wi-Fi board you have works today; this guide is checked on
> the ESP32-C6 only. This is also when your team picks its track and orders its
> parts ([project menu](../docs/projects.md)).

---

## Introduction to Lab 0: Minimal IoT Implementation

* **Objective:** Understand the basic architecture principles of IoT that **ISO/IEC 30141:2024** defines. Build a minimal IoT system that maps physical hardware to a digital application interface.
* **Core Technologies:** ESP32-C6 Microcontroller, Python, WebSockets/HTTP.

---

## What is an IoT System? 
*Defining the Paradigm (ISO/IEC 30141:2024)*

* **The Conceptual Shift:** An embedded device is not automatically an IoT device.
* **1. A Many-to-Many Digital Network:** The system must use network capabilities that support routing, not only simple point-to-point connections.
* **2. Physical World Interaction:** The system must have at least one component that interacts with the physical world through **sensing** or **actuating**.

![Network Topology Comparison: Point-to-Point vs. Mesh/Star](../docs/img/mesh-wifi-vs-ap.webp)

---

## The IoT Component Pattern
*Deconstructing the Node (§6.7.3)*

* In our lab, the **ESP32-C6** is a single **Component**. The standard defines an IoT Component by five categories of capabilities:
    1. **Transducer Capabilities:** Connecting the physical and digital (Sensing/Actuating).
    2. **Data Capabilities:** Processing, storing, and transferring data locally.
    3. **Interface Capabilities:** Connecting to networks, applications, and human users.
    4. **Supporting Capabilities:** Device management, security, and identity.
    5. **Latent Capabilities:** Potential functions not currently active or provisioned.

![ISO/IEC 30141 IoT Component Pattern Block Diagram](../docs/img/IoT_component.png)
![ISO/IEC 30141 IoT System Pattern Block Diagram](../docs/img/iot_system.png)

---

## Transducer Capabilities: Sensing vs. Actuating
*The Bridge Between Digital and Physical*

* **Sensing Capability:** Acquiring information from the physical world and converting it into a digital representation (Analog-to-Digital).
* **Actuating Capability:** Converting digital commands into physical actions that change the state of the physical world (Digital-to-Analog / PWM / GPIO).
* **The IoT Core Loop:** The constant interaction between data collection and system response.

![Signal Flow Diagram: ADC vs DAC/PWM](../docs/img/adc.png)


---

## Interface Capabilities
*Why a 'Network Interface' is Mandatory*

* **Network Interface Capability:** Defines how the device connects to the **many-to-many digital network** (e.g., 802.11 Wi-Fi).
* **Application Interface Capability:** How the component exposes its data and services to software (e.g., RESTful APIs, MQTT).
* **Human User Interface Capability:** Direct human interaction (e.g., physical buttons, local displays).

![IoT Protocol Stack](../docs/img/op-stack.webp)

---

## The Architecture of Lab 0
*Mapping the SCD to the ASD*

* **Sensing and Controlling Domain (SCD):** The ESP32-C6, which collects data and executes commands.
* **Application and Service Domain (ASD):** The Python dashboard, which provides logic and visualization.
* **The Goal:** Establish reliable, bidirectional communication.

```mermaid
graph LR
    subgraph SCD [Sensing & Controlling Domain]
        ESP[ESP32-C6 Node]
        Sensor[Simulated Sensor]
        LED[On-board LED]
        Sensor -->|ADC| ESP
        ESP -->|GPIO| LED
    end
    
    subgraph Network [Interface Capability]
        WIFI((Wi-Fi Router))
    end
    
    subgraph ASD [Application & Service Domain]
        Dash[Python Dashboard Server]
        UI[Web GUI / User Domain]
        Dash <-->|Localhost| UI
    end
    
    ESP <-->|WebSockets / HTTP| WIFI
    WIFI <-->|TCP/IP| Dash
    
    classDef domain fill:#f9f9f9,stroke:#333,stroke-width:2px;
    class SCD,ASD domain;
```

## Exercise Step 1: Launching the Application Domain
*Running the Dashboard*

**Objective:** Initialize the Application and Service Domain (ASD).

**Action:** Execute python tools/dashboard_http.py on your workstation.

**Under the Hood:** It starts a local server and provisions an Application Interface Capability that listens for edge devices.

```bash
~/Documents/4201327-IoT_Systems_Design_Labs/tools$ python3 dashboard_http.py 
[*] Dashboard running. Target ESP32 IP: 10.71.203.63
 * Serving Flask app 'dashboard'
 * Debug mode: off
```

## Exercise Step 2: Sensing Implementation
Simulating Telemetry

**Objective:** Implement a Sensing Capability.

**Action:** Flash the ESP32-C6 so that it transmits simulated data continuously.

```mermaid
sequenceDiagram
    participant S as ESP32-C6 (Transducer)
    participant N as Wi-Fi Network (Interface)
    participant D as Python Dashboard (ASD)
    
    Note over S, D: Sensing Capability Implementation
    
    loop Every 1 Second
        S->>S: Generate simulated sensor value
        S->>N: Format payload (JSON)
        N->>D: POST /telemetry {"temp": 24.5}
        D-->>N: 200 OK
        D->>D: Parse data & update UI graph
    end
```

## Exercise Step 3: Actuating Implementation
*Closing the Control Loop*

**Objective:** Implement an Actuating Capability.

**Action:** Toggle the on-board LED from the dashboard UI.

```mermaid
sequenceDiagram
    participant U as User (Web GUI)
    participant D as Python Dashboard (ASD)
    participant N as Wi-Fi Network (Interface)
    participant E as ESP32-C6 (Data Capability)
    participant L as Physical LED (Actuator)
    
    Note over U, L: Actuating Capability Implementation
    
    U->>D: Click "Toggle LED" Button
    D->>N: POST /command {"led_state": "ON"}
    N->>E: Route packet to ESP32-C6 IP
    E->>E: Parse JSON command
    E->>L: Drive GPIO Pin HIGH (3.3V)
    L-->>E: State Physically Changed
    E-->>N: 200 OK (Acknowledgment)
    N-->>D: Route Acknowledgment
    D-->>U: Update UI Toggle Color (Green)
```

## ESP32-C6 Firmware (Zephyr)

The firmware is in [`firmware/lab0_http/`](../firmware/lab0_http/). The Zephyr
application is prepared for you, but **four pieces are missing and you write them**:

```
firmware/lab0_http/
├── CMakeLists.txt                       # given
├── Kconfig                              # given - Wi-Fi credentials
├── prj.conf                             # TASK 1
├── sections-rom.ld                      # given - linker section for the resources
├── boards/
│   └── esp32c6_devkitc_hpcore.overlay   # given - the on-board RGB LED
└── src/main.c                           # TASKS 2, 3, 4
```

| | What you write | Capability |
|---|---|---|
| **TASK 1** | Four `CONFIG_` symbols in `prj.conf` | all four |
| **TASK 2** | `led_set()` — drive the WS2812 | Actuating |
| **TASK 3** | `sensor_handler()` — build the reading and respond | Sensing + Data |
| **TASK 4** | `control_handler()` — parse the command, actuate, reply | Actuating + Data |

A `TASK n` comment in the file marks each place. It says what is expected and how to
check it. The build system, the Wi-Fi association code and the HTTP resource
registration are done for you. They are support code, not architecture.

Work in order, **TASK 1 first**. The other three need the subsystems it enables.

A failing build prints many lines. **Read the first error, not the last**. If a task is
not done yet, the first line names it:

```
src/main.c:26:2: error: #error "TASK 1 is not done yet: add the four capability
symbols to prj.conf. ..."
```

The errors after that one have the same cause. Fix the named task and they all
disappear. When TASK 1 is done, the project builds and runs. It does nothing yet, and
that is your baseline. A `'control_cmd_descr' defined but not used` warning is
expected until TASK 4.

### 0. A warning about the "on-board LED"

The C6-DevKitC-1 does **not** have a simple GPIO LED. The only controllable LED is
an **addressable WS2812** on GPIO8. It expects a precise pulse train, not a level. A
GPIO write to it does nothing visible.

So the LED is a devicetree node driven through the `led_strip` API, declared in
`boards/esp32c6_devkitc_hpcore.overlay`:

```dts
&i2s_default {
	group1 {
		pinmux = <I2S_O_SD_GPIO8>;
	};
};

i2s_led: &i2s {
	status = "okay";
	dmas = <&dma 3>;
	dma-names = "tx";

	led_strip: ws2812@0 {
		compatible = "worldsemi,ws2812-i2s";
		reg = <0>;
		chain-length = <1>;
		color-mapping = <LED_COLOR_ID_GREEN LED_COLOR_ID_RED LED_COLOR_ID_BLUE>;
		reset-delay = <500>;
	};
};
```

Here you see the Zephyr model for the first time. The *board* description says which
pin the LED is on and how it is driven. `main.c` only asks for `DT_ALIAS(led_strip)`
and sets a colour. If you port the application to a board with a simple GPIO LED, only
the overlay changes.

**TASK 2** — in `led_set()`, replace the `TASK 2` comment and the `ARG_UNUSED(on);`
line with:

```c
	struct led_rgb pixel = { .r = 0, .g = 0, .b = 0 };

	if (on) {
		pixel.g = 0x40;
	}

	if (led_strip_update_rgb(strip, &pixel, 1) != 0) {
		LOG_ERR("Failed to drive LED");
	}
```

`strip` is resolved at the top of `main.c` from `DT_ALIAS(led_strip)`. Each channel is
`0x00`–`0xff`. Full scale is too bright when the board is on your desk, so `0x40` green
is enough. The `1` is the chain length: one LED on this board.

### 1. Wi-Fi credentials

Wi-Fi credentials are Kconfig symbols declared in the app's own `Kconfig`:

```kconfig
config LAB_WIFI_SSID
	string "Wi-Fi SSID"
	default "changeme"

config LAB_WIFI_PSK
	string "Wi-Fi password"
	default "changeme"
```

Set them for a build without editing tracked files. Run this from the application
directory. The `.` is the app, and it is `lab0_http/`, not `firmware/`:

```bash
source ~/zephyrproject/env.sh          # every new terminal needs this
cd firmware/lab0_http                  # the directory holding CMakeLists.txt

west build -p always -b esp32c6_devkitc/esp32c6/hpcore . \
  -- -DCONFIG_LAB_WIFI_SSID='"YourNetwork"' -DCONFIG_LAB_WIFI_PSK='"YourPassword"'
```

> The quoting is deliberate: Kconfig string values need their own quotes *inside* the
> shell quotes. `-DCONFIG_LAB_WIFI_SSID=YourNetwork` fails.

> `west: command not found` means you skipped the first line. Do not install anything.
> `west` is in the Zephyr venv, and `apt install west` is an unrelated package.

The ESP32-C6 radio is **2.4 GHz only**. A 5 GHz-only SSID will never associate.

### 2. Which subsystems get built

`prj.conf` selects which subsystems are built in, so every capability in the ISO model
maps to a line here.

**TASK 1** — append to `prj.conf`:

```conf
CONFIG_WIFI=y            # Network Interface Capability
CONFIG_HTTP_SERVER=y     # Application Interface Capability
CONFIG_JSON_LIBRARY=y    # Data Capability
CONFIG_LED_STRIP=y       # Actuating Capability
```

Everything else the project needs is already there: networking, DHCP, the HTTP parser.
Each of these four maps to exactly one capability. Your DDR must explain this mapping.

### 3. Sensing capability — `GET /api/sensor`  ·  TASK 3

Zephyr's HTTP server is declarative: a resource is bound to a service at build time,
and your callback runs when a request arrives. The registration is already written:

```c
HTTP_RESOURCE_DEFINE(sensor_resource, iot_service, "/api/sensor", &sensor_resource_detail);
```

In `sensor_handler()`, replace the `TASK 3` comment and the two `ARG_UNUSED` lines
with:

```c
	if (status != HTTP_SERVER_REQUEST_DATA_FINAL) {
		return 0;
	}

	/* Simulated reading: 20.0 - 29.9 degC */
	uint32_t tenths = 200 + (sys_rand32_get() % 100);
	int len = snprintf(body, sizeof(body), "{\"temperature\": %u.%u}", tenths / 10,
			   tenths % 10);

	LOG_INF("Telemetry requested, sent: %s", body);

	response_ctx->status = HTTP_200_OK;
	response_ctx->headers = headers;
	response_ctx->header_count = ARRAY_SIZE(headers);
	response_ctx->body = body;
	response_ctx->body_len = len;
	response_ctx->final_chunk = true;

	return 0;
```

Understand two things before you continue. They apply to much more than this lab.

**The callback runs more than once per request.** It runs while the request arrives
and again when the request is complete. Only the final call expects a response. That is
the reason for the early return. A GET has no body and *still* gets an earlier callback.
Without the early return, the client receives a truncated or empty reply.

**You answer by filling a struct, not by calling a send function.** `status`,
`headers`/`header_count`, `body`/`body_len`, and `final_chunk = true` (you have no
more data). The field is named `temperature` because that is what the dashboard reads.

```bash
curl http://<board-ip>/api/sensor
# {"temperature": 24.7}
```

### 4. Actuating capability — `POST /api/control`  ·  TASK 4

This endpoint receives data, so it has one more possible error than TASK 3. Inside the
`if (status == HTTP_SERVER_REQUEST_DATA_FINAL)` block, replace the `TASK 4` comment,
the two `ARG_UNUSED` lines and the `cursor = 0;` with:

```c
		struct control_cmd cmd = { 0 };
		int ret = json_obj_parse(payload, cursor, control_cmd_descr,
					 ARRAY_SIZE(control_cmd_descr), &cmd);

		if (ret == BIT_MASK(ARRAY_SIZE(control_cmd_descr))) {
			LOG_INF("Actuating command received, LED state: %d", cmd.state);
			led_set(cmd.state);
		} else {
			LOG_WRN("Could not parse control payload (ret %d)", ret);
		}

		cursor = 0;

		response_ctx->status = HTTP_200_OK;
		response_ctx->headers = headers;
		response_ctx->header_count = ARRAY_SIZE(headers);
		response_ctx->body = ok_body;
		response_ctx->body_len = sizeof(ok_body) - 1;
		response_ctx->final_chunk = true;
```

**The body can arrive in pieces.** Even a 12-byte payload can be split across
several callbacks. For that reason, the code above the block accumulates the pieces in
`payload` and parses only at `..._DATA_FINAL`. Read that accumulation code. Without this
pattern, the parser works on your desk and fails on a busy network.

**`json_obj_parse()` does not return 0 on success.** It returns a *bitmask* with one
bit per field it filled, so success is `ret == BIT_MASK(ARRAY_SIZE(control_cmd_descr))`.
The usual bug here is to treat a non-zero return as an error.

```bash
curl -X POST http://<board-ip>/api/control \
     -H 'Content-Type: application/json' -d '{"state": 1}'
# {"status": "ok"}   and the LED turns green
```

### 5. The linker section

Each `HTTP_SERVICE_DEFINE` needs a matching iterable ROM section or the resource list
does not link:

```
/* sections-rom.ld */
ITERABLE_SECTION_ROM(http_resource_desc_iot_service, Z_LINK_ITERABLE_SUBALIGN)
```

```cmake
zephyr_linker_sources(SECTIONS sections-rom.ld)
zephyr_linker_section(NAME http_resource_desc_iot_service
  KVMA RAM_REGION GROUP RODATA_REGION)
```

The section name must be `http_resource_desc_<service name>`. If you rename the service
in `HTTP_SERVICE_DEFINE`, rename the section too, or you get
`undefined reference to _http_resource_desc_..._list_start` at link time.

---

## System Integration & Verification

### Step 1: Build and flash

```bash
source ~/zephyrproject/env.sh
cd firmware/lab0_http

west build -p always -b esp32c6_devkitc/esp32c6/hpcore . \
  -- -DCONFIG_LAB_WIFI_SSID='"YourNetwork"' -DCONFIG_LAB_WIFI_PSK='"YourPassword"'
west flash
```

### Step 2: Read the node's IP address

Open the console **on the UART port** (`/dev/ttyUSB0`) and reset the board:

```bash
west espressif monitor -p /dev/ttyUSB0
```

> **ESP32-C6 Super Mini?** It has only the native USB port. Add
> `-DEXTRA_CONF_FILE=usb_console.conf -DEXTRA_DTC_OVERLAY_FILE=usb_console.overlay` to
> the `west build` line, and open the monitor on `/dev/ttyACM0` instead.

```
[00:00:03.412] <inf> lab0_http: Connecting to "YourNetwork"...
[00:00:06.918] <inf> lab0_http: IPv4 address: 192.168.1.100
[00:00:06.918] <inf> lab0_http: Associated with "YourNetwork"
[00:00:06.925] <inf> lab0_http: HTTP server listening on port 80
```

Confirm that the node answers before you use the dashboard:

```bash
curl http://192.168.1.100/api/sensor
# {"temperature": 24.7}

curl -X POST http://192.168.1.100/api/control \
     -H 'Content-Type: application/json' -d '{"state": 1}'
# {"status": "ok"}
```

The LED should turn green on the second command. If `curl` works and the dashboard
does not, the problem is in the dashboard's `ESP32_IP`, not the firmware.

### Step 3: Launch the Application Domain

Put the address from step 2 into `tools/dashboard_http.py`:

```python
# --- Network Configuration ---
ESP32_IP = "192.168.1.100"  # <-- Update this!
```

```bash
python3 tools/dashboard_http.py
```

Open `http://localhost:5000`.

### Step 4: Verify both capabilities

- **Sensing:** the "Live Telemetry" graph gets a new point every 1.5 s and the status
  shows "Connected. Live data stream active."
- **Actuating:** "Turn ON" / "Turn OFF" changes the on-board RGB LED, and each POST
  is logged on the serial console.

### When something breaks

| Symptom | Cause |
|---|---|
| `Wi-Fi association failed` | Wrong PSK, or a 5 GHz-only SSID. The C6 is 2.4 GHz only |
| Boots, no `IPv4 address` line | Associated but no DHCP lease; check the AP's DHCP pool |
| Console silent, board flashes fine | You are on `/dev/ttyACM0`; the console is on the UART port (Super Mini: build with the USB console options) |
| `Wi-Fi association failed (4)` on a Super Mini right next to the AP | Weak Wi-Fi on that board: our Super Minis heard the AP about 20 dB weaker than a DevKitC, and one heard nothing at all. Move it closer to the AP or replace the board |
| `curl` times out | Node and workstation are on different subnets, or AP client isolation is on |
| LED never lights | Overlay missing from the build. Confirm that `boards/` is next to `CMakeLists.txt` |
| `undefined reference to _http_resource_desc_*` | Linker section name does not match the service name |
