# Module 00 (Setup): Edge Node Baseline Provisioning

## Objective
Before running any sensor tests or drone simulations, prepare the Intel NUC on the workbench as a clean, predictable Linux companion computer. Every subsequent module relies on this baseline environment.

By the end of this setup guide, you will have:
1. Installed Fedora Linux on the Intel NUC with administrative (`sudo`) and SSH access enabled.
2. Verified local network connectivity and installed the core container and hardware-inspection utilities.
3. Configured user group permissions (`video`) so non-root containers can read from USB cameras.
4. *(Optional)* Configured the NUC BIOS so the machine powers back on automatically after an AC power cut.

---

## Workbench Plan & Hardware Checklist
Start with all peripherals connected directly to the NUC on your desk. You will keep the monitor, keyboard, and mouse attached through **Module 01 (Crawl)** before transitioning to headless remote administration from your Windows PC.

* **Compute Node:** Intel NUC (`x86_64`) with an internal NVMe or SSD drive.
* **Installation Media:** USB flash drive (8 GB or larger) loaded with the **Fedora Server** (recommended) or **Fedora IoT** installer ISO.
* **Bench Peripherals (Attached Now):** HDMI/DisplayPort monitor, USB keyboard, and USB mouse.
* **Network Connection:** Ethernet cable plugged into your local router/switch (recommended for initial setup) or local Wi-Fi credentials.
* **Mission Sensor (Keep Unplugged Until Module 01):** One standard USB UVC webcam.

---

## Step 1: Install Fedora Linux on the Intel NUC

1. **Create the Bootable Installer:** On your Windows workstation, flash the Fedora Server (or Fedora IoT) ISO onto your USB flash drive using Fedora Media Writer or balenaEtcher.
2. **Boot from USB:** Plug the USB installer into the NUC, power it on, and press `F10` repeatedly during startup to open the Intel NUC Boot Menu. Select your USB flash drive.
3. **Configure Installation Options:**
   * **Installation Destination:** Select the NUC's internal NVMe/SSD drive.
   * **User Creation:** Create your local user account (for example, `edgeadmin`) and check **"Make this user administrator"** to grant `sudo` privileges.
   * **SSH Access:** Confirm **Enable SSH** is checked (enabled by default on Fedora Server and Fedora IoT).
4. **Reboot & Log In:** Once installation completes, remove the USB flash drive, reboot the NUC, and log in directly at the local console using the monitor and keyboard.

---

## Step 2: Verify Network Connectivity & Update the OS

Confirm the NUC has received an IP address on your local network, apply system updates, and install the core diagnostic and container tools used across the lab:

```bash
ip -br a
sudo dnf update -y
sudo dnf install -y podman usbutils v4l-utils git
```

* **What each package provides:**
  * `podman`: The daemonless container engine used to isolate the simulated pilot and camera workloads.
  * `usbutils`: Provides `lsusb` to inspect plugged-in USB sensors.
  * `v4l-utils`: Provides Video4Linux diagnostic utilities for checking webcam capabilities.
  * `git`: Lets you clone and manage the lab repository directly on the NUC if desired.

*(Note: If you installed **Fedora IoT** instead of Fedora Server, `podman` is already built into the base image and system updates use `sudo rpm-ostree upgrade` followed by a reboot.)*

---

## Step 3: Grant Webcam Hardware Group Access

In Linux, physical camera nodes (`/dev/video0`) are owned by the `video` system group. Add your user account to the `video` group now so rootless containers can access the camera cleanly in Module 01:

```bash
sudo usermod -aG video $USER
```

Log out and log back in (or reboot) for the updated group membership to take effect, then verify `video` appears in your active group list:

```bash
groups
```

---

## Step 4: (Optional) Configure BIOS Power-Loss Recovery

In **Module 03 (Run)**, you will test unattended recovery by cutting and restoring power to the NUC. By default, most desktop computers stay powered off after an AC outage until someone presses the physical power button.

To make the NUC boot automatically the moment power returns:
1. Reboot the NUC (`sudo reboot`) and press `F2` during startup to enter **Intel Visual BIOS**.
2. Navigate to **Power** → **Secondary Power Settings**.
3. Change **After Power Failure** from `Stay Off` to **`Power On`**.
4. Press `F10` to save changes and exit BIOS.

---

## Verification Checkpoint

Before moving to Module 01, confirm all four baseline checks pass on your NUC:

```bash
cat /etc/fedora-release
ip -br a
podman --version
groups | grep -w video
```

* **Pass criteria:**
  * Fedora release information displays without error.
  * An active network interface shows a local IPv4 address (`UP`).
  * `podman --version` prints the installed Podman version.
  * `groups | grep -w video` highlights `video` in your user's active groups.

---

## Next Step
With the Intel NUC provisioned and verified on your workbench, proceed to **[module_01_crawl_hardware_io.md](module_01_crawl_hardware_io.md)** to connect the USB webcam and test isolated container I/O.