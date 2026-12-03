# Module 01 (Crawl): Hardware Reconnaissance & Single-Sensor I/O

## Objective
Before introducing simulated drone telemetry or automated background services, establish how Fedora Linux discovers a physical USB peripheral and how an isolated container reads from that hardware safely. You will perform this module directly at the NUC with a monitor and keyboard attached, then transition the NUC to headless remote administration over SSH from your Windows PC.

By the end of this module, you will:
1. Locate the physical USB webcam's device file (`/dev/video0`) using host-level Linux diagnostic tools.
2. Pass only that camera device into a temporary, isolated Fedora container.
3. Capture a real `.jpg` photograph from inside the container and confirm it saves to the NUC's local filesystem.
4. Disconnect the monitor, keyboard, and mouse, and log back into the NUC headlessly over SSH from a Windows PC.

---

## Prerequisites
* **Edge Node:** Intel NUC provisioned per **[module_00_setup_nuc_baseline.md](module_00_setup_nuc_baseline.md)** with local network connectivity and `video` group access configured.
* **Bench Peripherals (Connected Now):** Monitor, keyboard, and mouse plugged directly into the NUC.
* **Mission Sensor:** One standard USB UVC webcam (unplugged at the start of Part 1 so you can observe live connection events).
* **Workstation (Ready for Part 3):** A Windows 10 or Windows 11 PC on the same local network with **Windows Terminal** or **PowerShell** ready for SSH.

---

## Part 1: Hardware Reconnaissance (Direct at the NUC)

Perform these steps directly on the NUC using the connected monitor and keyboard. Without a graphical desktop, Linux represents every physical component—motherboard buses, storage drives, and plugged-in USB peripherals—as structured entries and device files.

### Step 1.1: Inspect Internal System Buses
Run the following commands to map the NUC's internal processor, PCI controllers, and storage drives:

```bash
lscpu
lspci -nn
lsblk
```

* **What to look for:**
  * `lscpu` confirms the CPU architecture (`x86_64`) and core count.
  * `lspci -nn` lists internal motherboard devices, including the USB host controllers that manage physical USB ports.
  * `lsblk` shows the internal NVMe or SSD drive where mission logs will eventually be stored.

### Step 1.2: Watch Live Kernel Events for the Webcam
Make sure the USB webcam is **unplugged** first. Open a live stream of the Linux kernel ring buffer (`dmesg`) so you can watch how the operating system reacts the moment hardware connects:

```bash
sudo dmesg -w
```

Now plug the USB webcam into an open USB port on the NUC. Watch the new lines appear on screen, then press `Ctrl+C` to exit the log stream.

* **What to look for:**
  * A new high-speed or full-speed USB device detection message showing vendor and product IDs.
  * The `uvcvideo` (USB Video Class) kernel driver binding to the camera.

### Step 1.3: Verify the Device Node and Permissions
List all connected USB devices and inspect the video device files created under `/dev/`:

```bash
lsusb
ls -l /dev/video*
```

* **What to look for:**
  * `lsusb` displays the camera's vendor/product ID pair (for example, `046d:0825`) and product description.
  * `ls -l /dev/video*` typically shows two entries (`/dev/video0` and `/dev/video1`). Most USB webcams expose two nodes: `video0` carries the actual image stream, while `video1` carries camera metadata.
  * Note the permissions column (`crw-rw----`) and group ownership (`video`). In Linux, hardware devices behave like files—only accounts or containers granted access to `/dev/video0` can read frames from the camera.

---

## Part 2: Read the Webcam Inside an Isolated Container

On an operational edge node, mission applications are packaged inside containers rather than installed directly onto the host OS. This keeps the base operating system clean and isolates hardware failures.

### Step 2.1: Create a Host Directory for Output Files
Create a directory on the NUC where captured test images will be saved:

```bash
mkdir -p ~/mission-logs
```

