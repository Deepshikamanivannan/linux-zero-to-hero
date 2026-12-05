# Linux Notes: Foreground vs Background Jobs, and Standard Input, Output and Error

**Contents:** [1. Foreground vs background jobs](#1-foreground-vs-background-jobs) · [2. Standard input, output and error](#2-standard-input-output-and-error)

---

## 1. Foreground vs background jobs

### Concept

A **job** is a command started from your terminal. The terminal can give full attention to **one** job at a time.

```
FOREGROUND   holds the terminal until it finishes
BACKGROUND   runs by itself; the terminal stays free
```

Kitchen picture: the terminal is a stove with one burner. A foreground job is a pot you stand over; a background job is a rice cooker you walk away from.

### State diagram

```
FOREGROUND ──Ctrl+Z──► PAUSED ──bg──► BACKGROUND (running)
     ▲                    │                  │
     └─────────fg─────────┴──────fg──────────┘
```

### Commands

| Command | Effect |
|---|---|
| `sleep 300` | foreground job (the terminal is stuck) |
| `sleep 300 &` | start in the background; prints `[1] 59` (job number, PID) |
| `jobs` | list the jobs of **this** terminal |
| `Ctrl+C` | stop the foreground job |
| `Ctrl+Z` | pause the foreground job |
| `bg` | resume a paused job in the background |
| `fg` | bring a job to the foreground |
| `fg %1`, `bg %1` | choose a job by number |
| `kill PID` or `kill %1` | polite stop (SIGTERM) |
| `kill -9 PID` | force stop (SIGKILL), last resort, no clean-up |
| `nohup cmd &` | keep running after the terminal closes |
| `ps aux \| grep name` | find a job's PID |

### Reading the output

```
[1]- Running   sleep 300 &
[2]+ Running   nohup sleep 400 &
```

| Part | Meaning |
|---|---|
| `[1]`, `[2]` | job numbers, valid only in this terminal |
| `+` | the current job (what `fg` and `bg` pick by default) |
| `-` | the previous job |
| `Running`, `Stopped`, `Terminated` | job state |

- `jobs` shows the jobs of your terminal; `ps aux` shows every process on the system.
- `Terminated` is reported the **next time the prompt is drawn**, so it can appear one command late. `ps aux` shows the truth.
- `kill %1` works only in the same terminal; `kill PID` works from anywhere.

### nohup

Background jobs are tied to the terminal, and most die when it closes. `nohup` makes a job ignore that.

```bash
nohup sleep 400 &                       # output goes to nohup.out
nohup command > output.log 2>&1 &       # choose where the output goes
```

### Real uses

| Situation | Tool |
|---|---|
| Long backup while you check logs | `backup.sh &` |
| Long restore on a remote server | `nohup restore.sh > restore.log 2>&1 &`, then log out |
| A job is hogging the terminal | `Ctrl+Z`, then `bg` |
| A job must be stopped | `kill PID`; `kill -9 PID` only if it ignores you |

### Mistakes

| Mistake | Fix |
|---|---|
| `sleep 300 &&` | `&&` means "then, if it succeeded"; a single `&` backgrounds |
| `kill -9` first | try plain `kill` first |
| Killing a guessed PID | confirm with `ps aux \| grep name` |
| Expecting jobs to survive logout | use `nohup` |

### Practice lab

```bash
sleep 300                 # try typing ls, then Ctrl+C
sleep 300 &
jobs
fg                        # then Ctrl+Z
jobs
bg
ps aux | grep sleep       # note the PID
kill %1
nohup sleep 400 &
jobs
kill %1
```

---

## 2. Standard input, output and error

### Concept

Every command has three streams, like a kitchen with three windows:

```
                 ┌──────────────────────────┐
  0 stdin   ───► │                          │ ───► 1 stdout   normal results
  input          │   COMMAND  (the cook)    │
                 │                          │ ───► 2 stderr   error messages
                 └──────────────────────────┘
```

| Number | Name | Carries | Default |
|---|---|---|---|
| 0 | stdin | input | keyboard |
| 1 | stdout | normal results | screen |
| 2 | stderr | errors | screen |

Results and errors both reach the screen by default, so they look like one stream. They are separate, which is why they can be sent to different places.

### Redirection

| Write | Meaning |
|---|---|
| `> file` | results to file, **overwrite** |
| `>> file` | results to file, **append** |
| `2> file` | errors to file |
| `2>> file` | errors appended |
| `> out 2> err` | results and errors to separate files |
| `> all.log 2>&1` | results **and** errors to one file |
| `2>/dev/null` | discard errors |
| `> /dev/null 2>&1` | discard everything |
| `< file` | feed a file in as input |

```
>   whiteboard: wipe, then write
>>  notebook:   add at the bottom
```

### The `2>&1` order

`2>&1` means "send stream 2 to wherever stream 1 points **right now**". Put it **last**.

```
command > all.log 2>&1     both in the file
command 2>&1 > all.log     errors still go to the screen
```

### Input: `<` and typing

```
wc -l < real.txt        →  1               (just the number)
wc -l real.txt          →  1 real.txt      (number and file name)
cat > notes.txt         type lines, finish with Ctrl+D
```
`Ctrl+D` means "no more input".

### `tee`: watch and save

```
command ───► tee ───► screen
               └────► file
```

```bash
ls /etc | tee list.txt            # see it and save it
echo "line" | tee -a notes.txt    # -a appends instead of overwriting
ls /etc | tee list.txt | wc -l    # save, and keep going down the pipeline
```

### The `sudo` and `>` trap

```bash
sudo echo "x" > /etc/somefile            Permission denied
echo "x" | sudo tee /etc/somefile        works
```
`sudo` applies only to `echo`. **Your own shell** opens the file for `>`, and your shell is not root. Let `tee` do the writing, with `sudo`.

### Quick reference

| I want to... | Write |
|---|---|
| save results | `> file` |
| add results | `>> file` |
| save errors | `2> file` |
| save both | `> file 2>&1` |
| hide errors | `2>/dev/null` |
| hide everything | `> /dev/null 2>&1` |
| feed a file in | `< file` |
| type input by hand | `cat > file`, then `Ctrl+D` |
| watch and save | `command \| tee file` |

### Mistakes

| Mistake | Fix |
|---|---|
| `2>` placed after `head` | put it on the command that produces the errors (`du`, `ls`) |
| `>` instead of `>>` | `>` erases the old content |
| `2>&1 > file` | `2>&1` goes last |
| Hiding errors while debugging | removes the evidence you need |
| `sudo cmd > protected-file` | `cmd \| sudo tee protected-file` |
| `tail -5 \| /var/log` | the right side of a pipe must be a command |

### Practice lab

```bash
cd ~/demo && echo "hello" > real.txt          # missing.txt does not exist
cat real.txt missing.txt                      # result and error on screen
cat real.txt missing.txt > out.txt            # error still on screen
cat real.txt missing.txt 2> err.txt           # result on screen, error in file
cat real.txt missing.txt > all.txt 2>&1       # screen empty, both in file
wc -l < real.txt ; wc -l real.txt
cat > notes.txt                               # type two lines, Ctrl+D
ls /etc | tee list.txt | wc -l
echo "extra" | tee -a notes.txt
```
