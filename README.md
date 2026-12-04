# Tactical Edge Node Lab: Autonomous Mission Computer Simulation

> **New to Linux? Start with Low-Pressure Browser Basics**
> If you want a quick, risk-free warm-up before touching the Intel NUC, check out **[fedora_linux_day_1.md](fedora_linux_day_1.md)**. It links to free, zero-login browser lessons and an instant web terminal—no accounts, no cost, and no local installation required. You don't need to master everything there first; treat those links as a sandbox to experiment, and rely on hands-on repetition in **Modules 00–03** to build real muscle memory.

## 1. The Operational Scenario & Environment

### What We Are Mimicking
Imagine an autonomous survey drone flying a pre-programmed search grid over a coastline after a storm or inspecting a remote bridge. During this mission, the drone operates **completely disconnected from the internet**—there is no cloud connection, no live human operator clicking a mouse, and no ability to plug in a keyboard if something goes wrong mid-flight.

The drone's job is to capture photographs of the ground below and record the exact GPS location and altitude where every photo was taken. Without those coordinates attached, a folder of 500 ground photos is useless because nobody knows where each picture came from.

### Why a Drone Uses Two Separate Computers
To keep flight safety separate from camera and sensor processing, modern autonomous drones divide the work across two distinct onboard computers:

* **The Flight Controller (The Pilot):** A small, dedicated circuit board that balances the aircraft, controls the motors, and follows GPS waypoints. It runs specialized real-time firmware—not Linux—and its only priority is keeping the drone safely in the air.
* **The Companion Computer / Edge Node (The Mission Specialist):** A compact Linux computer (such as an Intel NUC) bolted onto the drone's frame alongside the flight controller. It does not fly the aircraft. Instead, it connects to physical mission sensors (like a camera), asks the flight controller for the current GPS position, stamps that location onto every sensor reading, and saves the results to local storage until the drone lands.

### The Lab Environment on Your Workbench
Because there is no physical airframe or outdoor flight test on the workbench, the NUC models the **onboard Linux Companion Computer** while a small software program stands in for the pilot:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                NUC — Onboard Edge Node (Fedora Linux)                   │
│                                                                         │
│  ┌──────────────────────┐  GPS & Altitude     ┌──────────────────────┐  │
│  │  Simulated Pilot     │ ──────────────────► │  Mission Software    │  │
│  │  (Software Container)│  (MAVLink over UDP) │  (Software Container)│  │
│  └──────────────────────┘                     └──────────┬───────────┘  │
│                                                          │              │
└──────────────────────────────────────────────────────────┼──────────────┘
                                                           │ USB Cable
                                                 ┌─────────▼─────────┐
                                                 │  Real USB Webcam  │
                                                 │   (/dev/video0)   │
                                                 └───────────────────┘
```

#### Step-by-Step Mission Workflow
```text
1. Simulated Pilot (Software Container)
   • Broadcasts GPS & Altitude every 1 second (MAVLink over UDP)

2. Mission Software (Software Container)
   • Listens for and stores the latest GPS position
   • Captures a photo from the Real USB Webcam (/dev/video0)
   • Saves the photo + matching GPS coordinates to local storage
