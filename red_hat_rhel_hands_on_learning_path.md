# Red Hat Enterprise Linux (RHEL) Hands-On Learning Path

## Overview

Because **Fedora Linux** is the upstream foundation for **Red Hat Enterprise Linux (RHEL)**, the commands, container tools (`podman`), security policies (`SELinux`), and service managers (`systemd` / Quadlets) you use in this lab transfer directly to enterprise RHEL environments.

Red Hat offers a collection of **free, short, browser-based interactive labs** (typically 15–30 minutes each) that spin up a real RHEL terminal right in your browser—no local virtual machines or paid subscription required. You only need a free **Red Hat Developer** account to launch them.

## Step 1: Create Your Free Red Hat Developer Account

Before launching any interactive labs, sign up for a no-cost individual Red Hat Developer account:

* **Red Hat Developer Portal:** <https://developers.redhat.com/>
* **No-Cost RHEL Individual Developer Subscription:** <https://developers.redhat.com/articles/faqs-no-cost-red-hat-enterprise-linux> *(Gives you free access to interactive labs as well as up to 16 physical or virtual RHEL nodes for personal home-lab use).*

## Step 2: Interactive Lab Portals (Main Hubs)

Bookmark these three main entry points to browse Red Hat's short, self-paced terminal labs:

1. **Red Hat Interactive Labs Hub:** <https://www.redhat.com/en/interactive-labs>
   * The main catalog of browser-based, step-by-step hands-on labs across RHEL, Ansible, and OpenShift.
2. **Red Hat Developer — RHEL Learning Portal:** <https://developers.redhat.com/learn/rhel>
   * Curated learning paths and short interactive tutorials specifically focused on RHEL administration, containers, and image mode.
3. **Red Hat Developer — Learn Linux Interactive Tutorials:** <https://developers.redhat.com/learn/linux>
   * Bite-sized, single-topic browser labs covering Linux fundamentals, firewalls, and system roles.

## Step 3: Recommended Lab Progression (Aligned to This Edge Lab)

Follow this four-stage sequence to build from basic RHEL command-line skills up to the container and `bootc` concepts covered in **Modules 01–04**:

### Stage 1: Core RHEL & Linux Foundations (15–30 mins each)
*Best if you want a quick, hands-on refresher on standard RHEL system administration and troubleshooting.*

* **Get Started with Red Hat Enterprise Linux:** <https://developers.redhat.com/products/rhel/getting-started>
  * Central starting page with guided interactive demos, command-line troubleshooting labs, and RHEL fundamentals.
* **Solve Problems with Command Line Assistant (30 mins):** Available under *Featured Red Hat Enterprise Linux Labs* at <https://www.redhat.com/en/interactive-labs>
  * Practice diagnosing real RHEL system and service issues directly in a live terminal.

### Stage 2: Containers & Universal Base Images (`podman`)
*Connects directly to **Modules 01 & 02**, where you build `Containerfile` definitions and isolate workloads with Podman.*

* **Working with Red Hat Enterprise Linux Universal Base Images (UBI):** <https://developers.redhat.com/learn/rhel> *(Search "Universal Base Images" on the RHEL Learning page)*
  * Learn how to build enterprise RHEL-based container images (`ubi9` / `ubi10`) using `Containerfile` and `podman`, similar to how you built `localhost/optical-payload:latest`.
* **Get Started with Containers:** <https://developers.redhat.com/post-kubecon-europe/hands-on-labs>
  * Short interactive walkthrough covering container architecture, image builds, and runtime isolation.

### Stage 3: System Configuration & Automation
*Builds on **Module 03**, showing how RHEL automates repetitive configuration tasks across systems.*

* **Configure Firewalls with Red Hat Enterprise Linux System Roles:** <https://developers.redhat.com/learn/linux>
  * Practice using Ansible-based RHEL System Roles to apply repeatable system configurations without manual drift.
* **Build Custom Images with Red Hat Image Builder:** <https://developers.redhat.com/learn/linux>
  * Define a blueprint and generate repeatable RHEL disk/VM images from the command line or web console.

### Stage 4: Image Mode for RHEL (`bootc`) — Bridging to Phase 2 Fleet Management
*Connects directly to **Module 04 (`module_04_future_fleet_management.md`)**, where you explore immutable OS images and atomic fleet updates.*

* **Introduction to Image Mode for Red Hat Enterprise Linux (20 mins):** <https://www.redhat.com/en/interactive-labs> *(Listed at the top of Featured RHEL Labs)*
  * Hands-on browser lab using `bootc` tools to build, deploy, and update an immutable, container-native RHEL host.
* **Build and Run a Bootable Container Image with Image Mode for RHEL and Podman Desktop:** <https://developers.redhat.com/learn/rhel>
  * Walk through creating and testing a `bootc` OS image locally before deploying to edge hardware.

## Optional: Practice RHEL in the Cloud Sandbox

If you want a temporary RHEL virtual machine in the cloud to test your own Quadlets (`optical-payload.container` and `flight-sim.container`) outside of your Intel NUC:

* **Setting up Red Hat Enterprise Linux on the Developer Sandbox:** <https://developers.redhat.com/learn/rhel>
  * Shows how to spin up a free, temporary RHEL instance inside the Red Hat Developer Sandbox.