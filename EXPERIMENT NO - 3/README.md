# Operating Systems Lab – Practical Session 3

**Ritheep · 25MVCSD0010**

Adapted from [yagnasribitra-cell’s OS lab](https://github.com/yagnasribitra-cell/OS-LAB-EXPERIMENTS/tree/main/EXPERIMENT%20NO%20-%203). The screenshots are edited examples. No commands were run for this version.


## Topic: System Calls

### Aim
To implement and execute process management and file I/O system calls using Python in Ubuntu Linux.

---

## Program 1: Process System Calls

**File Name:** `process_calls.py`

### System Calls Used

| System Call | Description |
|---|---|
| `fork()` | Creates a child process. |
| `exec()` | Replaces the current process with a new program. |
| `wait()` | Makes the parent wait for the child process. |
| `getpid()` | Returns the current process ID. |
| `getppid()` | Returns the parent process ID. |

### Execution

```bash
python3 process_calls.py
```

[See the combined sample output below](#sample-output)

---

## Program 2: File Copy Using I/O System Calls

**File Name:** `file_copy.py`

### System Calls Used

| System Call | Description |
|---|---|
| `open()` | Opens a file. |
| `read()` | Reads data from a file. |
| `write()` | Writes data into a file. |
| `close()` | Closes an opened file. |

### Execution

```bash
python3 file_copy.py
```

### Verify the Output

```bash
cat destination.txt
```

### Sample Output

![Process and file copy examples](screenshots/system_calls.png)

**Subject:** Operating Systems Lab  
**Practical Session:** 03  
**Topic:** System Calls

