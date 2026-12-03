# Optional Extension: Physical Flight Controller Bridge (Elegoo UNO R3)

## Objective

In **Modules 02 and 03**, the `flight-sim` container (`sim.py`) generated synthetic altitude and GPS coordinates purely in software. Once your Intel NUC is running reliably as an autonomous edge node, you can swap that software simulator for **real physical hardware** using the **Elegoo UNO R3 Most Complete Starter Kit**.

In this optional extension, you will wire an **HC-SR04 ultrasonic rangefinder** to the Elegoo UNO R3, stream real-time distance measurements over USB serial into the Fedora NUC, and translate those live readings into `MAVLink` altitude packets—stamping real webcam photos with physical height data without changing a single line of `optical-payload`.

```text
┌───────────────────────────┐   USB Serial     ┌───────────────────────────────────────────┐
│   Elegoo UNO R3 Board     │ ───────────────► │       NUC — Edge Node (Fedora Linux)      │
│  + HC-SR04 Ultrasonic     │  (/dev/flight-   │                                           │
│    (Physical Altitude)    │    controller)   │  ┌─────────────────┐   ┌───────────────┐  │
└───────────────────────────┘                  │  │ hardware-bridge │──►│optical-payload│  │
                                               │  │  (bridge.py)    │   │ (payload.py)  │  │
                                               │  └─────────────────┘   └───────┬───────┘  │
                                               └────────────────────────────────┼──────────┘
                                                                                │ USB
                                                                      ┌─────────▼─────────┐
                                                                      │  Real USB Webcam  │
                                                                      │ (/dev/drone-camera)│
                                                                      └───────────────────┘
```

## Hardware Needed (From the Elegoo UNO R3 Most Complete Starter Kit)

