# Module 02 (Walk): Inter-Container Telemetry & Geo-Tagged Capture

## Objective
Now that the NUC is operating headlessly over SSH from your Windows PC and can read `/dev/video0` inside a container, introduce the second half of the onboard architecture: the **Simulated Pilot**.

In this module, you will run two separate containers that communicate over a private internal network (`drone-net`), stamp real webcam photographs with simulated GPS coordinates and altitude, and test **Outcome 1 (Fault Containment)** by unplugging the webcam mid-mission.

By the end of this module, you will have:
1. Created a private Podman bridge network (`drone-net`) for internal container-to-container messaging.
2. Prepared a persistent host storage directory (`/var/log/mission-logs`) with proper permissions.
3. Built and launched the **Simulated Pilot** (`flight-sim`) and **Mission Software** (`optical-payload`) containers.
4. Verified geo-tagged `.jpg` frames and structured JSON logs (`sortie.jsonl`) on the NUC.
5. Performed a live hardware disconnect test to confirm workload isolation.

---

## Prerequisites
* **Edge Node:** Intel NUC running headlessly on your local network, accessed via SSH from your Windows PC (completed in **[module_01_crawl_hardware_io.md](module_01_crawl_hardware_io.md)**).
* **Mission Sensor:** USB webcam plugged into `/dev/video0` on the NUC.

---

## Part 1: Prepare Internal Networking & Persistent Storage

### Step 1.1: Create an Isolated Container Network
Create a private virtual network bridge named `drone-net`. Containers attached to this network can resolve each other by container name over DNS without exposing telemetry ports to your home or office LAN:

```bash
podman network create drone-net
podman network inspect drone-net
```

### Step 1.2: Create the Persistent Mission Log Directory
Create a system-level directory on the NUC to store mission telemetry logs and captured camera frames across container restarts:

```bash
sudo mkdir -p /var/log/mission-logs/frames
sudo chown -R $USER:$USER /var/log/mission-logs
```

---

## Part 2: Build the Mission Container Image

Rather than installing `fswebcam` and Python libraries manually inside an interactive shell every time, package both the mission payload script (`payload.py`) and the simulated flight controller script (`sim.py`) cleanly into a reusable container image.

### Step 2.1: Create a Working Build Directory
Create a folder on the NUC to hold your build files:

```bash
mkdir -p ~/edge-lab-build
cd ~/edge-lab-build
```

### Step 2.2: Create the Payload Script (`payload.py`)
Create `payload.py`, which listens for incoming `MAVLink` `GLOBAL_POSITION_INT` telemetry packets on UDP port `14550`, captures a webcam frame every 5 seconds, and appends a geo-tagged record to `/data/sortie.jsonl`:

```bash
cat << 'EOF' > ~/edge-lab-build/payload.py
import json
import os
import subprocess
import time
from datetime import datetime, timezone
from pymavlink import mavutil

LOG_FILE = "/data/sortie.jsonl"
FRAMES_DIR = "/data/frames"
CAMERA_DEVICE = os.environ.get("CAMERA_DEVICE", "/dev/video0")

os.makedirs(FRAMES_DIR, exist_ok=True)

print(f"[payload] Listening for MAVLink telemetry on udp:0.0.0.0:14550...", flush=True)
mav = mavutil.mavlink_connection("udp:0.0.0.0:14550")

latest_pos = {"lat": 0.0, "lon": 0.0, "alt_m": 0.0}
last_capture = 0.0

while True:
    msg = mav.recv_match(type="GLOBAL_POSITION_INT", blocking=True, timeout=2.0)
    if msg:
        latest_pos = {
            "lat": round(msg.lat / 1e7, 7),
            "lon": round(msg.lon / 1e7, 7),
            "alt_m": round(msg.relative_alt / 1000.0, 2),
        }

    now = time.time()
    if now - last_capture >= 5.0:
        last_capture = now
        ts = datetime.now(timezone.utc).strftime("%Y%m%dT%H%M%SZ")
        frame_name = f"frame_{ts}.jpg"
        frame_path = os.path.join(FRAMES_DIR, frame_name)

        result = subprocess.run(
            ["fswebcam", "-d", CAMERA_DEVICE, "-r", "640x480", "--no-banner", frame_path],
            capture_output=True,
            text=True,
        )

        record = {
            "timestamp_utc": ts,
            "telemetry": latest_pos,
            "camera_device": CAMERA_DEVICE,
            "status": "OK" if result.returncode == 0 else "CAMERA_ERROR",
            "image_file": frame_name if result.returncode == 0 else None,
        }

        if result.returncode != 0:
            record["error_detail"] = result.stderr.strip()
            print(f"[payload] WARNING: Camera capture failed: {record['error_detail']}", flush=True)
        else:
            print(f"[payload] Captured {frame_name} @ {latest_pos}", flush=True)

        with open(LOG_FILE, "a", encoding="utf-8") as f:
            f.write(json.dumps(record) + "\n")
EOF
```

