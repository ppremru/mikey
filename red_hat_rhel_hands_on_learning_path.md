# Red Hat Enterprise Linux (RHEL) Hands-On Learning Path

## Why Use This Before Touching the NUC?

Because **Fedora Linux** is the upstream foundation for **Red Hat Enterprise Linux (RHEL)**, the commands, container tools (`podman`), security policies (`SELinux`), and service managers (`systemd` / Quadlets) you use in this lab work the exact same way on both systems.

If you feel overwhelmed about where to begin, start here instead of on the physical hardware. Red Hat provides **free, 15–30 minute browser-based labs** that open a real Linux terminal right in your web browser—no local installation, virtual machines, or credit card required.

---

## Step 1: What to Do Right Now (Your First 15 Minutes)

1. **Create a Free Login:** Go to <https://developers.redhat.com/> and sign up for a free Red Hat Developer account. *(Ignore any prompts about downloading RHEL ISOs or managing subscriptions—you only need the basic login to launch browser terminals, and your NUC runs Fedora).*
2. **Open the Linux Interactive Tutorials:** Go to <https://developers.redhat.com/learn/linux>.
3. **Run One Short Lab:** Pick any single 15-minute beginner exercise on basic Linux commands or troubleshooting and complete it in your browser.
4. **Move to the NUC:** Once you have typed a few commands in a live terminal and seen how Linux responds, close the browser tab and start [**module_00_setup_nuc_baseline.md**](module_00_setup_nuc_baseline.md).

---

## Step 2: Bookmark These Three Lab Hubs (For Reference)

Whenever you want extra practice while working through the lab, use these three entry points:

1. **Red Hat Developer — Learn Linux Interactive Tutorials:** <https://developers.redhat.com/learn/linux>
   * Bite-sized, single-topic browser labs covering Linux fundamentals, permissions, and basic troubleshooting.
2. **Red Hat Interactive Labs Hub:** <https://www.redhat.com/en/interactive-labs>
   * Main catalog of browser-based, step-by-step hands-on labs across RHEL, containers (`podman`), and system administration.
3. **Red Hat Developer — RHEL Learning Portal:** <https://developers.redhat.com/learn/rhel>
   * Guided interactive tutorials focused on RHEL administration, containers, and image mode.

---

## Step 3: Optional Lab Progression (Matched to Modules 01–04)

You do **not** need to complete all of these before starting on your NUC. Come back to specific stages only when you want extra practice alongside a module:

### Stage 1: Core Linux Foundations (Before Module 00)
*Best if you are brand new to the Linux command line.*

* **Learn Linux Interactive Tutorials:** <https://developers.redhat.com/learn/linux>
  * Practice navigating directories, checking system status, and reading log files in a safe browser terminal.
* **Red Hat Enterprise Linux Troubleshooting Labs:** <https://www.redhat.com/en/interactive-labs> *(Filter by Red Hat Enterprise Linux)*
  * Practice diagnosing real Linux system and service issues directly in a live terminal.

### Stage 2: Containers & Base Images (`podman`) (Alongside Modules 01 & 02)
*Connects to **Modules 01 & 02**, where you build `Containerfile` definitions and isolate workloads with Podman.*

* **RHEL Container & Universal Base Image (UBI) Tutorials:** <https://developers.redhat.com/learn/rhel>
  * Learn how container images are built using `Containerfile` and `podman`, similar to building `localhost/optical-payload:latest`.
* **Interactive Container Labs:** <https://www.redhat.com/en/interactive-labs>
  * Short browser walkthroughs covering container architecture, image builds, and runtime isolation.

### Stage 3: System Configuration & Automation (Alongside Module 03)
*Builds on **Module 03**, showing how Linux automates repeatable system configuration.*

* **RHEL System Roles & Firewall Tutorials:** <https://developers.redhat.com/learn/linux>
  * Practice applying repeatable system configurations without manual drift.
* **Image Builder & System Configuration Tutorials:** <https://developers.redhat.com/learn/rhel>
  * Define repeatable Linux system blueprints and images.

### Stage 4: Future Fleet Scaling — Image Mode (`bootc`) (Skip Until Module 04)
*Only relevant later when you explore **Module 04 (`module_04_future_fleet_management.md`)** for multi-node fleet updates.*

* **Image Mode for Red Hat Enterprise Linux (`bootc`) Labs:** <https://www.redhat.com/en/interactive-labs>
  * Hands-on browser labs using `bootc` tools to build and update an immutable Linux host.
* **Image Mode (`bootc`) Tutorials:** <https://developers.redhat.com/learn/rhel>
  * Walk through creating and testing a `bootc` OS image locally before deploying to edge hardware.