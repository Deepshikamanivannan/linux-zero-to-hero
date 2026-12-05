# 🐧 Linux Journey: Day 1

> **Today's topics:** OS basics · Linux and open source · Virtualization · CPU, RAM, disk · SSH

---

## 🎯 Why learn Linux?

- 🖥️ Most servers and cloud machines run Linux
- 📦 Docker and Kubernetes are built on Linux features
- ⌨️ DevOps work and troubleshooting happen on the command line
- 💸 Free, open source, stable, secure and lightweight

---

## 🧠 The basics

### What is an Operating System (OS)?

Software that sits between your apps and your hardware.

> 🍽️ **Restaurant picture:** apps are the customers, the OS is the manager, the hardware is the kitchen.

```
Applications  (nginx, Docker, Chrome)   ← customer
      ↓
Shell         (bash)                    ← waiter
      ↓
Kernel        (Linux)                   ← head chef
      ↓
Hardware      (CPU, RAM, disk)          ← kitchen
```

### Linux, GNU and distros

| Term | What it is | Car picture |
|---|---|---|
| **Linux** | The kernel | 🔧 Engine |
| **GNU** | Tools like `ls`, `cp`, `bash` | 🚪 Body parts |
| **Distro** | Kernel + tools + package manager (Ubuntu, RHEL, Amazon Linux) | 🚗 Whole car |

> 💡 You never install "just Linux". You always install a distro.

**Open source** means the code is public. Anyone can view, change and share it (GPL licence).

### CLI vs GUI

| | CLI (typed commands) | GUI (mouse and windows) |
|---|---|---|
| Resource use | Very low | Higher |
| Automation | Easy, with scripts | Hard |
| Works over SSH | Yes | Heavy and slow |
| Used on | 🖧 Servers | 💻 Desktops |

### 7 functions of an OS

1. **Process management:** starts and stops programs
2. **Memory management:** shares out RAM
3. **File system management:** organizes data on disk
4. **Device management:** controls hardware
5. **Security:** users, groups, permissions
6. **Networking:** talks to other machines
7. **User interface:** CLI or GUI

---

## 🧩 Virtualization

- **VM (virtual machine):** a computer made of software. It only sees its own slice of the real machine.
- **Hypervisor:** the landlord that creates VMs and rents out slices of CPU, RAM and disk.

| Type | Runs on | Example | Real life |
|---|---|---|---|
| **Type 1** (bare metal) | Directly on hardware | KVM, ESXi | ☁️ Cloud servers (AWS, GCP) |
| **Type 2** (hosted) | On top of an OS | VirtualBox | 💻 Your practice lab on a laptop |
| **Nested** | Inside a VM | KVM inside a cloud VM | 🧪 Labs, CI, emulators |

```
Type 1 : Hardware → Hypervisor → VMs
Type 2 : Hardware → Windows → VirtualBox → VMs
Nested : Hardware → Windows → VirtualBox → Ubuntu VM → KVM → Inner VM
```

> 1️⃣ **Hook:** Type 1 has one layer under it (hardware). Type 2 has two (OS, then hardware).
>
> 🪆 **Nested = Russian dolls:** a VM inside a VM. It needs the CPU flag (`vmx` or `svm`) passed through, and it is slower.

---

## 🔢 CPU, RAM and disk

| Part | Office picture | Job | Typical size | After power off |
|---|---|---|---|---|
| **CPU** | 👷 Worker | Does the work | 4 to 16 cores | n/a |
| **RAM** | 🪑 Desk | Temporary working space | 8 GB to 32 GB | Cleared |
| **Disk** | 🗄️ Cabinet | Permanent storage | 256 GB to 2 TB | Kept |

> 💡 "Out of memory" means **RAM**. "No space left on device" means **disk**.

A VM gets a **slice** of each. Example: a laptop with 8 cores and 16 GB RAM can give a VM 2 cores and 4 GB.

---

## 🔌 Client and server (SSH)

☎️ **Phone call picture:** your laptop (the **client**) dials, and the Linux machine (the **server**) answers on port 22.

```bash
ssh username@address
```

Client tools: Terminal, PowerShell, PuTTY.

---

## ⌨️ Commands I met today

| Command | What it shows | Use it to check |
|---|---|---|
| `nproc` | Number of CPU cores | 👷 CPU |
| `free -h` | RAM (watch the `available` column) | 🪑 RAM |
| `df -h` | Disk space (look at the `/` line) | 🗄️ Disk |
| `uname -a` | Kernel and system info (`uname -r` = kernel version) | 🔧 What system is this? |
| `hostname` | The machine's name | 📍 Where am I? |
| `whoami` | The user I am logged in as | 🙋 Who am I? |

> 🧭 **Hook:** `hostname` = **where**, `whoami` = **who**, `uname` = **what**.
>
> 💡 After you SSH into a server, run `hostname` and `whoami` first. It confirms you are on the right machine as the right user.

---

## 🛠️ Hands-on tools: WSL and KVM

| | WSL | KVM |
|---|---|---|
| **What it is** | A Linux terminal inside Windows (WSL2 runs a real Linux kernel in a lightweight VM) | Virtualization built into the Linux kernel, so Linux acts as a hypervisor |
| **Why use it** | Fastest way to practise Linux commands on Windows | See a real hypervisor create VMs with their own CPU, RAM and disk |
| **What it teaches** | Commands, files, users | Hypervisor, VM slices, how cloud servers work |

```
KVM inside WSL2 = nested:  Hardware → Windows → WSL2 (a VM) → KVM → VM inside
```

**Done today:**
- ✅ Used WSL and tested it
- ✅ Used KVM and tested it

---

## ✅ Remember in 3 sentences

1. A VM is a computer made of software, and it only sees its slice.
2. Type 1 runs on hardware, Type 2 runs on an OS, nested runs inside a VM.
3. CPU is the worker, RAM is the desk, disk is the cabinet.