### Step 2.3: Create the Simulated Pilot Script (`sim.py`)
Create `sim.py`, which simulates a drone flying a steady northward track at 50 meters altitude and broadcasts `HEARTBEAT` and `GLOBAL_POSITION_INT` MAVLink packets once per second to `optical-payload:14550`:

```bash
cat << 'EOF' > ~/edge-lab-build/sim.py
import time
from pymavlink import mavutil

mav = mavutil.mavlink_connection("udpout:optical-payload:14550")
lat = 368508000   # 36.8508000 N
lon = -759779000  # -75.9779000 W
alt = 50000       # 50.0 meters

print("[flight-sim] Broadcasting simulated MAVLink telemetry...", flush=True)
while True:
    mav.mav.heartbeat_send(
        mavutil.mavlink.MAV_TYPE_QUADROTOR,
        mavutil.mavlink.MAV_AUTOPILOT_GENERIC,
        0, 0, 0,
    )
    mav.mav.global_position_int_send(
        int(time.time() * 1000) % 1000000,
        lat, lon, alt, alt,
        500, 0, 0, 0,
    )
    lat += 150
    time.sleep(1)
EOF
```

### Step 2.4: Create the `Containerfile` and Build the Image
Create a `Containerfile` based on Fedora that pre-installs `fswebcam` and `pymavlink` and copies both scripts into `/app/`, then build the local image tagged `localhost/optical-payload:latest`:

```bash
cat << 'EOF' > ~/edge-lab-build/Containerfile
FROM registry.fedoraproject.org/fedora:latest

RUN dnf install -y fswebcam python3-pip && \
    pip install --no-cache-dir pymavlink && \
    dnf clean all

WORKDIR /app
COPY payload.py /app/payload.py
COPY sim.py /app/sim.py

CMD ["python3", "/app/payload.py"]
EOF

podman build -t localhost/optical-payload:latest ~/edge-lab-build
```

---

## Part 3: Launch Both Containers & Verify Telemetry Correlation

### Step 3.1: Start the Mission Software Container (`optical-payload`)
Launch `optical-payload` attached to `drone-net`, with `/dev/video0` passed through and `/var/log/mission-logs` mounted:

```bash
podman run -d \
  --name optical-payload \
  --network drone-net \
  --device /dev/video0:/dev/video0 \
  --group-add keep-groups \
  --security-opt label=disable \
  -v /var/log/mission-logs:/data:Z \
  localhost/optical-payload:latest
```

### Step 3.2: Start the Simulated Pilot Container (`flight-sim`)
Launch a second isolated container named `flight-sim` on the same `drone-net` network using `/app/sim.py`:

```bash
podman run -d \
  --name flight-sim \
  --network drone-net \
  localhost/optical-payload:latest \
  python3 /app/sim.py
```

### Step 3.3: Inspect Logs & Geo-Tagged Output
Watch both containers run and confirm images and telemetry entries are being written to `/var/log/mission-logs`:

```bash
podman ps
podman logs --tail 10 optical-payload
tail -n 5 /var/log/mission-logs/sortie.jsonl
ls -lh /var/log/mission-logs/frames/
```

---

## Part 4: Fault Containment Drill (Outcome 1 Verification)

Test whether separating the pilot and camera workloads prevents a physical sensor disconnect from bringing down the entire mission stack:

1. Walk over to the NUC and **physically unplug the USB webcam** while both containers are running.
2. Wait 10 seconds, then check the container status and logs from your Windows SSH session:
   ```bash
   podman ps
   podman logs --tail 5 optical-payload
   podman logs --tail 5 flight-sim
   ```
   * **Expected result:** `optical-payload` logs `WARNING: Camera capture failed` and records `"status": "CAMERA_ERROR"` in `sortie.jsonl`, while `flight-sim` keeps running completely uninterrupted.
3. Plug the USB webcam back into the NUC, wait 10 seconds, and verify `optical-payload` automatically resumes capturing frames on the next cycle.

### Clean Up Ad-Hoc Containers Before Module 03
Before moving to automated service management in Module 03, stop and remove these manually launched containers:

```bash
podman stop optical-payload flight-sim
podman rm optical-payload flight-sim
```

---

## Next Module
Right now, if the NUC reboots or loses power, neither container starts automatically—and if another USB video device is attached, `/dev/video0` might shift to `/dev/video1`. Proceed to **[module_03_run_resilience.md](module_03_run_resilience.md)** to make the hardware naming and service startup completely automatic.