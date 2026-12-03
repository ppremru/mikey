# Module 03 (Run): Deterministic Hardware Naming & Unattended Recovery

## Objective
Ad-hoc `podman run` commands are great for interactive testing, but an autonomous edge node cannot rely on a human typing commands after a power cycle—nor can it trust that a USB camera will always enumerate as `/dev/video0`.

In this final module, you will harden the NUC so that:
1. A custom Linux **`udev` rule** assigns the physical webcam a permanent, predictable device symlink (`/dev/drone-camera`) regardless of USB port or boot enumeration order.
2. Declarative **Podman Quadlet** unit files integrate `drone-net`, `flight-sim`, and `optical-payload` directly into **`systemd`**, enforcing startup order and automatic restarts.
3. Cutting and restoring power to the NUC automatically brings the entire stack online and resumes geo-tagged logging with zero manual intervention (**Outcome 3**).

---

## Prerequisites
* **Edge Node:** Intel NUC accessed headlessly over SSH from your Windows PC, with `~/edge-lab-build` and `/var/log/mission-logs` prepared in **[module_02_walk_telemetry_link.md](module_02_walk_telemetry_link.md)**.
* **Mission Sensor:** USB webcam plugged into the NUC.
* **Optional BIOS Setting:** If you enabled **After Power Failure → Power On** in **[module_00_setup_nuc_baseline.md](module_00_setup_nuc_baseline.md)**, the NUC will boot automatically as soon as wall power returns.

---

## Part 1: Pin the USB Webcam with a Persistent `udev` Rule

When Linux boots, `/dev/video0` and `/dev/video1` are assigned dynamically in the order devices respond. A `udev` rule matches your camera's hardware vendor ID, product ID, and capture interface index (`index=="0"`) to create a permanent alias at `/dev/drone-camera`.

### Step 1.1: Query the Webcam's Hardware Attributes
Inspect the `udev` properties of `/dev/video0` to retrieve its exact `idVendor` and `idProduct` hex codes:

```bash
udevadm info --attribute-walk --name=/dev/video0 | grep -E 'ATTRS\{idVendor\}|ATTRS\{idProduct\}|ATTR\{index\}' | head -n 6
```

Note the four-character `idVendor` (for example, `046d`) and `idProduct` (for example, `0825`) values returned for your specific webcam.

### Step 1.2: Create `/etc/udev/rules.d/99-drone-camera.rules`
Write a `udev` rule using your webcam's `idVendor` and `idProduct` (replace `046d` and `0825` below with the exact values from Step 1.1 if yours differ):

```bash
sudo tee /etc/udev/rules.d/99-drone-camera.rules > /dev/null << 'EOF'
SUBSYSTEM=="video4linux", ATTRS{idVendor}=="046d", ATTRS{idProduct}=="0825", ATTR{index}=="0", SYMLINK+="drone-camera", GROUP="video", MODE="0660"
EOF
```

### Step 1.3: Reload `udev` Rules and Verify `/dev/drone-camera`
Trigger `udev` so the new rule takes effect immediately without rebooting:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=video4linux
ls -l /dev/drone-camera
```

* **Pass criteria:** `/dev/drone-camera` appears as a symbolic link pointing to `video0` (for example, `/dev/drone-camera -> video0`).

---

## Part 2: Configure Podman Quadlets (`systemd` Integration)

Podman **Quadlets** let you define containers and networks as clean declarative files inside `/etc/containers/systemd/`. When the NUC boots, `systemd` automatically translates these files into native system services with full dependency ordering and restart supervision.

### Step 2.1: Build the Container Image into Root Storage
Because system-level Quadlets in `/etc/containers/systemd/` run as `root` at boot, build `localhost/optical-payload:latest` into root's Podman image store so `systemd` finds it immediately offline:

```bash
sudo podman build -t localhost/optical-payload:latest ~/edge-lab-build
```

### Step 2.2: Define the Network Quadlet (`drone-net.network`)
Create the `drone-net` network definition so `systemd` ensures the virtual bridge exists before either container starts:

```bash
sudo tee /etc/containers/systemd/drone-net.network > /dev/null << 'EOF'
[Unit]
Description=Internal Drone Telemetry Bridge Network