* **Elegoo UNO R3** microcontroller board + blue USB-B cable
* **HC-SR04 Ultrasonic Sensor** module (4 pins: `VCC`, `Trig`, `Echo`, `GND`)
* **Solderless Breadboard** and **4 Male-to-Male DuPont Jumper Wires**
* **Workstation (Windows PC):** With the free **Arduino IDE** installed (<https://www.arduino.cc/en/software>) to flash the sketch onto the Elegoo board once.

## Part 1: Wire & Flash the Elegoo UNO R3 (On Your Windows PC)

### Step 1.1: Wire the HC-SR04 Sensor to the Elegoo UNO R3

Seat the HC-SR04 ultrasonic sensor into the solderless breadboard and connect four jumper wires to the Elegoo UNO R3 headers:

| HC-SR04 Pin | Elegoo UNO R3 Pin | Purpose |
| :--- | :--- | :--- |
| **`VCC`** | **`5V`** | Sensor power supply |
| **`Trig`** | **`D9`** (Digital Pin 9) | Ultrasonic pulse trigger |
| **`Echo`** | **`D10`** (Digital Pin 10) | Echo return pulse timer |
| **`GND`** | **`GND`** | Common ground |

### Step 1.2: Upload the Ultrasonic Telemetry Sketch

1. Connect the Elegoo UNO R3 to your Windows PC via USB and open the **Arduino IDE**.
2. Select **Tools → Board → Arduino AVR Boards → Arduino Uno**, and choose the active USB COM port under **Tools → Port**.
3. Paste the following sketch into the editor and click **Upload** (`→`):

```cpp
const int TRIG_PIN = 9;
const int ECHO_PIN = 10;

void setup() {
  Serial.begin(115200);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
}

void loop() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  long duration = pulseIn(ECHO_PIN, HIGH, 30000);
  float distance_cm = (duration > 0) ? (duration * 0.0343) / 2.0 : 0.0;

  Serial.print("ALT_CM:");
  Serial.println(distance_cm, 1);

  delay(250);
}
```

4. Open **Tools → Serial Monitor** (`115200` baud) and wave your hand in front of the sensor. You should see live lines like `ALT_CM:42.5` updating four times per second. Close the Serial Monitor and unplug the Elegoo from your Windows PC.

## Part 2: Connect & Pin the Elegoo on the Fedora NUC

### Step 2.1: Plug the Elegoo into the NUC and Identify Its USB Port

SSH into your Fedora NUC from Windows Terminal or PowerShell (`ssh <your-nuc-user>@<nuc-ip-address>`) and plug the Elegoo UNO R3 into an open USB port on the NUC. Check the kernel log and device node:

```bash
dmesg | tail -n 10
ls -l /dev/ttyACM* /dev/ttyUSB* 2>/dev/null
```

*(Note: Genuine Arduino/ATmega16U2 boards appear as `/dev/ttyACM0`, while Elegoo boards using the CH340 USB-to-serial chip appear as `/dev/ttyUSB0`.)*

### Step 2.2: Grant Serial Port Group Access (`dialout`)

In Linux, USB serial ports belong to the `dialout` group. Add your user account to `dialout`:

```bash
sudo usermod -aG dialout $USER
```

### Step 2.3: Pin the Elegoo with a Persistent `udev` Rule (`/dev/flight-controller`)

Query the vendor and product IDs of your connected Elegoo serial device (replace `ttyUSB0` with `ttyACM0` if your board enumerated as `ttyACM0`):

```bash
udevadm info --attribute-walk --name=/dev/ttyUSB0 | grep -E 'ATTRS\{idVendor\}|ATTRS\{idProduct\}' | head -n 4
```

Create `/etc/udev/rules.d/99-flight-controller.rules` using the exact `idVendor` and `idProduct` values returned above (common Elegoo CH340 IDs are `1a86` / `7523`; genuine Uno IDs are `2341` / `0043`):

```bash
sudo tee /etc/udev/rules.d/99-flight-controller.rules > /dev/null << 'EOF'
SUBSYSTEM=="tty", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", SYMLINK+="flight-controller", GROUP="dialout", MODE="0660"
EOF

sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=tty
ls -l /dev/flight-controller
```

## Part 3: Build the Serial-to-MAVLink Bridge Container

### Step 3.1: Create `bridge.py`

Create `bridge.py` inside `~/edge-lab-build/`. It reads `ALT_CM:<value>` lines from `/dev/flight-controller` and converts the measured centimeters into meters inside standard `MAVLink` `GLOBAL_POSITION_INT` packets sent to `optical-payload:14550`:

```bash
cat << 'EOF' > ~/edge-lab-build/bridge.py
import os
import time
import serial
from pymavlink import mavutil

SERIAL_PORT = os.environ.get("SERIAL_PORT", "/dev/flight-controller")
BAUD_RATE = int(os.environ.get("BAUD_RATE", "115200"))

print(f"[hardware-bridge] Opening {SERIAL_PORT} at {BAUD_RATE} baud...", flush=True)
ser = serial.Serial(SERIAL_PORT, BAUD_RATE, timeout=1.0)
mav = mavutil.mavlink_connection("udpout:optical-payload:14550")

lat = 368508000   # Fixed bench latitude (36.8508000 N)
lon = -759779000  # Fixed bench longitude (-75.9779000 W)
alt_mm = 0

while True:
    raw = ser.readline().decode("utf-8", errors="ignore").strip()
    if raw.startswith("ALT_CM:"):
        try:
            alt_cm = float(raw.split(":", 1)[1])
            alt_mm = int(alt_cm * 10)  # Convert cm to millimeters for MAVLink
        except ValueError:
            continue

        mav.mav.heartbeat_send(
            mavutil.mavlink.MAV_TYPE_QUADROTOR,
            mavutil.mavlink.MAV_AUTOPILOT_GENERIC,
            0, 0, 0,
        )
        mav.mav.global_position_int_send(
            int(time.time() * 1000) % 1000000,
            lat, lon, alt_mm, alt_mm,
            0, 0, 0, 0,
        )
EOF
```

### Step 3.2: Update the `Containerfile` with `pyserial` and Rebuild

Add `pyserial` and `bridge.py` to `~/edge-lab-build/Containerfile` and rebuild the image for root's Quadlet store:

```bash
cat << 'EOF' > ~/edge-lab-build/Containerfile
FROM registry.fedoraproject.org/fedora:latest

RUN dnf install -y fswebcam python3-pip && \
    pip install --no-cache-dir pymavlink pyserial && \
    dnf clean all

WORKDIR /app
COPY payload.py /app/payload.py
COPY sim.py /app/sim.py
COPY bridge.py /app/bridge.py

CMD ["python3", "/app/payload.py"]
EOF

sudo podman build -t localhost/optical-payload:latest ~/edge-lab-build
```

## Part 4: Swap `flight-sim` for `hardware-bridge` in Quadlets

### Step 4.1: Stop the Software Simulator & Create `hardware-bridge.container`

Stop `flight-sim.service` so only the physical Elegoo board sends telemetry, then define `/etc/containers/systemd/hardware-bridge.container`:

```bash
sudo systemctl stop flight-sim.service

sudo tee /etc/containers/systemd/hardware-bridge.container > /dev/null << 'EOF'
[Unit]
Description=Elegoo UNO R3 Serial-to-MAVLink Hardware Bridge
After=network-online.target drone-net-network.service optical-payload.service
Requires=drone-net-network.service optical-payload.service

[Container]
Image=localhost/optical-payload:latest
ContainerName=hardware-bridge
Network=drone-net.network
AddDevice=/dev/flight-controller:/dev/flight-controller
GroupAdd=keep-groups
SecurityLabelDisable=true
Exec=python3 /app/bridge.py

[Service]
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl start hardware-bridge.service
```

### Step 4.2: Verify Live Physical Altitude in Mission Logs

Move your hand or a flat target closer to and farther from the HC-SR04 ultrasonic sensor on your desk, then watch `sortie.jsonl` update `alt_m` in real time:

```bash
tail -f /var/log/mission-logs/sortie.jsonl
```

* **Pass criteria:** Each new JSON record in `sortie.jsonl` captures a real webcam frame while `alt_m` reflects the exact physical distance (in meters) measured by your Elegoo UNO R3 ultrasonic sensor.
* **Switching back:** To return to the pure-software simulator at any time, run `sudo systemctl stop hardware-bridge.service && sudo systemctl start flight-sim.service`.