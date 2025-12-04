# uORover Development VM Setup Guide (Automated)

This guide uses **Vagrant** to automatically set up your development environment. Instead of manually configuring a VM, downloading ISOs, and running setup scripts, everything is automated with a single command.

---

## Prerequisites

### 1. Install VirtualBox
- Download and install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) (latest version)
- **Windows users**: Also install the VirtualBox Extension Pack (for USB support)

### 2. Install Vagrant
- Download and install [Vagrant](https://developer.hashicorp.com/vagrant/downloads) for your operating system

### 3. Install the Vagrant Disk Size Plugin
Open a terminal (Command Prompt or PowerShell on Windows, Terminal on Mac/Linux) and run:

    vagrant plugin install vagrant-disksize

---

## Setting Up the VM

### Step 1: Create a Project Folder

    mkdir uorover-vm
    cd uorover-vm

### Step 2: Save the Vagrantfile
Save the provided `Vagrantfile` (the script) into this folder. The file must be named exactly `Vagrantfile` (no extension).

### Step 3: Start the Provisioning

    vagrant up

**⏱️ This will take 30-60+ minutes** depending on your internet speed and computer. The script will:
1. Download the Ubuntu 22.04 base image (first time only)
2. Create and configure the VM
3. Install Git and clone the rover workspace
4. Run the full ROS2 setup script (`full_setup.sh`)
5. Install the Ubuntu desktop environment
6. Install VS Code with Python, C++, and CMake extensions
7. Configure networking and auto-login
8. **Automatically shut down** when complete

> ☕ Go grab a coffee—this takes a while!

### Step 4: Start the VM
After provisioning completes (VM shuts down), start it with:

    vagrant up

The VM will boot into a full Ubuntu desktop, automatically logged in as `roverdev`.

---

## Login Credentials

| Username | Password |
|----------|----------|
| `roverdev` | `password` |

> ⚠️ Change this password after setup if desired: `passwd` in terminal

---

## VM Specifications

| Setting | Value |
|---------|-------|
| OS | Ubuntu 22.04 LTS (Jammy) |
| RAM | 8 GB |
| CPUs | 4 cores |
| Disk | 40 GB |
| Video Memory | 128 MB |
| USB | 1.1, 2.0, 3.0 enabled |

---

## Useful Vagrant Commands

Run these from the folder containing your `Vagrantfile`:

| Command | Description |
|---------|-------------|
| `vagrant up` | Start the VM |
| `vagrant halt` | Gracefully shut down the VM |
| `vagrant reload` | Restart the VM |
| `vagrant ssh` | SSH into the VM (headless access) |
| `vagrant destroy` | Delete the VM completely |
| `vagrant status` | Check VM status |

---

## Project Location

The rover workspace is already cloned and set up at:

    /home/roverdev/rover_workspace

It's already on the `ros2-testing` branch with all dependencies installed.

---

## Troubleshooting

### "VT-x/AMD-V is not available"
- Enable virtualization in your BIOS/UEFI settings
- Search "[your computer model] enable virtualization" for specific instructions

### Provisioning fails partway through

    vagrant destroy -f
    vagrant up

This will start fresh.

### VM is slow or laggy
- Close unnecessary applications on your host machine
- You could also try restarting the VM.

### USB devices not showing
1. In VirtualBox: Devices → USB → Select your device
2. Make sure VirtualBox Extension Pack is installed

### Network issues after boot
The script disables cloud-init and configures NetworkManager. If you have issues:

    sudo systemctl restart NetworkManager

---

## Comparison: Manual vs Automated Setup

| Task | Manual | Automated (Vagrant) |
|------|--------|---------------------|
| Download Ubuntu ISO | ~2GB download | ~500MB base box |
| Install Ubuntu | 15-20 min clicking | Automatic |
| Configure VM settings | Manual in VirtualBox | Automatic |
| Install Git | Manual | Automatic |
| Clone repo & run setup | Manual | Automatic |
| Install VS Code | Manual | Automatic |
| **Total hands-on time** | ~1-2 hours | ~5 minutes |

---

## For Mac ARM (Apple Silicon) Users

This Vagrantfile is configured for **x86/AMD64 systems** with VirtualBox. 

If you're on an M1/M2/M3 Mac, see the **Mac ARM setup wiki** for alternative instructions using UTM or Parallels.

---

## Quick Start Summary

    # One-time setup
    vagrant plugin install vagrant-disksize

    # Create, provision and start VM
    vagrant up        # First run: provisions everything, then shuts down