### Step 2.2: Launch an Interactive Container with Device Passthrough
Start a temporary Fedora container (`--rm` deletes the container automatically when you exit) with the webcam attached and your output folder mounted:

```bash
podman run --rm -it \
  --device /dev/video0:/dev/video0 \
  --group-add keep-groups \
  --security-opt label=disable \
  -v ~/mission-logs:/data:Z \
  registry.fedoraproject.org/fedora:latest /bin/bash
```

* **Why each flag matters:**
  * `--device /dev/video0:/dev/video0`: By default, containers are blocked from seeing host hardware. This flag maps only the webcam into the container while keeping all other host devices hidden.
  * `--group-add keep-groups`: Passes your host `video` group membership into the rootless container so it can open `/dev/video0`.
  * `--security-opt label=disable`: Prevents Fedora's SELinux container policy from blocking character device I/O on `/dev/video0`.
  * `-v ~/mission-logs:/data:Z`: Links the host's `~/mission-logs` folder to `/data` inside the container. The `:Z` suffix configures Fedora's SELinux label so the container has permission to write files into that host directory.

### Step 2.3: Snap a Test Image Inside the Container
Your terminal prompt is now inside the container shell. Confirm the webcam device exists inside the container, install `fswebcam`, and capture a single frame:

```bash
ls -l /dev/video0
dnf install -y fswebcam
fswebcam -r 640x480 --no-banner /data/test-frame.jpg
```

Once `fswebcam` reports that it wrote `/data/test-frame.jpg`, exit the container:

```bash
exit
```

### Step 2.4: Verify the Saved Image on the Host
Confirm on the NUC host that the image persisted after the temporary container exited:

```bash
ls -lh ~/mission-logs/test-frame.jpg
```

* **Pass criteria:** `~/mission-logs/test-frame.jpg` exists on the NUC and has a non-zero file size (typically 15 KB–80 KB depending on lighting).
* **Common troubleshooting:**
  * *If `fswebcam` reports `Permission denied` on `/dev/video0`:* Verify your user account belongs to the `video` group (`groups`) and confirm both `--group-add keep-groups` and `--security-opt label=disable` were passed to `podman run`.
  * *If `fswebcam` cannot open `/data/test-frame.jpg`:* Confirm the `:Z` flag was included on the `-v ~/mission-logs:/data:Z` mount argument.

---

## Part 3: Transition to Headless Administration (SSH from Windows)

Now that the physical webcam is verified directly on the bench, remove the monitor, keyboard, and mouse so the NUC operates like a sealed onboard computer.

### Step 3.1: Find the NUC's IP Address and Verify SSH
Still at the NUC console, check its local network IP address and confirm the SSH daemon (`sshd`) is running:

```bash
ip -br a
sudo systemctl enable --now sshd
sudo systemctl status sshd --no-pager
```

Write down the IPv4 address listed next to your active Ethernet or Wi-Fi interface (for example, `192.168.1.42`).

### Step 3.2: Disconnect Bench Peripherals and Connect from Windows
1. Unplug the **monitor, keyboard, and mouse** from the NUC. Leave only the power cord, network cable (if wired), and USB webcam connected.
2. On your **Windows PC**, open **Windows Terminal** or **PowerShell** (press `Win + X` and select **Terminal** or **PowerShell**).
3. Connect to the NUC over SSH using your NUC username and the IP address from Step 3.1:
   ```powershell
   ssh <your-nuc-user>@<nuc-ip-address>
   ```
4. Accept the host fingerprint prompt (`yes`) and enter your password.
5. Verify you are looking at the same machine and your saved image is still there:
   ```bash
   hostname
   ls -lh ~/mission-logs/test-frame.jpg
   ```

---

## Next Module
With the NUC running headlessly and accessible over SSH from your Windows PC, proceed to **[module_02_walk_telemetry_link.md](module_02_walk_telemetry_link.md)** to launch the simulated pilot and pair real webcam captures with simulated GPS coordinates.