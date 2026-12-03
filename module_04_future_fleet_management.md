# Future Phase: Edge Fleet Management Concepts & Ideas

## Overview
Modules 00 through 03 focus on making a **single Intel NUC** survive on its own as an autonomous companion computer—isolating camera hardware, correlating telemetry, and recovering from sudden power loss while completely offline.

Once a single node is proven reliable on the workbench, the next engineering challenge is **Fleet Management**: operating, updating, and monitoring dozens or hundreds of edge nodes across disconnected or intermittent field environments without SSHing into each box individually.

---

## Core Fleet Challenges to Solve Later
1. **Zero-Touch Provisioning (ZTP):** Booting a brand-new NUC out of the box and having it automatically enroll itself, pull its identity certificates, and configure its `udev` rules and Quadlets without manual keyboard input.
2. **Configuration Drift:** Preventing two field nodes from ending up with slightly different packages, Python libraries, or `systemd` configurations over time.
3. **Disconnected & Intermittent Updates (Store-and-Forward):** Pushing OS or container updates over unreliable tactical links (cellular, satellite, or brief Wi-Fi sync windows at a forward operating base) with automatic rollback if an update breaks the camera payload.
4. **Centralized Telemetry & Log Offloading:** Automatically syncing `/var/log/mission-logs/sortie.jsonl` and captured `.jpg` frames back to a central ground station server whenever network connectivity returns.

---

## Architectural Ideas for a Future Fleet Lab

### Idea 1: Immutable OS Images with `bootc` (Bootable Containers)
Instead of running `dnf install` and editing files under `/etc/` on each NUC individually, package the entire Fedora operating system, kernel, `udev` rules, and Quadlet definitions into a single OCI container image.
* **How it works:** You define the entire node in a `Containerfile` starting from `quay.io/fedora/fedora-bootc`, build it in CI/CD, and push it to a container registry.
* **Why it matters for fleets:** Every NUC in the fleet runs the exact same cryptographic OS image. Updating 50 nodes becomes a single atomic `bootc upgrade` command, and if a new OS build fails health checks after reboot, `bootc` automatically rolls back to the previous working boot entry.

### Idea 2: Automated Payload Rollouts with `podman auto-update`
Keep the host OS stable while updating the mission application (`optical-payload`) independently whenever new computer-vision models or telemetry parsers are released.
* **How it works:** Add `AutoUpdate=registry` to the `[Container]` section of `optical-payload.container` and enable the built-in `podman-auto-update.timer` systemd unit.
* **Why it matters for fleets:** Whenever a NUC connects to a base-station Wi-Fi network, Podman checks the registry for a newer `optical-payload` digest, pulls it in the background, restarts the Quadlet service, and rolls back automatically if the container exits with an error.

### Idea 3: Declarative Fleet Orchestration (Flight Control / Mender / K3s)
Introduce a central control plane running on a laptop or cloud VM that tracks node health, hardware inventory, and desired state across multiple edge devices.
* **Flight Control / Edge Manager:** Lightweight declarative fleet management purpose-built for `bootc` and Podman Quadlet devices—ideal for managing Linux edge nodes without the memory overhead of full Kubernetes.
* **Lightweight Kubernetes (K3s / MicroShift):** Useful if future missions require scheduling dynamic workloads across multiple clustered compute modules on a larger platform.

### Idea 4: Asynchronous Mission Data Offload Pipeline
Build a third container (`data-courier`) on each NUC that watches `/var/log/mission-logs/` for completed sorties.
* **How it works:** While disconnected mid-flight, frames queue locally on the NVMe drive. The moment the NUC detects a known base-station network or VPN tunnel (`WireGuard` / `Tailscale`), `data-courier` verifies checksums, transfers images via `rsync` or `rclone` to an S3/MinIO bucket, and prunes old local files once confirmed.

---

## Suggested Mini-Lab Progression (When Ready)
If you decide to build a follow-on **Fleet Lab** later, consider this three-step progression using your existing NUC plus one or two virtual machines (or a second NUC) to simulate a multi-node fleet:

1. **Fleet Step 1 (Registry & Auto-Update):** Host a local container registry on your Windows workstation (or a separate VM), enable `AutoUpdate=registry` in your NUC's Quadlet file, push a v2 `optical-payload` image, and watch the NUC update itself automatically.
2. **Fleet Step 2 (`bootc` Image Conversion):** Convert your Fedora Server configuration (`99-drone-camera.rules` + Quadlets) into a `fedora-bootc` image so any new NUC can be flashed and deployed identically.
3. **Fleet Step 3 (Multi-Node Control Plane):** Spin up two simulated edge nodes alongside your physical NUC, enroll all three into a central fleet controller, and execute a staged canary rollout across the fleet.