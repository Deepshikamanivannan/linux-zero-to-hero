# Linux File System and File Types

A balanced guide: the essentials, the reasons behind them, and a short lab to confirm each part.

**Contents:** [1. File system](#1-file-system) · [2. File types](#2-file-types) · [3. Links](#3-links) · [4. Labs](#4-labs) · [5. Common mistakes](#5-common-mistakes)

---

## 1. File system

### Concept

Linux has **one tree** that starts at `/` (root). There are no drive letters. Every disk, USB drive and virtual device is attached somewhere inside this tree, and each folder has a defined purpose.

```
/                          the building entrance
├── etc      configuration         control panel
├── var      changing data         logbook
├── home     users' folders        personal desks
├── root     admin's home          the owner's office
├── usr      installed software    library
├── opt      third-party apps      guest tools
├── bin      essential commands    toolbox (link to /usr/bin)
├── tmp      temporary files       scratch paper
├── dev      devices as files      hardware sockets
├── proc     live kernel info      dashboard (virtual)
├── sys      hardware info         dashboard (virtual)
└── mnt      mounted disks         loading dock (WSL: /mnt/c = Windows C:)
```

Remember: **etc** = configs, **var/log** = logs, **home** = users, **opt** = third-party.

### Reference

| Path | Purpose | Typical contents |
|---|---|---|
| `/etc` | system configuration | `passwd`, `group`, `hostname`, `hosts`, `fstab`, `ssh/`, `nginx/` |
| `/var/log` | logs | `syslog`, `auth.log`, `dpkg.log`, `nginx/` |
| `/home` | one folder per user | `/home/deepu` |
| `/root` | administrator's home | private (`drwx------`) |
| `/usr` | installed programs | `bin/`, `lib/`, `share/` |
| `/opt` | vendor-supplied apps | third-party packages |
| `/tmp` | scratch space | cleared on reboot |
| `/dev` | devices | `null`, `tty`, `sda` |
| `/proc` | process and kernel data | `cpuinfo`, `meminfo`, one folder per PID |

### Files worth knowing

| File | Holds |
|---|---|
| `/etc/passwd` | list of users |
| `/etc/group` | groups and members |
| `/etc/shadow` | password hashes (root only) |
| `/etc/hostname` | machine name |
| `/etc/hosts` | local name-to-address mapping |
| `/etc/fstab` | disks mounted at boot |
| `/etc/resolv.conf` | DNS servers |
| `/etc/os-release` | OS name and version |

### Where to look when something breaks

| Situation | Location |
|---|---|
| Service has a wrong setting | `/etc/<service>/` |
| Service crashed, find out why | `/var/log/` |
| Which users exist | `/etc/passwd` |
| CPU or memory details | `/proc/cpuinfo`, `/proc/meminfo` |
| A vendor app was installed | `/opt/` |
| Disk is full | `/var/log`, `/var/lib`, `/tmp`, `/home` |

Example: nginx fails.

```
1. what did I configure?     /etc/nginx/nginx.conf
2. what went wrong?          tail -20 /var/log/nginx/error.log
```

### Real vs virtual

| Kind | Examples | Data |
|---|---|---|
| Real | `/etc`, `/home`, `/var`, `/usr` | stored on disk |
| Virtual | `/proc`, `/sys`, `/run` | generated live by the kernel |

Evidence for virtual: size `0`, and no `w` permission (`dr-xr-xr-x 9 root root 0 ... proc`). You read from them; you do not edit them.

### Key facts

- `/bin`, `/sbin`, `/lib` are **soft links** into `/usr`: `bin -> usr/bin`. The size `7` is the length of the text `usr/bin`.
- `/root` is the admin's home, not `/home/root`.
- `/tmp` ends in `t` (`drwxrwxrwt`): the **sticky bit**. Anyone can write, but you can delete only your own files.
- Inode numbers are unique **per filesystem**. The same number on two filesystems is a coincidence.
- On WSL, inodes have 16 digits and many folders show link count `1` and size `512`. This comes from Windows underneath, and it is not an error.

### Disk commands

| Command | Use |
|---|---|
| `df -h` | space per filesystem |
| `du -sh DIR` | size of a folder |
| `sudo du -xsh /* 2>/dev/null \| sort -rh \| head -5` | five largest top-level folders (`-x` skips `/mnt/c` on WSL) |

---

## 2. File types

### Concept

Linux treats almost everything as a file. The **type** is the **first character** of `ls -l`.

```
-rw-r--r-- 1 deepu deepu 120 Dec 3 notes.txt
│
└─ type
```

| Symbol | Type | Picture | Example | Where it matters |
|---|---|---|---|---|
| `-` | regular file | sheet of paper | `notes.txt` | everything you edit and run |
| `d` | directory | a room | `/etc` | organising files, folder permissions |
| `l` | symbolic link | shortcut | `/bin -> usr/bin` | deployments, `sites-enabled` |
| `c` | character device | keyboard (byte by byte) | `/dev/null` | `2>/dev/null` discards output |
| `b` | block device | disk (in chunks) | `/dev/sda` | disks and partitions |
| `s` | socket | phone line between programs | `/var/run/docker.sock` | Docker, databases |
| `p` | named pipe | one-way tube | `mkfifo mypipe` | passing data between programs |

Hook: `-` plain, **d**irectory, **l**ink, **c**haracter, **b**lock, **s**ocket, **p**ipe.

### Type vs content

| Question | Command | Answer |
|---|---|---|
| What kind of object is it? | `ls -l` | `-`, `d`, `l`... |
| What is inside it? | `file name` | "ASCII text", "ELF executable" |

Linux does not trust file extensions. `photo.txt` can be an image, and `file` shows the truth.

### Reading a long listing

```
-rw-r--r-- 1 deepu deepu 120 Dec  2 10:15 notes.txt
│          │ │     │     │   │            └─ name
│          │ │     │     │   └─ last modified
│          │ │     │     └─ size in bytes
│          │ │     └─ group
│          │ └─ owner
│          └─ link count
└─ type + permissions
```

Link count: for a file, the number of names pointing to it; for a folder, 2 plus its subfolders.

Real lines from a root listing:

```
lrwxrwxrwx 1 root root      7 Apr 22 2024 bin -> usr/bin    link
drwxr-xr-x 1 root root    512 Dec  3 04:25 etc              directory
-rwxr-xr-x 1 root root 644432 Apr 20 2026 init              regular file, executable
dr-xr-xr-x 9 root root      0 Dec  3 04:25 proc             virtual directory
drwxrwxrwt 1 root root    512 Dec  1 12:07 tmp              sticky bit
```

| Option | Shows |
|---|---|
| `ls -ld /etc` | the folder itself, not its contents |
| `ls -li` | inode numbers |
| `ls -la` | hidden names too |
| `ls -lh` | human-readable sizes |

---

## 3. Links

```
HARD LINK                          SOFT LINK
report.txt ─┐                      soft.txt ──► "report.txt" (a path)
            ├──► [content]                         │
hard.txt  ──┘                                      ▼
(same inode, link count 2)         report.txt ──► [content]
```

| | Soft link | Hard link |
|---|---|---|
| Create | `ln -s TARGET LINK` | `ln TARGET LINK` |
| Shows as | `l` and `->` | `-`, link count above 1 |
| Same inode as target | no | yes |
| After target is deleted | broken | still works |
| Folders and other disks | yes | no |

- Order: **target first, link name second**. `ls -l` then reads `LINK -> TARGET`.
- A soft link stores only a path, so its size equals the path length.
- Deleting a soft link removes only the shortcut: `rm link` (no trailing `/`).
- Switching a deployment: `ln -sfn NEW current` (`-f` replace, `-n` do not step into the folder).

---

## 4. Labs

Predict each result before running it.

### Lab A: the map

```bash
ls /                       # which folders from section 1 appear?
ls -l /                    # which lines start with l?
cat /etc/hostname          # one line or many?
head -3 /etc/passwd        # which user is first?
head -3 /proc/meminfo      # stored on disk?
tail -3 /var/log/dpkg.log
df -h
```

### Lab B: types

```bash
ls -ld /etc                # d
ls -l /dev/null            # c
ls -l ~/lesson1/a.txt      # -
ls -ld /bin                # l
mkfifo ~/lesson1/mypipe
ls -l ~/lesson1/mypipe     # p
file /bin/ls               # ELF executable
```

### Lab C: links

```bash
cd ~/lesson1 && echo "data" > book.txt
ln book.txt hard.txt && ln -s book.txt soft.txt
ls -li                     # who shares an inode? who starts with l?
rm book.txt
cat hard.txt               # works
cat soft.txt               # fails: broken link
rm soft.txt                # removes only the link
```

---

## 5. Common mistakes

| Mistake | Fix |
|---|---|
| Thinking `/` and `/root` are the same | `/` is the tree's top; `/root` is the admin's home |
| Saving important files in `/tmp` | it is cleared on reboot |
| Editing files in `/proc` | they are virtual; read only |
| Trusting a file's extension | use `file` |
| `ln -s` arguments reversed | target first, link name second |
| `ln` without `-s` when a shortcut was wanted | that creates a hard link (`-`, no arrow) |
| `ln -s NEW current` when `current` already exists | creates a stray link inside the target; use `ln -sfn` |
| Comparing inode numbers across filesystems | numbers are unique only within one filesystem |