```

* **The Edge Node (The NUC):** Runs Fedora Linux and acts as the drone's onboard mission computer. You start by working directly on the NUC with a monitor and keyboard attached, then disconnect them to administer the node headlessly over SSH—mirroring how real field hardware is provisioned on the bench before deployment.
* **The Real USB Webcam:** Plugged into the NUC's USB port (`/dev/video0`, later pinned to `/dev/drone-camera`), standing in for the drone's downward-facing survey camera.
* **The Simulated Pilot:** A software container running on the NUC that pretends the drone is flying a pattern, broadcasting fake GPS coordinates and altitude every second using **MAVLink** (the standard messaging language drones speak) over **UDP** (a fast, internal network packet stream).
* **The Mission Software:** A second software container that listens for those simulated GPS updates, snaps a real photo from the USB webcam, and writes a log pairing each image with its coordinates.

---

## 2. Target Outcomes

### Outcome Summary
By the end of this lab, the NUC is configured to operate as a self-contained, field-ready edge node capable of:
1. **Isolated Workloads:** Running the simulated pilot and camera software in separate containers so a hardware disconnect does not bring down the system.
2. **Correlated, Geo-Tagged Data:** Stamping every real webcam photo with the drone's simulated GPS position and saving it to persistent local storage.
3. **Unattended Power-Loss Recovery:** Automatically re-detecting the camera and restarting the entire software stack in the right order upon reboot with no monitor or keyboard attached.

---

### Outcome Details

#### Outcome 1: Isolated Workloads (Fault Containment)
* **The Goal:** The simulated pilot and the camera software run as separate, isolated containers on the NUC. If vibration loosens the USB webcam cable mid-mission—or if the camera software encounters an error—the camera container logs the hardware fault without disrupting the host operating system or the simulated pilot.
* **What this demonstrates:** Blast-radius containment using containers and controlled hardware passthrough so only the camera container can access `/dev/video0` (and later `/dev/drone-camera`).
* **Verification test:** Physically unplug the USB webcam while both containers are running and confirm in the logs that the simulated pilot continues operating uninterrupted.

#### Outcome 2: Correlated, Geo-Tagged Mission Data
* **The Goal:** Every photograph captured from the physical USB webcam is automatically stamped with the drone's current simulated GPS coordinates, altitude, and timestamp, and saved reliably to persistent local storage on the NUC.
* **What this demonstrates:** Inter-container networking over a private virtual bridge (`drone-net`), lightweight telemetry messaging (`MAVLink` over `UDP`), and persistent host volume mounts with Fedora SELinux labels (`:Z`).
* **Verification test:** Inspect `/var/log/mission-logs/sortie.jsonl` and `/var/log/mission-logs/frames/` on the NUC and confirm each `.jpg` image matches a structured log entry containing the simulated latitude, longitude, and altitude at capture time.

#### Outcome 3: Unattended Boot & Power-Loss Recovery
* **The Goal:** When power is cut and restored to the NUC, the operating system automatically recognizes the USB webcam under a consistent device name, starts the simulated pilot and camera containers in the proper order, and resumes logging geo-tagged imagery upon boot without manual startup commands.
* **What this demonstrates:** Persistent hardware naming with `udev` rules (`/dev/drone-camera`) and declarative service supervision using `systemd` and Podman Quadlets.
* **Verification test:** Power-cycle the NUC mid-mission without any display or keyboard attached, log back in over SSH from your Windows PC after boot, and verify that both services started automatically and resumed writing new geo-tagged frames without manual commands.

---

## 3. Prerequisites

* **Optional Warm-Up:** Try the free, browser-based introductory path in **[fedora_linux_day_1.md](fedora_linux_day_1.md)** to get comfortable with basic Linux command-line navigation before starting on hardware.
* **Edge Node:** Intel NUC running Fedora Server or Fedora IoT, prepared according to **[module_00_setup_nuc_baseline.md](module_00_setup_nuc_baseline.md)**.
* **Bench Peripherals (Setup & Crawl Stages Only):** Monitor, keyboard, and mouse connected directly to the NUC for initial local setup before transitioning to headless operation.
* **Workstation (Walk & Run Stages):** A Windows PC (using the built-in Windows Terminal or PowerShell) or any computer on the same local network to connect to the NUC via SSH.
* **Mission Sensor:** One standard USB UVC webcam plugged into an open USB port on the NUC.
* **How to Use This Repository:** Keep this repository open in a browser to read the instructions while running the commands on the NUC—or clone it directly onto the NUC (`git clone <repo-url>`) to reference the files locally.

---

## 4. Lab Modules (Crawl-Walk-Run)

| Module | Stage | Mode | Focus |
| :--- | :--- | :--- | :--- |
| [fedora_linux_day_1.md](fedora_linux_day_1.md) | **Optional Prep** | Browser (No Install) | Plain-English Linux reading and a zero-login browser terminal for practicing basic command-line navigation at your own pace. |
| [module_00_setup_nuc_baseline.md](module_00_setup_nuc_baseline.md) | **Setup** | Direct (Monitor & Keyboard) | Install Fedora Linux on the NUC, update packages, configure `video` group access, and set BIOS power recovery. |
| [module_01_crawl_hardware_io.md](module_01_crawl_hardware_io.md) | **Crawl** | Direct → Headless Transition | Inspect NUC buses, discover `/dev/video0`, capture a test image inside an isolated container, and transition to headless SSH from your Windows PC. |
| [module_02_walk_telemetry_link.md](module_02_walk_telemetry_link.md) | **Walk** | Headless (SSH from Windows) | Build the internal `drone-net` bridge, launch the simulated pilot, and log geo-tagged webcam frames. |
| [module_03_run_resilience.md](module_03_run_resilience.md) | **Run** | Headless (SSH from Windows) | Pin the webcam with a `udev` rule, configure Podman Quadlets, and run a power-loss recovery test. |
| [module_04_future_fleet_management.md](module_04_future_fleet_management.md) | **Future (Phase 2)** | Multi-Node / Fleet | Architectural roadmap for scaling from one NUC to centrally managed edge fleets using `bootc`, `podman auto-update`, and declarative controllers. |
| [module_05_elegoo_hardware_bridge.md](module_05_elegoo_hardware_bridge.md) | **Optional Hardware** | Bench + Headless NUC | Replace `sim.py` with a physical **Elegoo UNO R3 + HC-SR04 ultrasonic sensor** streaming real altitude over USB serial (`/dev/flight-controller`). |

---

## Architecture Reference

### Iteration 1: NUC Baseline & Simulated Telemetry (No UNO)
![Iteration 1 Pipeline](recipe_iteration_1.png)

### Iteration 2: Hardware-in-the-Loop (Elegoo UNO R3 + HC-SR04)
![Iteration 2 Pipeline](recipe_iteration_2.png)
