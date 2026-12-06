# Linux Notes: Text Processing

Topics covered: reading text, slicing columns (`cut`), grouping and counting (`sort`, `uniq`), filtering lines (`grep` basics), changing characters (`tr`), counting (`wc`), and `echo` vs `printf`.

**Contents:** [1. The idea](#1-the-idea) · [2. Sample files](#2-sample-files) · [3. Reading text](#3-reading-text) · [4. cut](#4-cut-pick-columns) · [5. sort and uniq](#5-sort-and-uniq-group-count-rank) · [6. grep basics](#6-grep-basics-pick-lines) · [7. tr](#7-tr-change-characters) · [8. wc](#8-wc-count) · [9. echo vs printf](#9-echo-vs-printf) · [10. Pipeline recipes](#10-pipeline-recipes) · [11. Mistakes](#11-mistakes)

---

## 1. The idea

Every text tool does the same job: **read lines in, change them a little, write lines out.** A pipe `|` joins them like a conveyor belt.

```
 lines ──► [ tool 1 ] ──► lines ──► [ tool 2 ] ──► lines ──► [ tool 3 ] ──► answer
```

- Each tool is small and does one job.
- The output of one tool is the input of the next.
- You can stop the belt at any point and look at the lines, so you always know which stage made a mistake.

**Build pipelines one stage at a time**, checking the output before adding the next pipe.

---

## 2. Sample files

### `mini.log` (two fields per line)

```bash
printf 'INFO start\nERROR disk\nINFO login\nERROR disk\nWARN memory\nERROR timeout\n' > mini.log
```
```
ERROR  disk
  1      2          field 1 = level, field 2 = message
```

### `app.log` (five fields per line)

```
2026-12-06 10:02:03 ERROR disk full
     1        2       3     4    5
```
Fields are separated by spaces, so `disk full` is fields 4 and 5.

---

## 3. Reading text

| Command | Job |
|---|---|
| `head -N file` | first N lines |
| `tail -N file` | last N lines (the newest events in a log) |
| `less file` | scroll through a big file |
| `tail -f file` | **follow** a file as it grows |
| `cat file` | print the whole file |

`less` keys: arrows or space to scroll, `/word` then Enter to search, `n` for the next match, `q` to quit.

### Following a live log

```bash
./cook.sh > cook.log 2>&1 &       # background job writes to a log
tail -f cook.log                  # watch it grow; Ctrl+C stops tail, not the job
```
`2>&1` puts the errors into the same log (the standard streams topic).

---

## 4. `cut`: pick columns

```
cut  -d' '   -f3   app.log
     │       │
     │       └─ which FIELD to keep
     └─ DELIMITER: the character that separates fields
```

| Command | Keeps | Result on `app.log` |
|---|---|---|
| `cut -d' ' -f1` | field 1 | `2026-12-06` |
| `cut -d' ' -f3` | field 3 | `ERROR` |
| `cut -d' ' -f4` | field 4 only | `disk` |
| `cut -d' ' -f4-` | field 4 **to the end** | `disk full` |
| `cut -d' ' -f2,3` | fields 2 and 3 | `10:02:03 ERROR` |

- **The file name goes with `cut`**: `cut -d' ' -f2 mini.log | sort`. Writing it after the pipe (`cut -d' ' -f2 | uniq mini.log`) leaves `cut` with no input, so it waits for the keyboard.
- Each single space starts a new field. Two spaces in a row create an empty field and shift the numbers. Check with `cat -A file`.
- Use `-f4-` when the message has several words.

---

## 5. `sort` and `uniq`: group, count, rank

### `sort`

| Command | Effect |
|---|---|
| `sort` | A to Z (groups identical lines) |
| `sort -r` | reverse |
| `sort -n` | by **number value** |
| `sort -h` | human sizes (4K, 12M, 1G) |
| `sort -rn` | biggest number first |
| `sort -rh` | largest size first |

Without `-n`, text order puts `10` before `9`:
```
printf '9\n10\n100\n' | sort       →  10, 100, 9
printf '9\n10\n100\n' | sort -n    →  9, 10, 100
```

### `uniq`

`uniq` collapses lines that are **identical and next to each other**, so always `sort` first.

```
cut -d' ' -f1 mini.log | uniq            nothing changes (no identical lines touch)
cut -d' ' -f1 mini.log | sort | uniq     ERROR, INFO, WARN (each once)
cut -d' ' -f1 mini.log | sort | uniq -c  counts each group
```

`sort` groups, `uniq` collapses, `uniq -c` counts.

### The recipe

```
cut  |  sort  |  uniq -c  |  sort -rn
slice   group    count       rank
```
```
$ cut -d' ' -f1 mini.log | sort | uniq -c | sort -rn
      3 ERROR
      2 INFO
      1 WARN
```
It answers "which value appears most?" for any column of any file.

### Two `-c` options that differ

| Command | `-c` means |
|---|---|
| `uniq -c` | **count** each group |
| `sort -c` | **check** whether the input is already sorted |

`sort -cn` printed `sort: -:2: disorder` because it was checking order, not counting.

Equal counts come out Z to A with `sort -rn`, because `-r` reverses the tie-break too.

---

## 6. `grep` basics: pick lines

```bash
grep ERROR app.log                  # lines containing ERROR
grep ERROR app.log | wc -l          # how many
grep -i error app.log               # ignore upper/lower case
```

| Idea | Meaning |
|---|---|
| `grep` filters **rows** | keeps lines that contain the word |
| `cut` filters **columns** | keeps fields of each line |

Case matters: `Error` and `ERROR` are different words. `-i` ignores case.

### Answering a real question

> Which problem happened most?

```bash
grep ERROR app.log | cut -d' ' -f4- | sort | uniq -c | sort -rn
```
```
      3 disk full
      2 timeout
```
```
app.log ─► grep ERROR ─► cut -f4- ─► sort ─► uniq -c ─► sort -rn
13 lines    5 lines       5 messages   grouped  counted    ranked
```

---

## 7. `tr`: change characters

`tr` reads from a **pipe** (not from a file name) and translates characters.

| Command | Result |
|---|---|
| `echo "hello" \| tr 'a-z' 'A-Z'` | `HELLO` |
| `echo "hello world" \| tr ' ' '_'` | `hello_world` |
| `echo "hello world" \| tr -d 'o'` | `hell wrld` (`-d` deletes) |

### Fixing mixed case before counting

`Error` and `ERROR` would be counted separately. Make them the same first:

```bash
cut -d' ' -f1 mini.log | tr 'a-z' 'A-Z' | sort | uniq -c | sort -rn
```
```
cut ─► tr 'a-z' 'A-Z' ─► sort ─► uniq -c ─► sort -rn
get    make all           group   count      rank
level  uppercase
```

---

## 8. `wc`: count

| Command | Counts |
|---|---|
| `wc -l file` | lines (`3 file`) |
| `wc -l < file` | lines, number only |
| `cmd \| wc -l` | lines of output, number only |
| `wc -w`, `wc -c` | words, bytes |

`wc -l` counts **lines of output**, so the answer depends on how many lines the input has. `cat /etc/hostname | wc -l` is `1`; `wc -l /etc/passwd` is the number of users.

---

## 9. `echo` vs `printf`

```
echo    prints your text and ALWAYS adds a new line
printf  prints exactly what you give it, nothing extra
```

| | `echo` | `printf` |
|---|---|---|
| New line at the end | automatic | add `\n` yourself |
| `\n` and `\t` | only with `echo -e` | always understood |
| Formatting numbers and padding | no | yes |
| Several lines in one command | awkward | easy |
| Same behaviour in every shell | no | yes |

```bash
echo "a\nb"              # a\nb            (backslash printed literally)
echo -e "a\nb"           # a, then b
printf "a\nb\n"          # a, then b
printf "%s\n" banana apple cherry      # the format repeats for every value
```

| Placeholder | Meaning |
|---|---|
| `%s` | a string |
| `%d` | a whole number |
| `%5s` | padded to 5 characters |
| `%.2f` | decimal with 2 places |

Safe way to print any value exactly: `printf "%s\n" "$value"`. A value starting with `-` can be mistaken for an option by `echo`.

Use `echo` for quick one-line messages. Use `printf` to create multi-line files and for exact output.

---

## 10. Pipeline recipes

```bash
# rank values of one column
cut -d' ' -f3 app.log | sort | uniq -c | sort -rn

# count lines that match
grep ERROR app.log | wc -l

# most common error message
grep ERROR app.log | cut -d' ' -f4- | sort | uniq -c | sort -rn

# case-insensitive count of levels
cut -d' ' -f1 mini.log | tr 'a-z' 'A-Z' | sort | uniq -c | sort -rn

# save a result and see it at the same time
grep ERROR app.log | tee errors.txt | wc -l

# five largest folders in home
du -sh ~/* 2>/dev/null | sort -rh | head -5
```

### Quick reference

| I want to... | Tool |
|---|---|
| see the start or end of a file | `head -N`, `tail -N` |
| scroll a big file | `less` |
| watch a log live | `tail -f` |
| keep some lines | `grep WORD` |
| keep one column | `cut -d' ' -f3` |
| keep from a column to the end | `cut -d' ' -f4-` |
| bring identical lines together | `sort` |
| count each different line | `sort \| uniq -c` |
| rank by count | `sort -rn` |
| change letters or characters | `tr` |
| count lines | `wc -l` |
| make a multi-line file | `printf "a\nb\n" > file` |
