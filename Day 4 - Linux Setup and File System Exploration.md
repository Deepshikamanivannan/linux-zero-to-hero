# Linux Core Topics: Crisp Notes

Quick reference for five topics. Each one has the concept, the commands, the rules to remember and the usual mistakes.

**Contents**

1. [Hard link vs soft link](#1-hard-link-vs-soft-link)
2. [Input/output redirection and pipes](#2-inputoutput-redirection-and-pipes)
3. [User and group management](#3-user-and-group-management)
4. [Ownership and permissions](#4-ownership-and-permissions)
5. [Process management](#5-process-management)

---

## 1. Hard link vs soft link

### Concept

```
HARD LINK                          SOFT (SYMBOLIC) LINK
report.txt ─┐                      soft.txt ──► "report.txt" (a stored path)
            ├──► [content]                         │
hard.txt  ──┘                                      ▼
(same inode, link count 2)         report.txt ──► [content]
```

- A **hard link** is a second **name** for the same content.
- A **soft link** is a **shortcut** that stores a path.

### Comparison

| | Soft link | Hard link |
|---|---|---|
| Create | `ln -s TARGET LINK` | `ln TARGET LINK` |
| `ls -l` shows | `l` and `LINK -> TARGET` | normal `-`, link count above 1 |
| Same inode as target | no | yes |
| Target deleted | link breaks | content survives |
| Can point to a folder | yes | no |
| Crosses filesystems | yes | no |
| Size | length of the stored path | size of the content |

### Commands

| Command | Use |
|---|---|
| `ln TARGET LINK` | hard link |
| `ln -s TARGET LINK` | soft link |
| `ln -sfn NEW LINK` | replace an existing soft link (`-f` force, `-n` treat the link as a file) |
| `ls -li` | show inode numbers |
| `ls -l LINK` | show where a soft link points |
| `rm LINK` | remove a link only (no trailing `/`) |

### Rules

- **Target first, link name second**, as in `cp` and `mv`.
- Equal inode numbers mean the same content.
- Link count is the number of names for that content.
- Removing a link never removes the target.

### Deploy pattern

```
current ──► releases/release-2          switch:    ln -sfn releases/release-1 current
```
One command switches or rolls back a release without touching the release folders.

### Common mistakes

| Mistake | Fix |
|---|---|
| `ln` without `-s` when a shortcut was wanted | creates a hard link (no arrow); add `-s` |
| Arguments reversed | target first |
| `ln -s NEW current` when `current` exists | stray link inside the target folder; use `-sfn` |
| `rm current/` | may act on the target; use `rm current` |

---

## 2. Input/output redirection and pipes

### Concept

Every command has three streams:

```
              +-----------+
 input  ───►  |  command  | ───► 1 stdout : normal results ───► screen
 (0 stdin)    +-----------+ ───► 2 stderr : error messages ───► screen
```

| Number | Name | Carries |
|---|---|---|
| 0 | stdin | input |
| 1 | stdout | normal results |
| 2 | stderr | errors |

### Redirection

| Write | Meaning |
|---|---|
| `> file` | results to file, **overwrite** |
| `>> file` | results to file, **append** |
| `2> file` | errors to file |
| `> out 2> err` | results and errors to separate files |
| `2>/dev/null` | discard errors |
| `>/dev/null 2>&1` | discard everything |

```
>   whiteboard: wipe, then write
>>  notebook:   add at the bottom
```

`/dev/null` is a black hole. Put `2>` on the command that produces the errors.

### Pipes

```
>  sends output to a FILE
|  sends output to ANOTHER COMMAND

 ls /etc   |   sort   |   head -3
 (produce)     (order)    (keep 3)
```

Rules:
- The right side of `|` must be a **command**, never a file or folder.
- Only stdout passes through; errors still reach the screen.
- `cd` inside a pipe does not move your shell.

### Connectors

| Symbol | Meaning | Example |
|---|---|---|
| `\|` | feed output of left into right | `ls \| wc -l` |
| `&&` | run right only if left succeeded | `cd /tmp && ls` |
| `;` | run right regardless | `cd /tmp ; ls` |

### Text tools used in pipelines

| Command | Does |
|---|---|
| `head -N` / `tail -N` | first / last N lines |
| `sort` / `sort -r` | order / reverse |
| `sort -n` / `sort -h` | numeric / human sizes (4K, 12M, 1G) |
| `uniq` | remove **adjacent** duplicates (sort first) |
| `wc -l` | count lines |
| `grep word` | keep lines containing the word |
| `ls -t` | newest first, names only |

### Build pipelines one stage at a time

```bash
du -sh ~/*                                    # 1 raw output
du -sh ~/* 2>/dev/null                        # 2 errors hidden
du -sh ~/* 2>/dev/null | sort -rh             # 3 sorted
du -sh ~/* 2>/dev/null | sort -rh | head -3   # 4 top 3
du -sh ~/* 2>/dev/null | sort -rh | head -3 > top3.txt   # 5 saved
```

### Useful patterns

```bash
ls /etc | wc -l                         # items in /etc
wc -l /etc/passwd                       # number of users
ls -t /var/log 2>/dev/null | head -5    # five newest names
sort f.txt | uniq | wc -l               # distinct lines
ps aux | grep nginx                     # is nginx running?
```

### Common mistakes

| Mistake | Fix |
|---|---|
| `tail -5 \| /var/log` | `tail -5 /var/log/file` (a pipe needs a command on the right) |
| `cd /var/log \| ls` | `ls /var/log` or `cd /var/log && ls` |
| `2>` after `head` | put it on the command that errors (`du`, `ls`) |
| `>` instead of `>>` | `>` erases the old content |
| `uniq` without `sort` | only adjacent duplicates are removed |
| Hiding errors while debugging | removes the evidence you need |

---

## 3. User and group management

### Concept

```
USER  = an identity (person or program)       root = administrator, UID 0
GROUP = a named set of users
```

| Why users | Why groups |
|---|---|
| accountability (who did it) | give access to a team once |
| least privilege | new member joins, gets access |
| clean offboarding | member leaves, loses access |
| safer services (`www-data`, not root) | |

| Kind | UID | Example |
|---|---|---|
| root | 0 | administrator |
| normal | 1000 and up | deepu, alice |
| service | 1 to 999 | www-data |

Each user has one **primary group** (owns the files they create) and any number of **secondary groups**.

### Account files

| File | Holds | Readable by |
|---|---|---|
| `/etc/passwd` | users | everyone |
| `/etc/group` | groups and members | everyone |
| `/etc/shadow` | password hashes | root only |

```
deepu : x : 1000 : 1000 :   : /home/deepu : /bin/bash
username  x=hash in shadow  UID  GID  comment  home folder  shell
```

### Lifecycle commands (need `sudo`)

```
CREATE
sudo useradd -m -s /bin/bash alice       -m home folder, -s login shell
sudo passwd alice                        set the password
sudo groupadd devs                       create a group
sudo usermod -aG devs alice              add to a group (NEVER without -a)

CHECK
id alice                                 UID, primary group, all groups
getent group devs                        members of a group
grep alice /etc/passwd                   home folder and shell
sudo passwd -S alice                     NP none · P set · L locked

CONTROL
sudo passwd -l alice                     lock
sudo passwd -u alice                     unlock
sudo passwd -e alice                     force change at next login
sudo chage -l alice                      show password aging
sudo chage -M 90 -W 7 alice              expire every 90 days, warn 7

REMOVE
sudo gpasswd -d alice devs               remove from a group
sudo userdel -r alice                    delete user and home folder
sudo groupdel devs                       delete a group
```

### Inspect (read-only)

| Command | Shows |
|---|---|
| `whoami` | current user |
| `id` | UID, primary GID, all groups |
| `groups` | group names (takes a username, not a group) |
| `wc -l /etc/passwd` | number of users |

### Switching identity

| Command | Meaning |
|---|---|
| `sudo CMD` | run one command as root, using your password |
| `sudo -u alice CMD` | run one command as alice |
| `su - alice` | become alice (needs her password); `exit` to return |

### Rules

- **`-aG` together**: `usermod -G` without `-a` replaces all groups and can remove `sudo`.
- **Check after every change** with `id`.
- **Lock first, delete later**: locking is reversible.
- New group membership applies to new login sessions.
- `userdel -r` also removes the user's private group; `groupdel` is for groups you created.
- A `!` before the hash in `/etc/shadow` means locked.

### Common mistakes

| Mistake | Fix |
|---|---|
| `useradd alice` without `-m` | no home folder; use `-m` |
| Adding to a group that does not exist | `groupadd` first |
| `getent group dev` for a group named `devs` | empty output means no such name; check spelling |
| `groups devs` | `groups` expects a user; use `getent group devs` |
| `cat /etc/shadow` without root | `Permission denied` by design; use `sudo` |
| Trailing `/` on a file (`/etc/shadow/`) | `Not a directory`; leave it off |

---

## 4. Ownership and permissions

### Ownership

Every file has **one owner** and **one group**; everyone else is "others".

```
-rw-r--r-- 1  deepu  devs  120 Dec 4 notes.txt
              owner  group
```

Linux checks the role in order: **owner**, then **group**, then **others**, and applies the first match.

| Command | Effect |
|---|---|
| `sudo chown alice file` | change owner |
| `sudo chown alice:devs file` | change owner and group |
| `sudo chgrp devs file` | change group only |
| `sudo chown -R alice:devs dir` | apply to everything inside |
| `ls -ld dir` | owner and permissions of the folder itself |

`chown` needs `sudo`. New files belong to you and your **primary** group.

### Reading permissions

```
 -   rwx  r-x  r--
 │   │    │    └─ others
 │   │    └────── group
 │   └─────────── owner
 └─────────────── type

 r = 4    w = 2    x = 1        rwx = 7, r-x = 5, r-- = 4
 rwxr-xr--  =  754
```

### Files vs folders

| | File | Folder |
|---|---|---|
| `r` | read content | list names (`ls`) |
| `w` | change content | add, delete, rename inside |
| `x` | run as program | enter (`cd`) and reach contents |

- Without `x` on a folder you cannot enter it.
- Deleting a file needs `w` on the **folder**, not on the file.

### Changing permissions

| Style | Syntax | Use when |
|---|---|---|
| Numeric | `chmod 755 file` | you know the final result |
| Symbolic | `chmod u+x file` | you change one bit |

```
chmod u+x file      owner gets execute
chmod g-w file      group loses write
chmod o= file       others get nothing
chmod a+r file      everyone gets read

u owner · g group · o others · a all      + add · - remove · = set exactly
```

`chmod` takes digits or `+`/`-`. `chown` takes `user:group`. A colon or a username means `chown`.

### Numbers to know

| Number | Letters | Use |
|---|---|---|
| 644 | rw-r--r-- | regular files |
| 755 | rwxr-xr-x | scripts and folders |
| 640 | rw-r----- | owner edits, group reads |
| 600 | rw------- | private keys (SSH requires it) |
| 700 | rwx------ | private folders |
| 770 | rwxrwx--- | team folder |
| 777 | rwxrwxrwx | avoid |

New files start at 644 and folders at 755 because `umask 022` is subtracted from 666 and 777. Run `umask` to see it.

### Special bits

| Bit | Shown as | Effect |
|---|---|---|
| sticky | `drwxrwxrwt` (`/tmp`) | anyone can write, you can delete only your own files |
| setgid | `drwxrws---` (`chmod 2770`) | new files inherit the folder's group |

### Test as another user

```bash
sudo -u alice cat /path/file        # works or Permission denied
```

### Shared team folder

```bash
sudo mkdir /opt/team
sudo chown root:devs /opt/team
sudo chmod 2770 /opt/team           # setgid, owner and group full, others none
ls -ld /opt/team                    # drwxrws---
sudo -u alice touch /opt/team/a.txt # works (alice in devs)
sudo -u carol ls /opt/team          # denied (carol not in devs)
```

### Reading permission errors

| Message | Cause | Check |
|---|---|---|
| `Permission denied` on `./run.sh` | no `x` | `ls -l run.sh`, then `chmod u+x run.sh` |
| `Permission denied` on `touch /release-1` | leading `/` pointed at the tree top | read the path in the message |
| `Permission denied` entering a folder | no `x` on it | `ls -ld folder` |
| `chmod: invalid mode: 'alice:devs'` | used `chmod` instead of `chown` | `sudo chown alice:devs file` |

Fix the cause shown by `ls -l`. Do not reach for `chmod 777`.

---

## 5. Process management

### Concept

```
PROGRAM = a recipe on disk, does nothing
PROCESS = a running instance, uses CPU and memory
```

| Term | Meaning |
|---|---|
| PID | unique process number while it runs |
| Owner | the user who started it; it can do only what that user may do |
| Parent | the process that started it |

`ps aux` is Task Manager as text; `kill` is "End task".

```
PID 1   init / systemd (root)    first process, ancestor of all
 └── bash (deepu)                your terminal
      └── ps                     the command you typed
```

On a regular server PID 1 is usually `systemd`; on WSL it is `init`.

### Inspect

| Command | Shows |
|---|---|
| `ps` | processes of your terminal |
| `ps aux` | all processes (`a` all users, `u` user-friendly, `x` background too) |
| `echo $$` | PID of your shell |
| `ps aux \| head -5` | first lines |
| `ps aux \| wc -l` | roughly how many processes (includes the heading) |
| `ps aux \| grep nginx` | is nginx running? |
| `top` | live view (`q` to quit) |

Columns: `USER`, `PID`, `%CPU`, `%MEM`, `COMMAND`. `grep` appears in its own results, because it is a process too.

### Control

| Command | Effect |
|---|---|
| `sleep 300 &` | start a harmless background job |
| `jobs` | list your background jobs |
| `kill PID` | polite stop (SIGTERM) |
| `kill -9 PID` | force stop (SIGKILL), last resort, no clean-up |

Always try plain `kill` first.

### Why you look at processes

| Report | Question | Command |
|---|---|---|
| Server is slow | what uses CPU or memory? | `ps aux`, read `%CPU` and `%MEM` |
| Website down | is the service running? | `ps aux \| grep <service>` |
| Script stuck | which PID? | `ps`, then `kill PID` |

### Common mistakes

| Mistake | Fix |
|---|---|
| Using `kill -9` first | try `kill PID` first |
| Killing by guessed PID | confirm with `ps aux \| grep name` |
| Running services as root | use a service user; a compromise stays small |
| Counting the `grep` line as a real match | ignore it |