[Network]
NetworkName=drone-net
EOF
```

### Step 2.3: Define the Mission Software Quadlet (`optical-payload.container`)
Create the service definition for `optical-payload`. Notice that it maps `/dev/drone-camera` (the deterministic `udev` symlink) into `/dev/video0` inside the container, sets `CAMERA_DEVICE=/dev/video0`, and configures `Restart=always`:

```bash
sudo tee /etc/containers/systemd/optical-payload.container > /dev/null << 'EOF'
[Unit]
Description=Optical Mission Payload Container
After=network-online.target drone-net-network.service
Requires=drone-net-network.service

[Container]
Image=localhost/optical-payload:latest
ContainerName=optical-payload
Network=drone-net.network
AddDevice=/dev/drone-camera:/dev/video0
GroupAdd=keep-groups
SecurityLabelDisable=true
Environment=CAMERA_DEVICE=/dev/video0
Volume=/var/log/mission-logs:/data:Z

[Service]
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
```

*(Note: Because `optical-payload.service` runs as a system `systemd` service, it seamlessly appends to your existing `/var/log/mission-logs/sortie.jsonl` file while writing newly captured frames under `root:root` ownership.)*

### Step 2.4: Define the Simulated Pilot Quadlet (`flight-sim.container`)
Create the service definition for `flight-sim` with `After=optical-payload.service` so telemetry starts right after the listener socket is ready:

```bash
sudo tee /etc/containers/systemd/flight-sim.container > /dev/null << 'EOF'
[Unit]
Description=Simulated Flight Controller (MAVLink Telemetry)
After=network-online.target drone-net-network.service optical-payload.service
Requires=drone-net-network.service optical-payload.service

[Container]
Image=localhost/optical-payload:latest
ContainerName=flight-sim
Network=drone-net.network
Exec=python3 /app/sim.py

[Service]
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
```

### Step 2.5: Reload `systemd` and Start the Managed Stack
Reload the `systemd` daemon so it generates the Quadlet service units, then start both services:

```bash
sudo systemctl daemon-reload
sudo systemctl start optical-payload.service flight-sim.service
sudo systemctl status optical-payload.service flight-sim.service --no-pager
```

---

## Part 3: Unattended Power-Loss Recovery Drill (Outcome 3 Verification)

Now verify that the NUC recovers autonomously from a hard power cut with no monitor, keyboard, or human login required to start the mission stack.

### Step 3.1: Note the Latest Log Entry Before Power Cut
From your Windows SSH terminal, record the timestamp of the most recent entry in `sortie.jsonl`:

```bash
tail -n 2 /var/log/mission-logs/sortie.jsonl
```

### Step 3.2: Cut and Restore Power to the NUC
1. Walk over to the NUC and **unplug the DC power barrel** from the back of the unit (simulating a sudden battery loss). Your Windows SSH session will freeze or disconnect.
2. Wait **10 seconds**, then plug the power cord back into the NUC. *(If you did not enable BIOS auto-power-on in Module 00, press the physical power button once.)*
3. Wait roughly **45–60 seconds** for Fedora Linux to boot headlessly.

### Step 3.3: Verify Autonomous Recovery Over SSH
Reconnect from Windows Terminal or PowerShell (`ssh <your-nuc-user>@<nuc-ip-address>`) and verify all three layers of recovery:

```bash
# 1. Confirm udev recreated the deterministic camera symlink
ls -l /dev/drone-camera

# 2. Confirm systemd started both Quadlet services automatically at boot
sudo systemctl is-active optical-payload.service flight-sim.service

# 3. Confirm new geo-tagged frames were logged immediately after boot
tail -n 5 /var/log/mission-logs/sortie.jsonl
ls -lht /var/log/mission-logs/frames/ | head -n 6
```

* **Pass criteria:**
  * `/dev/drone-camera` points to the active video device.
  * Both `optical-payload.service` and `flight-sim.service` report `active`.
  * `sortie.jsonl` and `/var/log/mission-logs/frames/` contain brand-new timestamps generated automatically after reboot without any manual `podman` or `systemctl` commands.

---

## Lab Summary
You have transformed an Intel NUC running Fedora Linux from an unconfigured bench computer into an isolated, self-recovering autonomous edge node—progressing from direct hardware reconnaissance (**Crawl**), to inter-container MAVLink telemetry and geo-tagged sensor logging (**Walk**), to deterministic `udev` device naming and `systemd` Quadlet orchestration (**Run**).