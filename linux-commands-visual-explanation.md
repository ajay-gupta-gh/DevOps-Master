
# 🐧 LINUX COMMANDS: VISUAL OUTPUT ANALYSIS & CROSS-INTERVIEW QUESTIONS
## Complete Output Breakdown with Interview Q&A

---

## 📋 Table of Contents

1. [Process Management](#1-process-management-commands)
2. [Memory & CPU Monitoring](#2-memory--cpu-monitoring)
3. [Disk & Storage](#3-disk--storage-commands)
4. [Network Troubleshooting](#4-network-troubleshooting)
5. [User & Permissions](#5-user--permissions-commands)
6. [System Logs & Journal](#6-system-logs--journal-commands)
7. [Package Management](#7-package-management)
8. [Service Management](#8-service-management)
9. [Container & Docker](#9-container--docker-commands)
10. [Advanced System Analysis](#10-advanced-system-analysis)

---

# 1. PROCESS MANAGEMENT COMMANDS

## Command: `ps aux`

**Question:** How do you find all processes consuming CPU and memory?

```bash
$ ps aux --sort=-%cpu | head -20
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: ps aux --sort=-%cpu (Top 20 CPU-consuming processes)                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│ USER       PID     %CPU  %MEM    VSZ     RSS    TTY    STAT   START  TIME  │
│ ──────────────────────────────────────────────────────────────────────────  │
│ postgres   1842    85.3  12.5   524288  156432  ?      S      08:30  245:23│
│ redis-ser  2156    12.1   2.3    98765   28934  ?      S      08:45  045:12│
│ node       4521     8.7   4.2   234567   52100  ?      S      09:00  012:34│
│ java       3201     7.2   8.9   678901  112340  ?      S      08:15  189:56│
│ postgres   4522     5.8   3.1    98765   38921  ?      S      09:30  023:45│
│ python     5678     4.3   1.8    45678   22100  ?      S      10:00  005:12│
│ nginx      1892     2.9   0.8    23456   10234  ?      S      08:00  001:23│
│ mysql      2341     2.1   5.6   345678   70120  ?      S      08:00  156:34│
│ docker     3456     1.8   1.2   123456   15120  ?      S      08:00  003:21│
│ cron       1234     0.5   0.1     9876    1200  ?      Ss     08:00  000:45│
│ systemd    1        0.1   0.2    67890    8900  ?      Ss     08:00  000:12│
│ sshd       2345     0.1   0.3    23456    3400  ?      Ss     08:00  000:23│
│ bash       3421     0.1   0.1     8900    1200  pts/0  Ss     10:30  000:01│
│ ps         8934     0.0   0.1     8900    1100  pts/0  R+     11:00  000:00│
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Field-by-Field Explanation:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ FIELD BREAKDOWN                                                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│ USER       → Owner of the process (postgres, redis-ser, node, etc.)        │
│                                                                             │
│ PID        → Process ID (unique identifier, range: 1 to 65535 typically)   │
│             → PID 1 is always 'init' or 'systemd'                          │
│                                                                             │
│ %CPU       → Percentage of CPU usage (85.3% = very high!)                  │
│             → Normal range: 0.0 - 100% per core                             │
│             → Multi-threaded processes can exceed 100%                     │
│                                                                             │
│ %MEM       → Percentage of RAM usage (12.5% = 12.5% of total RAM)          │
│             → VSZ/RSS show actual memory in KB                              │
│                                                                             │
│ VSZ        → Virtual Memory Size (total allocated, KB)                      │
│             → Can be larger than actual usage                               │
│                                                                             │
│ RSS        → Resident Set Size (actual physical memory used, KB)            │
│             → This is what matters for actual memory consumption            │
│                                                                             │
│ TTY        → Terminal associated (pts/0 = pseudo terminal, ? = no terminal)│
│             → ? means daemon/background process                             │
│                                                                             │
│ STAT       → Process State Codes:                                           │
│             │ S = Sleeping (waiting for event)                              │
│             │ R = Running (actually executing)                              │
│             │ D = Uninterruptible sleep (I/O wait) ⚠️ PROBLEM               │
│             │ Z = Zombie (parent not waiting) ⚠️ PROBLEM                    │
│             │ T = Stopped (suspended)                                       │
│             │ s = Session leader                                            │
│             │ + = Foreground process group                                  │
│                                                                             │
│ START      → When process started (08:30 = 8:30 AM)                         │
│                                                                             │
│ TIME       → Total CPU time consumed (245:23 = 245 min 23 sec)              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Red Flags in Output:**

```
⚠️  ALERT INDICATORS:

1. 85.3% CPU on 'postgres'   → Database query optimization needed
2. VSZ >> RSS (postgres)     → Large virtual allocation, may indicate memory leak
3. STAT column shows 'D'     → Process stuck in I/O wait, investigate disk
4. STAT column shows 'Z'     → Zombie process, parent not cleaning up
5. High RSS with low %CPU    → Memory leak, not CPU bound
6. ps showing 100%+ CPU      → Multi-threaded or running on multiple cores
```

---

**Cross-Interview Questions:**

<details>
<summary><strong>Q1: What does VSZ vs RSS mean? When should you worry?</strong></summary>

**Answer:**

VSZ (Virtual Set Size) = Memory allocated by process including:
- Memory mapped but not loaded
- Swapped out memory
- Shared libraries

RSS (Resident Set Size) = Physical RAM actually used

**Example from output:**
```
postgres   VSZ=524288 KB (512 MB virtual), RSS=156432 KB (152 MB actual)
```

**Why it matters:**
- VSZ >> RSS is normal for applications using shared libraries
- VSZ growing but RSS stable = memory leak in virtual allocation
- RSS growing continuously = real memory leak (DANGER!)
- RSS suddenly drops = may indicate crash or OOM kill

```bash
# Watch memory growth
watch -n 5 'ps aux --sort=-rss | head -10'
```
</details>

<details>
<summary><strong>Q2: How do you find a zombie process?</strong></summary>

**Answer:**

```bash
# Method 1: Using ps
ps aux | grep 'Z'
# or more specific
ps aux | awk '$8 ~ /Z/ {print}'

# Method 2: Using top
top
# Press 'z' to highlight zombie rows

# Output example:
USER       PID %CPU %MEM    VSZ   RSS TTY    STAT   TIME    COMMAND
defunct    4521  0.0  0.0      0     0 ?        Z      00:00    <defunct>

# Find parent
ps -o pid,ppid,stat,cmd -p 4521
# PID=4521, PPID=3421 (parent process)

# Kill parent to clean up zombie
kill -CHLD 3421
# or if parent won't respond
kill -9 3421
```
</details>

<details>
<summary><strong>Q3: What's the difference between ps and top for process monitoring?</strong></summary>

**Answer:**

| Aspect | ps | top |
|--------|----|----|
| **Update** | Static snapshot | Real-time, continuous |
| **CPU%** | Since process start | Current, rolling average |
| **Memory** | At that moment | Current, with buffer |
| **Columns** | More detailed | Fewer, aggregated |
| **Usage** | Scripting, forensics | Live monitoring |
| **Performance** | Low impact | Slight overhead |

```bash
# ps - snapshot, great for scripts
ps aux | grep nginx > /tmp/nginx_procs.txt

# top - live monitoring
top -p $(pgrep -d',' nginx)
```
</details>

---

## Command: `top` (with enhanced view)

**Question:** Server is slow. Use `top` to identify the issue.

```bash
$ top
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: top - 11:15:23 up 45 days, 3:22, 3 users, load average: 8.47, 7.21 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│ Tasks: 245 total,   5 running, 239 sleeping,   1 stopped,   0 zombie       │
│                                                                             │
│ %Cpu(s): 78.5 us, 12.3 sy,  0.0 ni,  8.9 id,  0.0 wa,  0.2 hi,  0.1 si     │
│         └───────┘  └─────┘                      └─────┘                     │
│         user%      system%                      idle%                       │
│                                                                             │
│ MiB Mem :  32768.0 total,   4823.5 free,  24789.2 used,   3155.3 buff/cache│
│ MiB Swap:   8192.0 total,   8192.0 free,      0.0 used.  15432.9 avail Mem │
│                                                                             │
│  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND │
│ ──────────────────────────────────────────────────────────────────────────  │
│1842 postgres   20   0  524288 156432  34210 S  85.3  0.5   245:23 postgres  │
│2156 redis-ser  20   0   98765  28934  15230 S  12.1  0.1   045:12 redis-se │
│4521 node       20   0  234567  52100  12340 S   8.7  0.2   012:34 node     │
│3421 java       20   0  678901 112340  28920 S   7.2  0.3   189:56 java     │
│4522 postgres   20   0   98765  38921  15230 S   5.8  0.1   023:45 postgres  │
│ 891 root       20   0   12345   8900   2100 S   0.5  0.0   001:12 kworker  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Section-by-Section Analysis:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ SECTION 1: SYSTEM OVERVIEW                                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│ top - 11:15:23                          → Current time                      │
│ up 45 days, 3:22                        → System uptime (45 days!)          │
│ 3 users                                 → 3 logged-in users                 │
│ load average: 8.47, 7.21, 6.89          → 1min, 5min, 15min load avg        │
│                                              ▲                              │
│                                              │                              │
│                              Load Average = processes waiting for CPU       │
│                              If load > num cores, system is overloaded      │
│                              (This server has 16 cores, load 8.47 = OK)     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│ SECTION 2: CPU BREAKDOWN (Critical!)                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│ %Cpu(s): 78.5 us, 12.3 sy,  0.0 ni,  8.9 id,  0.0 wa,  0.2 hi,  0.1 si     │
│         │     │    │        │                │        │      │      │       │
│         │     │    │        │                │        │      │      └── softirq│
│         │     │    │        │                │        │      └── hardware irq│
│         │     │    │        │                │        └── I/O wait (0%)     │
│         │     │    │        │                └── idle (8.9% = bad!)        │
│         │     │    │        └── nice (priority lowered processes)          │
│         │     │    └── system/kernel time                                 │
│         │     └── user space processes                                    │
│         └── user space CPU (78.5% = HIGH!)                                │
│                                                                             │
│ 🔍 DIAGNOSIS GUIDE:                                                        │
│                                                                             │
│ Scenario                    → What it indicates                           │
│ ──────────────────────────                                                    │
│ wa (I/O wait) high          → Disk bottleneck or NFS issue                 │
│ us (user) high              → Application is CPU-bound                     │
│ sy (system) high            → Kernel overhead, too many syscalls           │
│ id (idle) high              → System underutilized (normal)                │
│ id low, wa low, us high     → CPU bottleneck (need more cores)             │
│ id low, wa high             → I/O bottleneck (need faster disks)           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│ SECTION 3: MEMORY BREAKDOWN                                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│ MiB Mem :  32768.0 total,   4823.5 free,  24789.2 used,   3155.3 buff/cache│
│            │                          │                      │              │
│            │                          │                      └── buffers/cache│
│            │                          │                        (can be freed) │
│            │                          └── Actually used by applications    │
│            └── Total RAM installed (32 GB)                                  │
│                                                                             │
│ Available Memory Calculation:                                               │
│ actual_available = free + buff/cache                                        │
│                 = 4823.5 + 3155.3 = 7978.8 MB (plenty!)                    │
│                                                                             │
│ ⚠️  WARNING SIGNS:                                                         │
│ - used close to total    → Memory pressure                                 │
│ - swap used > 0         → System is swapping (BAD!)                        │
│ - buff/cache growing    → Normal (Linux caches for performance)            │
│                                                                             │
│ MiB Swap:   8192.0 total,   8192.0 free,      0.0 used                     │
│             │                         │                                    │
│             │                         └── SWAP NOT USED (Good!)            │
│             └── Swap partition size (8 GB)                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Key Interactive Commands in top:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ TOP INTERACTIVE COMMANDS (press while top is running)                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Key    Action                      Use Case                                │
│ ─────   ──────────────────────────  ─────────────────────────────────       │
│  P      Sort by CPU                 Find CPU hogs                           │
│  M      Sort by MEM                 Find memory hogs                       │
│  N      Sort by PID                 Organizational                          │
│  T      Sort by TIME                Find longest running                    │
│                                                                             │
│  k      Kill process                Stop runaway process                    │
│  r      Renice process              Lower priority                          │
│                                                                             │
│  1      Toggle CPU per-core view    Check individual cores                 │
│  c      Show full command path      See exact command                       │
│  v      Toggle tree view            Parent-child relationships              │
│                                                                             │
│  W      Save current view           Make settings permanent                 │
│  ?      Help screen                 Show all commands                       │
│  q      Quit                        Exit top                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

**Cross-Interview Questions:**

<details>
<summary><strong>Q4: What does load average mean? When should you worry?</strong></summary>

**Answer:**

Load average = Number of processes waiting for CPU OR I/O

```
Load Average: 8.47, 7.21, 6.89
              │      │      │
              │      │      └── 15-minute average
              │      └── 5-minute average
              └── 1-minute average (most recent)
```

**Interpretation:**
```bash
# Check number of CPU cores
nproc          # Shows: 16
# OR
grep processor /proc/cpuinfo | wc -l  # Shows: 16

# Load interpretation for 16-core system:
load < 16      → Underutilized (normal)
load 16-32     → Partially busy
load > 32      → Overloaded (8.47 is fine for 16 cores)
load > 64      → Severely overloaded
```

**Wait, what about disk I/O?**
```bash
# Load average includes processes waiting for BOTH CPU and I/O
# Check if load is from CPU or I/O:
iostat -x 1 5  # If high %iowait, load is from I/O
```

**Example scenario:**
```
Load average: 12.00 on 4-core system
→ 12 processes waiting, only 4 can run
→ Check: Is CPU saturated? Or is it disk I/O wait?

top shows 0.5% CPU, 95% I/O wait
→ Answer: Load is from disk bottleneck, not CPU!
```
</details>

<details>
<summary><strong>Q5: How do you find which process is causing high CPU?</strong></summary>

**Answer:**

```bash
# Method 1: top (interactive)
top
# Press P to sort by CPU
# Note the PID and command name

# Method 2: One-liner for scripts
ps aux --sort=-%cpu | head -5

# Method 3: Using ps with pidtree (find parent)
pstree -p $(pgrep -f high_cpu_process)

# Method 4: Thread-level analysis
ps -eLf | grep postgres | wc -l  # Count threads
top -H -p $(pgrep -d',' postgres)  # Per-thread CPU

# Method 5: strace (why is it using CPU?)
strace -c -p <PID>  # Count system calls
strace -p <PID>     # Trace in real-time (noisy!)

# Method 6: perf (advanced profiling)
perf top -p <PID>  # Show where CPU time is spent
```
</details>

---

## Command: `pstree`

**Question:** Process has 50 threads. What's the hierarchy?

```bash
$ pstree -p 3421
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: pstree -p 3421 (Process tree for PID 3421)                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│ java(3421)─┬─java(3422)                                                    │
│            ├─java(3423)                                                    │
│            ├─java(3424)                                                    │
│            ├─java(3425)                                                    │
│            ├─java(3426)                                                    │
│            ├─java(3427)                                                    │
│            ├─java(3428)                                                    │
│            ├─java(3429)                                                    │
│            ├─java(3430)                                                    │
│            ├─java(3431)                                                    │
│            ├─java(3432)                                                    │
│            ├─java(3433)                                                    │
│            ├─java(3434)                                                    │
│            ├─java(3435)                                                    │
│            └─java(3436)                                                    │
│                 │                                                          │
│                 └── 16 threads total (main + 15 workers)                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q6: What's the difference between a process and a thread?</strong></summary>

**Answer:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         PROCESS vs THREAD                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  PROCESS                          THREAD                                   │
│  ────────                         ──────                                   │
│  • Independent execution unit     • Sub-unit within process                │
│  • Separate memory space          • Shares process memory                  │
│  • PID (Process ID)               • TID (Thread ID, just a number)         │
│  • Heavy to create                • Light to create                        │
│  • IPC for communication          • Direct memory sharing                  │
│                                                                             │
│  MEMORY VIEW:                                                              │
│                                                                             │
│  ┌─────────────────┐              ┌─────────────────┐                      │
│  │ Process A       │              │ Process A       │                      │
│  │ ┌───────────┐   │              │ ┌───────────┐   │                      │
│  │ │ Stack A1  │   │              │ │ Stack     │   │                      │
│  │ ├───────────┤   │              │ │ (shared!) │   │                      │
│  │ │ Heap A    │   │              │ └───────────┘   │                      │
│  │ ├───────────┤   │              │ ┌───────────┐   │                      │
│  │ │ Code A    │   │              │ │ Heap      │   │                      │
│  │ └───────────┘   │              │ │ (shared!) │   │                      │
│  └─────────────────┘              │ └───────────┘   │                      │
│                                    └─────────────────┘                      │
│                                    Thread 1 Thread 2 Thread 3              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Why this matters:**
```bash
# PID 3421 has 16 "java" processes - actually 1 process with 15 threads
# ps shows them as separate lines but they share memory!

# View threads with ps
ps -eLf | grep java | head -20
# UID        PID  PPID   LWP  NLWP  CMD
# postgres  3421  1234  3421    16  java (main thread)
# postgres  3422  3421  3422     1  java (worker thread)
# postgres  3423  3421  3423     1  java (worker thread)
# ...
#                 │                      │
#                 │                      └── NLWP = Number of Light-Weight Processes
#                 └── PPID = Parent PID (3421's parent)
```
</details>

---

# 2. MEMORY & CPU MONITORING

## Command: `free -h`

**Question:** Is the server running out of memory?

```bash
$ free -h
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: free -h (Human-readable memory stats)                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│               total        used        free      shared    buff/cache   │
│               │           │           │           │            │         │
│ Mem:         32Gi        24Gi       4.8Gi       256Mi       3.2Gi    │
│               │           │           │                                    │
│               │           │           └── Available for applications      │
│               │           │                                                        │
│               │           └── Actually in use (not cache!)                  │
│               └── Total physical RAM (32 GB)                                 │
│                                                                           │
│ Swap:        8Gi         0Bi         8Gi                                   │
│               │           │           │                                      │
│               │           │           └── Free swap (GOOD!)                 │
│               │           └── Used swap (0 = GOOD!)                        │
│               └── Total swap space                                          │
│                                                                           │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Detailed Memory Analysis:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ MEMORY CATEGORIES EXPLAINED                                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Memory Type         Description              Can be reclaimed?            │
│  ───────────         ────────────             ────────────────────          │
│  used                Active application       No (actually needed)          │
│                      memory                                                   │
│  free                Completely unused        Yes (obviously)               │
│  shared              Shared memory (tmpfs)    Partially                     │
│  buff/cache          Disk cache, buffers      Yes (Linux will reclaim)      │
│  available           free + buff/cache        This is what matters!         │
│                                                                             │
│  ⚠️  KEY INSIGHT:                                                          │
│  "used" 24GB does NOT mean problem!                                        │
│  "available" 4.8 + 3.2 = 8GB can be used by apps immediately               │
│  buff/cache is NOT memory leak - it's performance optimization!             │
│                                                                             │
│  WARNING SIGNS:                                                             │
│  - available < 10% of total                                                 │
│  - swap used > 0 AND increasing                                             │
│  - used growing continuously with no stabilization                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q7: What's the difference between buffer and cache?</strong></summary>

**Answer:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          BUFFER vs CACHE                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  BUFFER                          CACHE                                      │
│  ───────                         ─────                                      │
│  Temporary storage               Temporary storage                          │
│  FOR WRITING to disk             FOR READING from disk                      │
│                                                                             │
│  Example: Write 1MB to file    Example: Read 1MB from file                 │
│  ┌─────────┐                    ┌─────────┐                                 │
│  │ App     │──► Buffer ──► Disk │ Disk    │──► Cache ──► App                │
│  └─────────┘      (queued)      └─────────┘     (fast)                      │
│                                                                             │
│  Purpose: Group small writes   Purpose: Avoid re-reading                    │
│           for efficiency             from slow disk                         │
│                                                                             │
│  View in /proc/meminfo:                                                    │
│ Buffers:       245678 kB    → Raw block device metadata                     │
│ Cached:       1234567 kB    → Filesystem page cache                         │
│                                                                             │
│  Combined in 'free' output as "buff/cache"                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

```bash
# Detailed memory info
cat /proc/meminfo | head -30

# MemTotal:       33554432 kB    → Total RAM
# MemFree:         5023421 kB    → Completely free
# MemAvailable:    8234567 kB    → Available for apps (free + reclaimable)
# Buffers:           234567 kB    → Block device buffers
# Cached:          1234567 kB    → Page cache
# SwapCached:         12345 kB    → Swap in RAM (was swapped out, now in RAM again)
# Active:          15678901 kB    → Recently used
# Inactive:         9876543 kB    → Not recently used
# ...
```
</details>

<details>
<summary><strong>Q8: How do you check if system is swapping? And why is swapping bad?</strong></summary>

**Answer:**

```bash
# Check swap status
free -h
# If "Swap: used" > 0, system is swapping

# Monitor swap activity
vmstat 1
# Output:
# procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
#  r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
#  2  0   1234  512345  23456 1234567    0    0    12    34   567  890 12  5 80  3  0
#                                         │    │                            
#                                         │    └── so = swap out (to disk)  
#                                         └── si = swap in (from disk)    

# Watch swap activity live
watch -n 1 'cat /proc/vmstat | grep -E "pswpin|pswpout"'

# Why is swapping bad?
# ┌─────────────────────────────────────────────────────────────────────────────┐
# │ SWAPPING = System running out of RAM!                                       │
# ├─────────────────────────────────────────────────────────────────────────────┤
# │                                                                             │
# │  RAM ◄─────────────────────► DISK (SWAP)                                   │
# │   │                              │                                          │
# │   │ 1ns access                   │ 10ms access (10000x slower!)            │
# │   │                              │                                          │
# │   ▼                              ▼                                          │
# │ Fast memory                   Slow memory                                   │
# │                                                                             │
# │ When app needs memory that's swapped out:                                  │
# │ → System must read from disk (SLOW!)                                       │
# │ → All processes slow down                                                   │
# │ → If all RAM + all swap full = OOM Killer activates!                       │
# │                                                                             │
# └─────────────────────────────────────────────────────────────────────────────┘

# Check for OOM events
dmesg | grep -i "out of memory"
journalctl -k | grep -i "out of memory"
grep -i "killed process" /var/log/syslog
```
</details>

---

## Command: `uptime`

**Question:** How long has the server been running and what's the load?

```bash
$ uptime
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: uptime                                                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  11:30:45 up 45 days,  3:22,  3 users,  load average: 8.47, 7.21, 6.89     │
│  │        │          │          │          │         │      │      │        │
│  time     │          │          │          │         │      │      │        │
│           │          │          │          │         │      │      │15min avg│
│           │          │          │          │         │      │5min avg│        │
│           │          │          │          │1min avg │         │        │
│           │          │          │# users logged in │        │        │
│           │          │uptime in days             │        │        │
│           │runlevel/target │        │        │
│           │system boot time │        │        │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q9: What does "3 users" mean in uptime output?</strong></summary>

**Answer:**

```bash
# Count logged-in users
who
# Output:
# devuser  pts/0    2024-01-15 09:30 (192.168.1.100)
# admin    pts/1    2024-01-15 10:15 (192.168.1.101)
# deploy   pts/2    2024-01-15 11:00 (localhost)

# "3 users" includes:
# - SSH connections (devuser, admin)
# - Local terminal sessions
# - Background processes with pseudo-terminals

# Check current runlevel
who -r
# Output: run-level 3  2024-01-01 08:00

# System boot time
who -b
# Output: system boot  2024-01-01 08:00
```

**Why this matters for troubleshooting:**
- Multiple SSH sessions = check for unauthorized access
- User count sudden increase = possible script/service issue
- Long uptime = hasn't been rebooted (check for pending updates)
</details>

---

# 3. DISK & STORAGE COMMANDS

## Command: `df -h`

**Question:** Find out which disk is nearly full.

```bash
$ df -h
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: df -h (Disk usage in human-readable format)                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│ Filesystem      Size  Used Avail Use% Mounted on                          │
│ ─────────────────────────────────────────────────────────────────────────  │
│ /dev/sda1       100G   95G   5G  95% /                                     │
│ /dev/sda2       500G  150G 350G  30% /data                                 │
│ /dev/sdb1       200G  180G   20G  80% /backup                              │
│ /dev/mapper/vg- │                                               │         │
│ local-lv        50G    48G    2G  96% /var/log                             │
│ tmpfs            16G     0   16G   0% /dev/shm                             │
│ tmpfs           7.8G   256M  7.5G   3% /run                                │
│ /dev/sda1       997M   256K  996M   1% /boot/efi                           │
│ tmpfs           3.2G     0   3.2G   0% /run/user/1000                      │
│                                                                             │
│ ⚠️  CRITICAL DISKS (Use% > 80%):                                           │
│ /dev/sda1    95%  → / (root) - CRITICAL! System may fail!                  │
│ /dev/mapper  96%  → /var/log - CRITICAL! Logs may fail!                    │
│ /dev/sdb1    80%  → /backup - WARNING, plan cleanup                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q10: What's the difference between Filesystem and Mounted on?</strong></summary>

**Answer:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ FILESYSTEM vs MOUNTED ON                                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Filesystem      = The actual disk/partition (physical or logical)         │
│  Mounted on      = Where you access it in the directory tree               │
│                                                                             │
│  Example:                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Physical Disk                                                         │   │
│  │  ┌─────────────────┐                                                 │   │
│  │  │ /dev/sda1       │────┐                                            │   │
│  │  │ (100GB partition)   │                                            │   │
│  │  └─────────────────┘    │                                            │   │
│  └─────────────────────────┼────────────────────────────────────────────┘   │
│                            │                                               │
│                            ▼                                               │
│                      Mounted at /                                          │
│                      (Root filesystem)                                     │
│                            │                                               │
│                            ▼                                               │
│                      Contains: /home, /var, /etc, /tmp, etc.               │
│                                                                             │
│  Mount = "Make this disk available at this path"                          │
│  Example: mount /dev/sdb1 /backup                                         │
│           = Make /dev/sdb1 accessible at /backup                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

```bash
# Show all mounts with types
mount | column -t

# Show UUIDs (better than /dev/sdX for scripts)
blkid

# Check mount options
mount | grep /var/log
# /dev/mapper/vg-local-lv on /var/log type xfs (rw,relatime,attr2,inode64)
```
</details>

<details>
<summary><strong>Q11: A disk shows 95% used but you deleted files. Why is it still full?</strong></summary>

**Answer:**

**This is a classic Linux gotcha! Deleted files still exist if process holds them open.**

```bash
# Step 1: Find processes holding deleted files
lsof +L1
# Output:
# COMMAND    PID  USER   FD   TYPE  DEVICE  SIZE/OFF  NLINK  NODE  NAME
# postgres   4521 postgres  9r   REG   252,1   10G         0  12345 /data/log.1 (deleted)
# java       3421   apps  8w   REG   252,1    5G         0  12346 /var/log/app.log (deleted)
#                         ▲                                                     │
#                         └── (deleted) = File deleted but still open!          │
#                                                                                │
# Problem: 15GB of "deleted" files still consuming disk space!                  │
#                                                                                │
# Solution: Restart the process OR kill it
kill -HUP 4521  # Send SIGHUP to restart postgres (closes log files)
# OR
kill -9 4521    # Force kill (may lose data!)
```

**Full diagnosis workflow:**

```bash
# 1. Check disk usage by directory
du -sh /*
du -sh /var/*

# 2. Find largest files
find / -type f -size +100M -exec ls -lh {} \; 2>/dev/null

# 3. Find deleted but open files
lsof +L1

# 4. Check for reserved space (5% by default for root)
tune2fs -l /dev/sda1 | grep -E "Reserved|Block size"
# Reserved block count: 5% reserved for root
# This 5% doesn't show in df but can be significant on large drives!
```
</details>

---

## Command: `du -sh`

**Question:** What's taking up all the space in /var?

```bash
$ du -sh /var/*
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: du -sh /var/* (Size of each directory in /var)                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  48G     /var/log          ← ⚠️  HUGE! Check for log explosion             │
│  15G     /var/lib          ← Database files, containers                    │
│   4G     /var/cache        ← Package cache, can be cleared                  │
│   2G     /var/spool        ← Mail, print queues                            │
│   1G     /var/tmp          ← Temporary files                               │
│ 256M     /var/empty        ← System directories                            │
│ 128M     /var/opt          ← Optional packages                             │
│   0      /var/run          ← Runtime info (tmpfs, cleaned on boot)          │
│   0      /var/lock         ← Lock files                                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q12: How do you find the largest files in a directory?</strong></summary>

**Answer:**

```bash
# Method 1: du with sort (directory sizes)
du -ah /var | sort -rh | head -20
# Output:
# 48G     /var/log
# 30G     /var/log/nginx
# 15G     /var/log/nginx/access.log
# 10G     /var/log/nginx/error.log

# Method 2: find for files only (not directories)
find /var -type f -exec du -h {} \; | sort -rh | head -20
# Output:
# 15G     /var/log/nginx/access.log
# 10G     /var/log/nginx/error.log
#  5G     /var/lib/postgresql/data/base/16384
#  3G     /var/lib/docker/overlay2/xxxx/diff/data.db

# Method 3: Find files larger than 1GB
find / -type f -size +1G -exec ls -lh {} \; 2>/dev/null

# Method 4: ncdu (interactive, must install)
ncdu /var
# Shows:
# ┌─────────────────────────────────────────────────────────────────────┐
# │   48.0 GiB [/var]                                                   │
# │   30.0 GiB [log/nginx]                                              │
# │   15.0 GiB [log/nginx/access.log]                                   │
# │   10.0 GiB [log/nginx/error.log]                                    │
# │   15.0 GiB [lib/postgresql]                                         │
# └─────────────────────────────────────────────────────────────────────┘
```
</details>

---

## Command: `lsblk` (Block devices)

```bash
$ lsblk
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: lsblk (List block devices - disks and their partitions)            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT                         │
│  ─────────────────────────────────────────────────────────────────────────  │
│  sda           8:0    0  100G  0 disk                                     │
│  ├─sda1        8:1    0   99G  0 part /   ← Root partition (99GB)        │
│  └─sda2        8:2    0    1G  0 part [SWAP] ← Swap partition (1GB)      │
│                                                                             │
│  sdb           8:16   0  500G  0 disk                                     │
│  ├─sdb1        8:17   0  250G  0 part /data      ← Data partition        │
│  └─sdb2        8:18   0  250G  0 part /backup     ← Backup partition     │
│                                                                             │
│  sdc           8:32   0   10G  0 disk                                     │
│  └─sdc1        8:33   0   10G  0 part                                    │
│                                     ↑                                      │
│                           Not mounted! Available for use.                  │
│                                                                             │
│  sr0          11:0    1  1024M  0 rom  ← CD/DVD drive (empty)             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q13: What's the difference between disk and partition?</strong></summary>

**Answer:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DISK vs PARTITION                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  PHYSICAL DISK (sda)                                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ 100 GB Hard Drive                                                    │   │
│  │                                                                      │   │
│  │  ┌─────────────┐   ┌─────────────┐                                  │   │
│  │  │  Partition  │   │  Partition  │                                  │   │
│  │  │    sda1     │   │    sda2     │                                  │   │
│  │  │   99 GB     │   │    1 GB     │                                  │   │
│  │  │   /         │   │   [SWAP]    │                                  │   │
│  │  └─────────────┘   └─────────────┘                                  │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                           │                                                 │
│                           ▼                                                 │
│              Partition = Logical division of disk                          │
│              Each partition can have different filesystem                  │
│              Each partition mounted at different path                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

```bash
# Show detailed partition info
fdisk -l /dev/sda

# Output:
# Disk /dev/sda: 100 GiB, 107374182400 bytes, 209715200 sectors
# Units: sectors of 1 * 512 = 512 bytes
# Sector size (logical/physical): 512 bytes / 512 bytes
# I/O size (minimum/optimal): 512 bytes / 512 bytes
# 
# Device     Boot   Start      End  Sectors  Size Id Type
# /dev/sda1         2048  204799487  204797440   99G  83 Linux
# /dev/sda2   204799488  209715199    4915712    1G  82 Linux swap
```
</details>

---

# 4. NETWORK TROUBLESHOOTING

## Command: `netstat -tlnp` or `ss -tlnp`

**Question:** Find what process is listening on port 8080.

```bash
$ ss -tlnp | grep :8080
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: ss -tlnp | grep :8080                                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  State    Recv-Q  Send-Q   Local Address:Port   Peer Address:Port   Process│
│  ─────────────────────────────────────────────────────────────────────────  │
│  LISTEN   0       128      0.0.0.0:8080           0.0.0.0:*         users:(("node",pid=4521,fd=18))│
│           │       │            │                      │           │                                  │
│           │       │            │                      │           │                                  │
│  LISTEN ◄──┘       │            │                      │           │                                  │
│  (waiting for      │            │                      │           │                                  │
│   connections)     │            │                      │           │                                  │
│                    │            │                      │           │                                  │
│            Queue size           │                      │           │                                  │
│            (backlog)            │                      │           │                                  │
│                                 │                      │           │                                  │
│              0.0.0.0:8080 ◄─────┘                      │           │                                  │
│              │          │                              │           │                                  │
│              │          └── Port 8080                  │           │                                  │
│              └── 0.0.0.0 = All IPv4 interfaces         │           │                                  │
│                          (not 127.0.0.1!)              │           │                                  │
│                                                        │           │                                  │
│                              0.0.0.0:* ◄───────────────┘           │                                  │
│                              (any remote IP)                        │                                  │
│                                                                              │
│                           Process info:                                     │
│                           "node" process with PID 4521                     │
│                           Using file descriptor 18                         │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q14: What does "0.0.0.0:8080" vs "127.0.0.1:8080" mean?</strong></summary>

**Answer:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     BINDING ADDRESS EXPLAINED                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  0.0.0.0:8080  (All interfaces)                                            │
│  ┌───────────────────────────────────────────────────────────────────┐    │
│  │  Internet ──► Firewall ──► Your Server                            │    │
│  │                                 │                                  │    │
│  │                            eth0 (public IP)                       │    │
│  │                            eth1 (private)                         │    │
│  │                            lo (127.0.0.1)                         │    │
│  │                                 │                                  │    │
│  │                            ALL of them ◄─────────────────────────│    │
│  │                            Service listens on ALL                 │    │
│  └───────────────────────────────────────────────────────────────────┘    │
│  Result: Accessible from anywhere (if firewall allows)!                   │
│                                                                             │
│  127.0.0.1:8080  (Localhost only)                                          │
│  ┌───────────────────────────────────────────────────────────────────┐    │
│  │  Internet ──► Your Server                                         │    │
│  │                      │                                            │    │
│  │                      lo (127.0.0.1) ◄─────────────────────────────│    │
│  │                      │                                            │    │
│  │                      ONLY this interface!                         │    │
│  │                      (Other processes on same server can reach)   │    │
│  └───────────────────────────────────────────────────────────────────┘    │
│  Result: Only accessible from THIS server, not from outside!              │
│                                                                             │
│  ::1:8080  (IPv6 localhost)                                                │
│  Result: IPv6 version of localhost                                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Practical examples:**

```bash
# Check all listening ports
ss -tlnp
# Output shows: 0.0.0.0:22 (SSH - accessible from network)
#              127.0.0.1:6379 (Redis - local only)
#              0.0.0.0:3306 (MySQL - network accessible!)
#              127.0.0.1:3306 (MySQL - local only)

# If you see 0.0.0.0:3306 and you don't want external access:
# 1. Check firewall: iptables -L -n | grep 3306
# 2. Or bind MySQL to 127.0.0.1 in my.cnf
# 3. Or add firewall rule to block port 3306
```
</details>

<details>
<summary><strong>Q15: netstat vs ss - which should you use?</strong></summary>

**Answer:**

| Aspect | netstat | ss |
|--------|---------|-----|
| Speed | Slower (reads /proc) | Faster (netlink sockets) |
| Output | More verbose | More compact |
| DNS resolution | By default (slow!) | By default |
| Options | Classic, familiar | Modern, powerful |
| Availability | Deprecated in some distros | Standard |

```bash
# Use ss (modern)
ss -tlnp                    # Listening TCP with process info
ss -tlnp sport = :80        # Filter by port
ss -tnp                     # All TCP connections
ss -unp                     # All UDP connections
ss -t state established     # Only established connections

# Use netstat (if ss not available)
netstat -tlnp               # Same information
netstat -r                  # Routing table
netstat -i                  # Interface statistics
netstat -s                  # Protocol statistics

# Tip: Use -n to skip DNS resolution (faster!)
ss -tnlp   # Fast, no DNS
ss -tlp    # Slow, with DNS (may show hostnames)
```
</details>

---

## Command: `ping`

```bash
$ ping -c 4 google.com
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: ping -c 4 google.com                                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  PING google.com (142.250.185.78) 56(84) bytes of data.                    │
│  │                                  │                                       │
│  │                                  └── Packet size: 56 bytes data +        │
│  │                                      28 bytes ICMP header = 84 total     │
│  │                                                                  │
│  ├──► 64 bytes from 142.250.185.78: icmp_seq=1 ttl=117 time=12.3 ms        │
│  ├──► 64 bytes from 142.250.185.78: icmp_seq=2 ttl=117 time=11.8 ms        │
│  ├──► 64 bytes from 142.250.185.78: icmp_seq=3 ttl=117 time=12.1 ms        │
│  └──► 64 bytes from 142.250.185.78: icmp_seq=4 ttl=117 time=11.9 ms        │
│           │              │        │                                        │
│           │              │        └── RTT (Round Trip Time)                │
│           │              │            12ms = very fast!                    │
│           │              └── TTL (Time To Live)                           │
│           │                  117 hops remaining (max 64 on Linux)          │
│           └── Packet size received (64 bytes)                              │
│                                                                             │
│  --- google.com ping statistics ---                                        │
│  4 packets transmitted, 4 received, 0% packet loss, time 3005ms           │
│  │                        │           │                                   │
│  │                        │           └── 0% loss = PERFECT!              │
│  │                        └── All 4 packets returned                      │
│  └── Total time: 3.005 seconds (3 seconds)                                │
│                                                                             │
│  rtt min/avg/max/mdev = 11.8/12.0/12.3/0.2 ms                             │
│             │     │     │     │                                           │
│             │     │     │     └── Standard deviation (0.2ms = consistent) │
│             │     │     └── Maximum RTT                                     │
│             │     └── Average RTT                                          │
│             └── Minimum RTT                                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q16: What does TTL=117 mean? Why does it start at 64 or 128?</strong></summary>

**Answer:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         TTL EXPLAINED                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  TTL = Time To Live (actually "hop count limit")                          │
│                                                                             │
│  Purpose: Prevent packets from circulating forever if routing breaks      │
│                                                                             │
│  How it works:                                                             │
│  ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐         │
│  │ Your PC  │────►│ Router 1 │────►│ Router 2 │────►│ Google   │         │
│  │ TTL=64   │     │ TTL=63   │     │ TTL=62   │     │ TTL=61   │         │
│  └──────────┘     └──────────┘     └──────────┘     └──────────┘         │
│       │                │                │                │                │
│       │                │                │                │                │
│       ▼                ▼                ▼                ▼                │
│    Starts at       Decrements       Decrements       Decrements          │
│    64 or 128       on each hop      on each hop      on each hop         │
│                                                                             │
│  TTL Values by OS:                                                         │
│  ┌─────────────────┬──────────┐                                            │
│  │ OS              │ Default  │                                            │
│  │                 │ TTL      │                                            │
│  ├─────────────────┼──────────┤                                            │
│  │ Linux           │ 64       │                                            │
│  │ Windows         │ 128      │                                            │
│  │ macOS           │ 64       │                                            │
│  │ Some network    │ 255      │                                            │
│  │ devices         │          │                                            │
│  └─────────────────┴──────────┘                                            │
│                                                                             │
│  In output: TTL=117 from google.com                                        │
│  Google server started with TTL=128, passed through 11 routers (128-117=11)│
│                                                                             │
│  If TTL reaches 0: Router sends "Time Exceeded" back, packet is dropped   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

```bash
# Use traceroute to see each hop
traceroute google.com
# or
tracert google.com  # Windows

# Output shows each router and its TTL
#  1  192.168.1.1       1.2 ms   1.0 ms   0.9 ms   (your router)
#  2  10.0.0.1          5.3 ms   5.1 ms   5.2 ms   (ISP)
#  3  72.14.215.85      12.1 ms  12.0 ms  12.2 ms  (Google edge)
# etc...
```
</details>

---

## Command: `traceroute`

```bash
$ traceroute google.com
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: traceroute google.com (Trace the path packets take)                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  traceroute to google.com (142.250.185.78), 30 hops max, 60 byte packets   │
│                                                                             │
│  1  192.168.1.1        1.234 ms   1.102 ms   0.989 ms   (Home Router)      │
│  2  10.0.0.1           5.432 ms   5.321 ms   5.445 ms   (ISP Gateway)      │
│  3  72.14.215.1        8.765 ms   8.654 ms   8.789 ms   (ISP Core)         │
│  4  *                   *          *          *        (Timeout - normal)  │
│  5  108.170.252.129   12.345 ms  12.234 ms  12.456 ms   (Google Edge)      │
│  6  142.250.185.78    11.987 ms  12.001 ms  11.876 ms   (google.com)       │
│                                                                             │
│  Explanation:                                                              │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │ Line 1: Your router (default gateway) - fast, local network            ││
│  │ Line 2-3: ISP network - moderate latency                                ││
│  │ Line 4: * * * - Router not responding to ICMP (common, blocked)        ││
│  │ Line 5-6: Google network - final destination                            ││
│  └─────────────────────────────────────────────────────────────────────────┘│
│                                                                             │
│  Times:                                                                    │
│  - 3 measurements per hop (packet 1, 2, 3 timing)                          │
│  - ms = milliseconds                                                       │
│  - * = timeout (no response)                                               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q17: Why does traceroute show * * * for some hops?</strong></summary>

**Answer:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TRACEROUTE TIMEOUTS                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Reasons for "* * *":                                                      │
│                                                                             │
│  1. Router doesn't respond to ICMP (most common!)                         │
│     - Security policy blocks ICMP                                          │
│     - Firewall filtering                                                    │
│     - Router prioritizing traffic over probes                              │
│                                                                             │
│  2. Packet lost in transit                                                  │
│     - Network congestion                                                    │
│     - Hardware issue                                                        │
│                                                                             │
│  3. Firewall dropping TTL-exceeded messages                                │
│     - Common in enterprise environments                                     │
│                                                                             │
│  4. Asymmetric routing                                                      │
│     - Response takes different path (sometimes blocked)                    │
│                                                                             │
│  What to do?                                                               │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │ - Don't panic! * * * doesn't always mean problem                       ││
│  │ - Try with TCP instead of ICMP (some routers block ICMP):              ││
│  │                                                                     ││
│  │   traceroute -T google.com    # Linux                                 ││
│  │   tracert -P 6 google.com    # Windows (TCP variant)                  ││
│  │                                                                     ││
│  │ - Check if you can reach the final destination despite timeout        ││
│  │   ping google.com                                                    ││
│  │                                                                     ││
│  │ - If final destination reachable but some hops show *, usually OK     ││
│  └─────────────────────────────────────────────────────────────────────────┘│
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# 5. USER & PERMISSIONS

## Command: `ls -la`

```bash
$ ls -la /var/www/html/
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: ls -la /var/www/html/                                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  total 48                                                                  │
│  drwxr-xr-x  2 www-data www-data 4096 Jan 15 10:30 index.html               │
│  -rw-r--r--  1 root        root     1234 Jan 15 09:15 style.css            │
│  -rw-rw-rw-  1 deploy     deploy    5678 Jan 15 10:00 app.js              │
│  -rwxr-xr-x  1 www-data   www-data  4096 Jan 15 10:30 upload.php          │
│  lrwxrwxrwx  1 root       root       18 Jan 15 10:30 link -> /data/shared  │
│  -rw-r--r--  1 root       root     8192 Jan 14 12:00 .hidden.txt          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Breakdown of each field:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ PERMISSION STRING EXPLAINED                                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  drwxr-xr-x                                                                           │
│  ││││││││ │                                                                      │
│  │││││││││ └── Others permissions (r-x = read+execute, no write)              │
│  ││││││││─── Group permissions (r-x = read+execute, no write)                │
│  │││││││──── User permissions (rwx = read+write+execute)                     │
│  ││││││────── Special permissions (. = SELinux context, + = ACL)             │
│  │││││──────── File type (d = directory, - = regular file)                   │
│  ││││────────── Execute permission                                           │
│  │││──────────── Write permission                                            │
│  ││────────────── Read permission                                            │
│  │──────────────── File type indicator:                                      │
│                      - = regular file                                        │
│                      d = directory                                           │
│                      l = symbolic link                                       │
│                      c = character device                                    │
│                      b = block device                                        │
│                      p = named pipe                                          │
│                      s = socket                                              │
│                                                                             │
│  Example: -rw-rw-r--                                                        │
│  - (regular file)                                                           │
│  rw- (owner: read+write)                                                    │
│  rw- (group: read+write)                                                    │
│  r-- (others: read only)                                                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q18: What does rwx mean? How do you calculate permissions in numbers?</strong></summary>

**Answer:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PERMISSION BINARY/STRING/NUMBER                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Permission    Binary    Octal    Description                              │
│  ──────────    ──────    ─────    ────────────                              │
│  rwx           111       7         Read + Write + Execute                   │
│  rw-           110       6         Read + Write                             │
│  r-x           101       5         Read + Execute                           │
│  r--           100       4         Read only                                │
│  -wx           011       3         Write + Execute                          │
│  -w-           010       2         Write only                               │
│  --x           001       1         Execute only                             │
│  ---           000       0         No permissions                           │
│                                                                             │
│  Common Permission Combinations:                                            │
│  ┌───────────────────┬────────────┬───────────────────────────────────┐    │
│  │ Permission        │ Number     │ Use Case                          │    │
│  ├───────────────────┼────────────┼───────────────────────────────────┤    │
│  │ rwx------         │ 700        │ Private file (owner only)         │    │
│  │ rwxr-xr-x         │ 755        │ Executables, scripts              │    │
│  │ rw-r--r--         │ 644        │ Regular files (owner rw, others r)│    │
│  │ rw-rw----         │ 660        │ Group-shared files                │    │
│  │ rw-rw-rw-         │ 666        │ World-writable (⚠️  avoid!)       │    │
│  │ rwxrwxrwx         │ 777        │ World-executable (⚠️  never!)     │    │
│  └───────────────────┴────────────┴───────────────────────────────────┘    │
│                                                                             │
│  Calculation: rwxr-xr-x                                                     │
│  User:  rwx = 4+2+1 = 7                                                     │
│  Group: r-x = 4+0+1 = 5                                                     │
│  Other: r-x = 4+0+1 = 5                                                     │
│  Total: 755                                                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

```bash
# Change permissions
chmod 755 file.txt        # rwxr-xr-x
chmod 644 file.txt        # rw-r--r--
chmod 700 secret.txt      # rwx------
chmod +x script.sh        # Add execute permission
chmod -x script.sh        # Remove execute permission

# Change owner
chown user:group file.txt
chown -R user:group /path  # Recursive
```
</details>

<details>
<summary><strong>Q19: What's the difference between chmod +x and chmod 755?</strong></summary>

**Answer:**

```bash
# Current permissions: rw-r--r-- (644)
ls -la file.txt

# Using +x (adds execute only where it makes sense)
chmod +x file.txt
# Result: rwxr-xr-x (755) - adds execute to ALL
# But this is NOT the same as 755!

# If file was: rw-rw-r-- (664)
chmod +x file.txt
# Result: rwxrwxr-x (775) - different from 755!

# Using explicit number
chmod 755 file.txt
# Result: rwxr-xr-x (exactly 755, regardless of current state)

# Summary:
# chmod +x = "add execute" to existing permissions
# chmod 755 = "set to exactly rwxr-xr-x"
```
</details>

---

## Command: `id`

```bash
$ id
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: id (Show current user info)                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  uid=1000(devuser) gid=1000(devgroup) groups=1000(devgroup),4(adm),27(sudo),1001(docker)│
│  │         │           │          │        │     │     │      │      │      │
│  │         │           │          │        │     │     │      │      └── docker group │
│  │         │           │          │        │     │     │      └── Additional group │
│  │         │           │          │        │     │     └── Secondary group       │
│  │         │           │          │        │     └── sudo group (admin!)        │
│  │         │           │          │        └── adm group (log access)          │
│  │         │           │          └── Primary group (same as username)       │
│  │         │           └── Group ID (GID) - 1000                             │
│  │         └── Username - devuser                                           │
│  └── User ID (UID) - 1000                                                   │
│                                                                             │
│  Meaning: devuser can:                                                     │
│  - Use sudo (because of sudo group)                                        │
│  - Access logs (because of adm group)                                      │
│  - Manage Docker (because of docker group)                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q20: What's the difference between uid and gid? What are groups for?</strong></summary>

**Answer:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     USER AND GROUP CONCEPTS                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  UID (User ID) = Unique number identifying the user                        │
│  GID (Group ID) = Unique number identifying the primary group              │
│                                                                             │
│  Why both?                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │ One user can belong to MULTIPLE groups                                 ││
│  │ User: devuser                                                          ││
│  │ Groups: devgroup (primary), sudo, docker, www-data                     ││
│  │                                                                     ││
│  │ Primary group (GID=1000)                                             ││
│  │ ├─ Used when creating files (files owned by this group by default)    ││
│  │ └─ Every user MUST have one primary group                             ││
│  │                                                                     ││
│  │ Secondary groups (additional)                                        ││
│  │ ├─ sudo group = can run commands as superuser                        ││
│  │ ├─ docker group = can manage Docker without root                      ││
│  │ └─ www-data group = can access web server files                       ││
│  └─────────────────────────────────────────────────────────────────────────┘│
│                                                                             │
│  Practical example:                                                        │
│                                                                             │
│  File: -rw-rw---- 1 www-data www-data /var/www/data.txt                    │
│                                                                             │
│  User devuser wants to access this file:                                   │
│  - devuser's UID = 1000, GIDs = [1000, 27, 1001]                           │
│  - File is owned by www-data (GID = 33)                                    │
│  - Result: ACCESS DENIED (devuser not in www-data group!)                  │
│                                                                             │
│  Solution: Add devuser to www-data group                                   │
│  usermod -aG www-data devuser                                              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

```bash
# Check specific user
id username

# Check groups of running process
ps aux | grep nginx
# nginx    1234  0.0  0.1  34567  8900  ?   Ss   08:00   0:00 nginx: master process nginx -g daemon off;

# Find nginx user's groups
id nginx
# uid=33(www-data) gid=33(www-data) groups=33(www-data)

# Check which groups a file belongs to
ls -la /var/www/data.txt
# -rw-rw---- 1 www-data www-data ...

# User can only access if in www-data group!
```
</details>

---

# 6. SYSTEM LOGS & JOURNAL

## Command: `journalctl -xe`

```bash
$ journalctl -xe
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: journalctl -xe (Systemd journal with context)                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Jan 15 10:30:45 server01 sshd[4521]: Accepted publickey for devuser from  │
│  192.168.1.100 port 42312 ssh2: RSA SHA256:abc123...                       │
│  │          │      │       │                                               │
│  │          │      │       └── Message (what happened)                     │
│  │          │      └── Service name (sshd)                                 │
│  │          └── Hostname (server01)                                        │
│  └── Timestamp (Jan 15 10:30:45)                                           │
│                                                                             │
│  Jan 15 10:30:46 server01 systemd[1]: Started Session 45 of user devuser.  │
│  Jan 15 10:31:02 server01 nginx[3421]: 192.168.1.101 - GET /api/health     │
│  200 157 "-" "curl/7.68.0"                                                 │
│                                                                             │
│  Jan 15 10:32:15 server01 kernel: [  123.456789] Out of memory: Kill       │
│  process 5678 score 900 or sacrifice child                                 │
│  │          │        │                    │                                │
│  │          │        │                    └── Process to kill (PID 5678)   │
│  │          │        └── Kernel message (not service)                      │
│  │          └── Kernel prefix indicates this is from kernel                │
│  └── Kernel subsystem: OOM Killer activated!                               │
│                                                                             │
│  Jan 15 10:32:15 server01 kernel: [  123.789012] Killed process 5678       │
│  "java" total-vm:4096MB, anon-rss:3584MB, file-rss:0MB                     │
│  │          │        │                     │           │        │          │
│  │          │        │                     │           │        └── File RSS │
│  │          │        │                     │           └── Anonymous RSS │
│  │          │        │                     │               (actual memory) │
│  │          │        │                     └── Virtual memory total       │
│  │          │        └── Process name that was killed                      │
│  │          └── Kernel timestamp                                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q21: What does OOM Killer mean? How do you find what it killed?</strong></summary>

**Answer:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         OOM KILLER EXPLAINED                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  OOM = Out Of Memory                                                        │
│  OOM Killer = Linux kernel process that kills programs when RAM is full    │
│                                                                             │
│  How it works:                                                             │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │ System has 32GB RAM + 8GB swap                                         ││
│  │                                                                      ││
│  │ Apps want: 40GB + 10GB = 50GB                                         ││
│  │ Available: 32GB + 8GB = 40GB                                          ││
│  │                                                                      ││
│  │ Not enough! Kernel must decide:                                       ││
│  │ 1. Kill some process (OOM Killer)  ← Linux choice                     ││
│  │ 2. Swap aggressively (very slow)                                      ││
│  │ 3. Crash entire system                                                ││
│  │                                                                      ││
│  │ OOM Killer evaluates each process:                                    ││
│  │ - Memory usage (higher = more likely to kill)                         ││
│  │ - OOM score (from /proc/PID/oom_score)                               ││
│  │ - User priority (root processes protected)                            ││
│  │ - Running time (newer processes preferred to kill)                    ││
│  └─────────────────────────────────────────────────────────────────────────┘│
```

```bash
# Find OOM events
journalctl -k | grep -i "out of memory"
# OR
dmesg | grep -i "out of memory"

# Example output:
# [12345.678901] Out of memory: Kill process (5678) score 900 or sacrifice child
# [12345.678901] Killed process (5678): java, UID 1000

# Find OOM score of a process (higher = more likely to be killed)
cat /proc/5678/oom_score
# Output: 900

# Adjust OOM score (lower = protect)
echo -1000 > /proc/5678/oom_score_adj
# This would make the process VERY protected from OOM kill

# Find historically killed processes
grep -i "killed process" /var/log/syslog
grep -i "oom" /var/log/messages
```

**Prevention:**

```bash
# 1. Monitor memory usage
watch -n 5 'free -h'

# 2. Set memory limits with cgroups
# In /etc/systemd/system/service.service:
[Service]
MemoryMax=4G
MemorySwapMax=1G

# 3. Use systemd slice for memory limits
systemctl set-property user.slice MemoryMax=4G

# 4. For Docker containers, set memory limits in compose:
# memory: 512m
# mem_limit: 512m
```
</details>

---

## Command: `tail -f /var/log/syslog`

```bash
$ tail -f /var/log/syslog
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: tail -f /var/log/syslog (Live log monitoring)                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Jan 15 10:30:45 server01 nginx: 192.168.1.101 GET /api/health 200 157     │
│  Jan 15 10:30:46 server01 nginx: 192.168.1.101 GET /api/users 200 2345     │
│  Jan 15 10:30:47 server01 nginx: 192.168.1.101 GET /api/users 404 89       │
│  Jan 15 10:30:48 server01 nginx: 192.168.1.101 POST /api/login 401 156     │
│  Jan 15 10:30:49 server01 CRON[5678]: (root) CMD (python /scripts/cleanup) │
│  Jan 15 10:30:50 server01 systemd: Started Daily Cleanup of Temporary Files│
│  Jan 15 10:30:51 server01 sshd: Disconnected from user 192.168.1.102       │
│  Jan 15 10:30:52 server01 nginx: 192.168.1.103 GET /api/health 200 157     │
│                                                                             │
│  ▲ New lines appear here as events happen (follow mode)                    │
│  Press Ctrl+C to exit                                                      │
│                                                                             │
│  Useful variations:                                                        │
│  tail -n 100 /var/log/syslog     # Show last 100 lines                     │
│  tail -f /var/log/syslog | grep ERROR  # Filter live stream                │
│  tail -f /var/log/syslog | grep --line-buffered ERROR  # Grep with buffer  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q22: What's the difference between tail -f and tail -F?</strong></summary>

**Answer:**

```bash
# -f = Follow file by name (works if file rotates)
# -F = Follow file by name, and RETRY if file is removed/missing

# Scenario: Log rotation
# Original: /var/log/app.log (100MB)
# After rotation: /var/log/app.log.1 (old) + new /var/log/app.log (empty)

tail -f /var/log/app.log
# Output: Shows lines from original log
# After rotation: Continues showing from SAME file handle
# ⚠️ PROBLEM: May miss new lines in new file!

tail -F /var/log/app.log
# Output: Shows lines from original log
# After rotation: Detects file deletion, waits for new file with same name
# Retries and follows the NEW /var/log/app.log
# ✅ CORRECT: Will show all new lines

# In practice:
# - Use -f for files that don't rotate
# - Use -F for log files (syslog, nginx, app logs)
```
</details>

---

# 7. PACKAGE MANAGEMENT

## Command: `apt list --upgradable`

```bash
$ apt list --upgradable
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: apt list --upgradable (Available package updates)                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Listing... Done                                                           │
│  python3/jammy-updates,now 3.10.6-1 amd64 [upgradable from: 3.10.4-1]     │
│  nginx/jammy-updates,now 1.18.0-6.1 amd64 [upgradable from: 1.18.0-6.0]   │
│  openssl/jammy-security,now 3.0.2-0ubuntu1.14 amd64                       │
│       [upgradable from: 3.0.2-0ubuntu1.12]                                 │
│  curl/jammy-updates,now 7.81.0-1ubuntu1.15 amd64                          │
│       [upgradable from: 7.81.0-1ubuntu1.14]                                │
│                                                                             │
│  ⚠️  SECURITY UPDATES (check before upgrading!):                          │
│  openssl is marked with -security - MUST UPDATE (CVE vulnerability!)      │
│                                                                             │
│  Analysis:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │ Package        Current     →     Available                             ││
│  │ ────────────────────────────────────────────────────────────────────────││
│  │ python3        3.10.4-1    →     3.10.6-1                              ││
│  │ nginx          1.18.0-6.0  →     1.18.0-6.1  (minor, safe)             ││
│  │ openssl        3.0.2-1.12  →     3.0.2-1.14  (SECURITY!)               ││
│  │ curl           7.81.0-1.14 →     7.81.0-1.15  (minor)                  ││
│  └─────────────────────────────────────────────────────────────────────────┘│
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q23: How do you safely update packages on a production server?</strong></summary>

**Answer:**

```bash
# Step 1: Check what's going to be updated
apt list --upgradable

# Step 2: Review security updates specifically
apt-get --just-print upgrade 2>&1 | grep -i security

# Step 3: For security updates - install immediately!
apt-get update && apt-get install --only-upgrade openssl

# Step 4: For regular updates - test first!
# Option A: Update one package at a time
apt-get install --dry-run nginx    # Preview
apt-get install nginx               # Apply

# Option B: Use unattended-upgrades for security
apt-get install unattended-upgrades
dpkg-reconfigure unattended-upgrades

# Step 5: For critical services - use staging
# 1. Clone production
# 2. Test update on clone
# 3. If works, apply to production

# Best practices:
# 1. Never run 'apt upgrade' without reviewing first
# 2. Always test on staging
# 3. Have rollback plan
# 4. Schedule maintenance window for major updates
# 5. Monitor after update (services, logs, performance)
```
</details>

---

# 8. SERVICE MANAGEMENT

## Command: `systemctl status nginx`

```bash
$ systemctl status nginx
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: systemctl status nginx                                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ● nginx.service - A high performance web server and a reverse proxy server │
│     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)│
│     │             │                                      │              │    │
│     │             │                                      │              └── Auto-start enabled │
│     │             │                                      └── Vendor default (enabled)        │
│     │             └── Loaded in systemd (yes/no + file location)                              │
│     └── Unit file exists (service is registered)                                           │
│                                                                             │
│     Active: active (running) since Wed 2024-01-15 10:30:00 UTC; 2h 30min ago│
│     │          │           │                         │                         │
│     │          │           │                         └── Running for 2h 30min │
│     │          │           └── Started at this timestamp                       │
│     │          └── State: active (running)                                    │
│     │               active (running) = Good!                                  │
│     │               active (exited) = Ran once, not ongoing                   │
│     │               inactive (dead) = Not running                             │
│     │               failed = Error occurred                                   │
│     └── Main PID: 3421 (nginx)                                               │
│              │     │                                                          │
│              │     └── PID of main process                                    │
│              └── Process ID (1 for most services)                             │
│                                                                             │
│     Tasks: 9 (limit: 1234)                                                   │
│     │      │                                                                 │
│     │      └── Max tasks allowed (prevents fork bombs)                       │
│     └── 9 current tasks (worker processes)                                   │
│                                                                             │
│     Memory: 45.2M                                                            │
│     CGroup: /system.slice/nginx.service                                      │
│     └─ /lib/systemd/system/nginx.service                                     │
│        └─ /usr/sbin/nginx -g daemon on; worker_processes auto;              │
│                                                                             │
│  Main PID: 3421 (code=exited, status=0/SUCCESS)                             │
│  │      │      │       │                                                   │
│  │      │      │       └── Exit code (0 = success)                          │
│  │      │      └── Exited (not running as daemon)                           │
│  │      └── Main process (some services have this)                          │
│  └── Worker processes don't show here (see Tasks: 9)                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q24: What does "enabled" mean vs "active (running)"?</strong></summary>

**Answer:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     ENABLED vs ACTIVE                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Enabled  = Will start automatically on BOOT                                │
│  Active   = Currently running RIGHT NOW                                     │
│                                                                             │
│  ┌─────────────────────┬──────────────────────┬────────────────────────┐   │
│  │ Enabled             │ Active                │ What happens           │   │
│  ├─────────────────────┼──────────────────────┼────────────────────────┤   │
│  │ Yes                 │ Yes (running)        │ Normal: starts on boot,│   │
│  │                     │                      │ running now            │   │
│  ├─────────────────────┼──────────────────────┼────────────────────────┤   │
│  │ Yes                 │ No (inactive)        │ Starts on boot, but    │   │
│  │                     │                      │ currently stopped      │   │
│  ├─────────────────────┼──────────────────────┼────────────────────────┤   │
│  │ No                  │ Yes (running)        │ Started manually, won't│   │
│  │                     │                      │ start on boot          │   │
│  ├─────────────────────┼──────────────────────┼────────────────────────┤   │
│  │ No                  │ No (inactive)        │ Not running, won't     │   │
│  │                     │                      │ start on boot          │   │
│  └─────────────────────┴──────────────────────┴────────────────────────┘   │
│                                                                             │
│  Commands:                                                                  │
│  systemctl enable nginx    → Will start on boot                             │
│  systemctl disable nginx   → Won't start on boot                            │
│  systemctl start nginx     → Start NOW                                      │
│  systemctl stop nginx      → Stop NOW                                       │
│  systemctl restart nginx   → Stop then start                                │
│  systemctl reload nginx    → Reload config (no restart)                     │
│                                                                             │
│  Common scenario:                                                           │
│  You edited config, need to reload but not restart:                         │
│  systemctl reload nginx    → Uses less resources, no downtime               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```
</details>

---

## Command: `systemctl list-units --type=service --state=running`

```bash
$ systemctl list-units --type=service --state=running
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: systemctl list-units --type=service --state=running                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   UNIT                          LOAD   ACTIVE   SUB     DESCRIPTION         │
│  ─────────────────────────────────────────────────────────────────────────  │
│   nginx.service                 loaded active running A high performance... │
│   postgresql.service            loaded active running PostgreSQL RDBMS      │
│   redis-server.service          loaded active running Advanced key-value... │
│   docker.service                loaded active running Docker Application... │
│   cron.service                  loaded active running Regular background... │
│   ssh.service                   loaded active running OpenSSH server        │
│   rsyslog.service               loaded active running System Logging Ser... │
│   systemd-logind.service        loaded active running Login Service         │
│   systemd-networkd.service      loaded active running Network Service       │
│   systemd-resolved.service      loaded active running Network Name Resol... │
│   snapd.apparmor.service        loaded active running Load AppArmor prof... │
│   ufw.service                   loaded active running Uncomplicated firewall│
│                                                                             │
│  LOAD   = Unit file successfully parsed?                                    │
│  ACTIVE = Current state (running, exited, failed, inactive)                │
│  SUB    = More detailed state                                               │
│          running = processes are running                                    │
│          exited  = ran once, no persistent process                          │
│          waiting = waiting for something                                    │
│                                                                             │
│  ⚠️  MISSING? Check disabled services:                                      │
│  systemctl list-units --type=service --state=inactive                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q25: How do you check why a service failed to start?</strong></summary>

**Answer:**

```bash
# 1. Check service status
systemctl status nginx
# Shows: failed, or generic failure

# 2. Check detailed logs for this service
journalctl -u nginx -n 50
# OR
journalctl -xe --no-pager --unit=nginx

# 3. Check configuration
nginx -t
# Tests syntax and shows errors

# 4. Check dependencies
systemctl list-dependencies nginx
# Shows what nginx needs to start

# 5. Try starting and watch output
systemctl start nginx --no-block
# Shows real-time errors

# 6. Check kernel logs if needed
dmesg | grep -i nginx

# Example failure investigation:
# systemctl status nginx
# ● nginx.service - A high performance web server...
#    Loaded: loaded (/lib/systemd/system/nginx.service; enabled)
#    Active: failed (Result: exit-code) since Wed 2024-01-15 10:00:00 UTC
#    Process: 1234 ExecStart=/usr/sbin/nginx -g daemon on; master_process on; (code=exited)
#    Main PID: 1234 (code=exited, status=1/FAILURE)
#
# journalctl -u nginx
# nginx: [emerg] no "events" context in /etc/nginx/nginx.conf:1
# Missing 'events {}' block in config!
```
</details>

---

# 9. CONTAINER & DOCKER

## Command: `docker stats --no-stream`

```bash
$ docker stats --no-stream
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: docker stats --no-stream (Container resource usage)                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  CONTAINER ID   NAME            CPU %   MEM %   MEM USAGE / LIMIT     NET I/O         BLOCK I/O     │
│  ──────────────────────────────────────────────────────────────────────────────────────────────────────│
│  a1b2c3d4e5f6   api-server      45.23%  62.10%  512MiB / 1GiB        1.23GB / 234MB   50MB / 100MB   │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  │               │                │       │        │         │         │       │        │     │      │
│  456def789abc   worker           12.34%  38.45%  384MiB / 1GiB        890MB / 120MB   20MB / 50MB    │
│  ghi789jkl012   db               2.11%   85.67%  856MiB / 1GiB        45GB / 12GB     200GB / 50GB   │
│  mno345pqr678   redis            0.45%   15.20%  156MiB / 512MiB      500MB / 100MB   10MB / 5MB     │
│                                                                             │
│  ⚠️  HIGH MEMORY WARNING:                                                   │
│  db container using 85.67% of its limit (1GiB) - approaching limit!        │
│                                                                             │
│  ⚠️  HIGH BLOCK I/O WARNING:                                                │
│  db container: 200GB read / 50GB write - database is VERY active!          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q26: A container is using 85% memory. What do you do?</strong></summary>

**Answer:**

```bash
# Step 1: Identify which container
docker stats --no-stream
# Found: db container at 85.67% (856MB / 1GB limit)

# Step 2: Check container logs
docker logs db --tail 100

# Step 3: Check what's inside the container
docker exec -it db ps aux
docker exec -it db free -h

# Step 4: Check if limit is appropriate
docker inspect db | grep -i memory
# Look for: "Memory": "1GiB" or MemoryReservation, MemorySwap

# Step 5: Decision:
# A) Memory leak - restart container
docker restart db

# B) Legitimate high usage - increase limit
docker update --memory 2g db

# C) Application bug - fix code/deploy new version

# Prevention - set alerts:
docker events --filter 'type=container' --filter 'event=oom'

# Monitor OOM events
watch -n 5 'docker stats --no-stream | grep -E "MEM%|CONTAINER"'
```
</details>

---

## Command: `docker ps`

```bash
$ docker ps
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: docker ps (Running containers)                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  CONTAINER ID   IMAGE         COMMAND                  CREATED        STATUS              PORTS                    │
│  ──────────────────────────────────────────────────────────────────────────────────────────────────────────────│
│  a1b2c3d4e5f6   api:v2.1.0    "node server.js"        2 days ago     Up 47 hours        0.0.0.0:8080->80/tcp   │
│  │               │            │                      │              │                    │                       │
│  │               │            │                      │              │                    └── Port mapping        │
│  │               │            │                      │              │                        host:container       │
│  │               │            │                      │              │                                            │
│  │               │            │                      │              └── Up 47 hours = running time             │
│  │               │            │                      │                                                          │
│  │               │            │                      └── Created 2 days ago                                    │
│  │               │            │                                                                          │
│  │               │            └── Command running inside container                                          │
│  │               └── Image used (tag: v2.1.0)                                                             │
│  └── Unique container ID (short form)                                                                │
│                                                                             │
│  456def789abc   worker:prod   "/bin/sh -c 'python…"   1 week ago     Exited (0) 3 days ago                                            │
│  │                                                       │              │                                       │
│  │                                                       │              └── Exit code 0 = normal exit        │
│  │                                                       │                   Exit code 137 = OOM kill       │
│  │                                                       │                   Exit code 1 = error           │
│  │                                                       └── Created 1 week ago but stopped 3 days ago   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q27: What's the difference between `docker ps` and `docker ps -a`?</strong></summary>

**Answer:**

```bash
# docker ps = Only RUNNING containers
docker ps
# Output: Shows only containers with STATUS "Up ..."

# docker ps -a = All containers (running AND stopped)
docker ps -a
# Output: Shows ALL containers including Exited, Created, Paused

# Practical use cases:
docker ps                  # Quick check of what's running
docker ps -a               # Find stopped containers to clean up
docker ps -a | grep Exited # Find failed/stopped containers

# Other useful options:
docker ps -l               # Last created container (running or not)
docker ps -n 5             # Last 5 containers (regardless of state)
docker ps -q               # Only show container IDs (quiet)
docker ps -aq              # All container IDs (for cleanup scripts)

# Example cleanup script:
docker rm $(docker ps -aq --filter "status=exited")
# Removes all stopped containers
```
</details>

---

# 10. ADVANCED SYSTEM ANALYSIS

## Command: `iostat -x 1 5`

```bash
$ iostat -x 1 5
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: iostat -x 1 5 (Extended I/O statistics, 5 samples)                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Linux 5.15.0 (server01)     01/15/2024     _x86_64_        (16 CPU)       │
│                                                                             │
│  avg-cpu:  %user   %nice %system %iowait %steal %idle                       │
│             12.34    0.00    5.67    8.90    0.00   73.09                    │
│             │        │       │        │        │      │                     │
│             │        │       │        │        │      └── Idle (73% = low use)│
│             │        │       │        │        └── Virtualization steal     │
│             │        │       │        └── I/O Wait (8.9% = HIGH!)          │
│             │        │       └── System/Kernel time                         │
│             │        └── Nice time (priority processes)                     │
│             └── User space CPU                                              │
│                                                                             │
│  Device:         r/s     w/s     rkB/s     wkB/s    rrqm/s   wrqm/s  %util  │
│  ─────────────────────────────────────────────────────────────────────────  │
│  sda               45.00   23.00   4500.00   920.00    2.00     5.00  45.00 │
│  │                 │       │        │         │        │        │     │      │
│  │                 │       │        │         │        │        │     └── Utilization % │
│  │                 │       │        │         │        │        │          (45% = moderate)│
│  │                 │       │        │         │        │        └── Write requests merged│
│  │                 │       │        │         │        └── Read requests merged      │
│  │                 │       │        │         └── Write KB per second               │
│  │                 │       │        └── Read KB per second                        │
│  │                 │       └── Write operations per second                       │
│  │                 └── Read operations per second                               │
│                                                                             │
│  sdb               0.00   150.00      0.00  15000.00    0.00    10.00  98.00 │
│  │                                                                              │
│  │              ⚠️  HIGH I/O UTILIZATION! 98% = almost saturated!             │
│  │              150 write operations per second, 15MB/s write speed           │
│  │              This disk is the bottleneck!                                  │
│  │                                                                              │
│  dm-0              40.00   20.00   4000.00   800.00    0.00     0.00  40.00 │
│  │                (Mapped device - this is LVM or software RAID)              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q28: What does %util at 98% mean? When should you worry?</strong></summary>

**Answer:**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     I/O UTILIZATION EXPLAINED                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  %util = Percentage of time device was busy (doing I/O)                    │
│                                                                             │
│  Interpretation:                                                            │
│  ┌─────────────────────────────────────────────────────────────────────────┐│
│  │ %util < 50%    → Device has capacity, not a bottleneck                   ││
│  │ %util 50-80%   → Moderate use, monitor for increases                     ││
│  │ %util 80-95%   → High use, consider optimization                        ││
│  │ %util > 95%    → Near saturation, WILL cause performance issues!        ││
│  │ %util 100%     → COMPLETELY saturated, processes waiting for I/O        ││
│  └─────────────────────────────────────────────────────────────────────────┘│
│                                                                             │
│  Important: %util > 95% doesn't always mean slow!                          │
│  Fast SSD can handle 100% utilization at very high speeds                   │
│  Slow HDD at 100% means serious bottleneck                                  │
│                                                                             │
│  For HDDs:                                                                  │
│  - 100% util with high r/s w/s = serious bottleneck                        │
│  - Avg service time increasing = disk is struggling                         │
│                                                                             │
│  For SSDs:                                                                  │
│  - 100% util can be normal at high throughput                               │
│  - No seek time, so busy ≠ slow                                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

```bash
# Install sysstat for iostat (if not available)
apt-get install sysstat

# More detailed analysis
iostat -x -k 2 5  # Show in KB, 2 second intervals, 5 samples
iostat -x -m 2 5  # Show in MB, 2 second intervals, 5 samples

# Find which process is causing I/O
iotop
# Output:
# Total DISK READ:       4.50 MB/s | Total DISK WRITE:      15.00 MB/s
# TID  PRIO  USER     DISK READ  DISK WRITE  SWAPIN    IO    COMMAND
#   1  be/4  root       0.00 B/s    12.00 M/s   0.00%    0.41%  [kworker/0:1]
# 456  rt/0  postgres   4.50 M/s     0.00 B/s   0.00%    0.00%  postgres: writer

# Find processes doing most I/O
ps aux --sort=-%cpu | head  # For CPU (not what we need here)
# For I/O:
find /proc -name io 2>/dev/null | head -5 | xargs cat
```
</details>

---

## Command: `lsof`

```bash
$ lsof -i :8080
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: lsof -i :8080 (Processes using port 8080)                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  COMMAND   PID    USER   FD   TYPE   DEVICE   SIZE/OFF   NODE   NAME        │
│  ─────────────────────────────────────────────────────────────────────────  │
│  node      4521   apps    18  IPv4   TCP      *:8080       LISTEN            │
│  │         │      │      │    │     │        │      │       │      │        │
│  │         │      │      │    │     │        │      │       │      └── State (LISTEN)│
│  │         │      │      │    │     │        │      │       └── Port or file       │
│  │         │      │      │    │     │        │      └── Size/offset            │
│  │         │      │      │    │     │        └── Device number               │
│  │         │      │      │    │     └── IPv4 (vs IPv6)                      │
│  │         │      │      │    └── File descriptor number (18)              │
│  │         │      │      └── FD (File Descriptor) - number or r/w/u        │
│  │         │      └── User running the process                             │
│  │         └── Process ID                                                   │
│  └── Process name                                                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q29: How do you find which process is using a specific port?</strong></summary>

**Answer:**

```bash
# Method 1: lsof
lsof -i :8080
lsof -i tcp:8080      # TCP only
lsof -i udp:53        # UDP only
lsof -i :8080 -sTCP:LISTEN  # Only listening

# Method 2: ss (modern, faster)
ss -tlnp | grep :8080

# Method 3: netstat (older)
netstat -tlnp | grep :8080

# Method 4: fuser (find process ID using file/port)
fuser 8080/tcp
# Output: 8080/tcp: 4521

# Method 5: kill process using port
fuser -k 8080/tcp
# ⚠️ DANGER: This kills the process!

# Method 6: Detailed process info
lsof -i :8080 -a -p 4521
# Shows all files and connections for PID 4521

# Method 7: All connections for specific process
lsof -p 4521
# Shows all open files by PID 4521
```

```bash
# Advanced: Find all ports used by a service
lsof -i -c nginx      # All nginx connections
lsof -i -c postgres   # All postgres connections

# Find all listening ports
lsof -i -sTCP:LISTEN

# Find connections to specific IP
lsof -i @192.168.1.100

# Find files deleted but still open (disk space issue)
lsof +L1
```
</details>

---

## Command: `dmesg | tail -50`

```bash
$ dmesg | tail -50
```

**Visual Output:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│ OUTPUT: dmesg | tail -50 (Kernel ring buffer - last 50 messages)            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  [  123.456789] TCP: request_sock_TCP: Possible SYN flooding on port 80.   │
│  [  123.456789]   Sending cookies. Check SNMP callback counter params.     │
│  │            │                                                             │
│  │            └── Bracket shows time since boot in seconds                  │
│  │                       123 seconds since boot                             │
│  └── Kernel message prefix (always present)                                 │
│                                                                             │
│  [  124.567890] device eth0: link up                                        │
│  [  125.678901] EXT4-fs (sda1): mounted filesystem with ordered data mode  │
│  [  156.789012] Out of memory: Kill process (5678) score 900 or sacrifice  │
│  [  156.789013] Killed process 5678 java total-vm:4096MB anon-rss:3584MB   │
│  [  189.012345] docker0: port 1(veth123456) entering forwarding state       │
│  [  234.123456] warning: process 'cron' used more CPU than fair share: 112% │
│  [  345.234567] TCP: request_sock_TCP: Possible SYN flooding on port 8080  │
│  [  456.345678] INFO: task java:5678 blocked for more than 120 seconds     │
│  [  567.456789] systemd[1]: Started session-45 of user devuser             │
│                                                                             │
│  ⚠️  IMPORTANT MESSAGES TO WATCH FOR:                                      │
│                                                                             │
│  "Out of memory"        → OOM Killer activated (check memory)              │
│  "blocked for more than" → Process stuck waiting for I/O (check disk)      │
│  "SYN flooding"         → Possible DDoS or misconfiguration                │
│  "link up"              → Network interface status change                   │
│  "Hardware error"       → Physical hardware issue (check SMART)            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Cross-Interview Questions:**

<details>
<summary><strong>Q30: How do you interpret the timestamp in dmesg? Why is it useful?</strong></summary>

**Answer:**

```bash
# The [  123.456789] is SECONDS since boot (not wall clock time!)
# To convert to actual time:

# Method 1: date command
date -d @$(cat /proc/uptime | awk '{print $1 - 123.456789}')
# If uptime is 500 seconds and message is at 123.456789
# Actual time = now - (500 - 123.456789) = about 376 seconds ago

# Method 2: journalctl with --no-pager (shows timestamps)
journalctl -k | tail -50
# Output:
# Jan 15 10:30:45 server01 kernel: Out of memory: Kill process...
# ^ Real timestamp instead of seconds since boot!

# Method 3: Add human-readable time to dmesg
dmesg -T
# Or
dmesg --ctime

# Output with timestamps:
# [Wed Jan 15 10:30:45 2024] Out of memory: Kill process...

# Why timestamps matter:
# - Correlate with application errors
# - Timeline of events during troubleshooting
# - Find when issues started

# Example:
# App error at 10:30:00
# dmesg shows "Out of memory" at 10:30:00
# Conclusion: OOM killed something at same time as app error!
```
</details>

---

# 📊 QUICK REFERENCE: INTERVIEW COMMAND CHEAT SHEET

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        MUST-KNOW COMMANDS                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  CATEGORY              COMMAND              PURPOSE                         │
│  ───────────           ────────            ────────                         │
│                                                                             │
│  PROCESSES                                                                │
│  ps aux                → Top CPU/memory consumers                           │
│  top                   → Live process monitoring                            │
│  pstree -p PID         → Process tree (threads)                            │
│  kill -15 PID          → Graceful stop                                     │
│  kill -9 PID           → Force kill                                        │
│                                                                             │
│  MEMORY                                                                 │
│  free -h               → Memory usage summary                              │
│  vmstat 1              → Live memory/swap stats                            │
│  cat /proc/meminfo     → Detailed memory info                              │
│  lsof +L1              → Deleted but open files                            │
│                                                                             │
│  DISK                                                                   │
│  df -h                 → Filesystem usage                                  │
│  du -sh /*             → Directory sizes                                   │
│  lsblk                 → Block devices                                     │
│  iostat -x 1 5         → I/O statistics                                    │
│  mount | column -t     → All mounted filesystems                           │
│                                                                             │
│  NETWORK                                                                 │
│  ss -tlnp              → Listening ports + processes                       │
│  ping host             → Network connectivity                              │
│  traceroute host       → Path to destination                               │
│  curl -v url           → HTTP request debugging                            │
│  tcpdump -i eth0       → Packet capture (requires root)                    │
│                                                                             │
│  LOGS                                                                   │
│  journalctl -u name     → Service logs                                      │
│  journalctl -k          → Kernel messages                                  │
│  tail -f file          → Live log following                                │
│  dmesg | tail -50      → Kernel ring buffer                                │
│                                                                             │
│  SYSTEM                                                                   │
│  uptime                → Load average + uptime                             │
│  who                   → Who's logged in                                   │
│  systemctl status svc  → Service status                                    │
│  systemctl list-units  → All services                                      │
│  uname -a              → Kernel info                                       │
│                                                                             │
│  DOCKER                                                                 │
│  docker ps              → Running containers                                │
│  docker stats           → Container resource usage                         │
│  docker logs --tail     → Container logs                                   │
│  docker exec -it sh     → Shell into container                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🎯 TOP 30 CROSS-INTERVIEW Q&A SUMMARY

| # | Question | One-Line Answer |
|---|----------|-----------------|
| Q1 | VSZ vs RSS? | VSZ = allocated, RSS = actual physical memory used |
| Q2 | Find zombie? | `ps aux \| awk '$8 ~ /Z/'` |
| Q3 | ps vs top? | ps = snapshot, top = real-time |
| Q4 | Load average? | Processes waiting for CPU/IO, compare to core count |
| Q5 | Find CPU hog? | `top` then press P to sort |
| Q6 | Process vs thread? | Process = separate memory, thread = shared memory |
| Q7 | Buffer vs cache? | Buffer = write, cache = read |
| Q8 | Swapping bad? | Yes, disk is 10,000x slower than RAM |
| Q9 | Users in uptime? | Currently logged-in users |
| Q10 | Filesystem vs mount? | Filesystem = partition, mount = directory access point |
| Q11 | Deleted files still full? | Yes! Process holds it open (`lsof +L1`) |
| Q12 | Largest files? | `find / -type f -size +1G` |
| Q13 | Disk vs partition? | Partition = logical division of disk |
| Q14 | 0.0.0.0 vs 127.0.0.1? | 0.0.0.0 = everywhere, 127.0.0.1 = local only |
| Q15 | netstat vs ss? | ss is faster (netlink), netstat is deprecated |
| Q16 | TTL? | Hops remaining before packet dies |
| Q17 | Traceroute *? | Router not responding to ICMP (often blocked) |
| Q18 | rwx to number? | r=4, w=2, x=1 → rwx = 7 |
| Q19 | +x vs 755? | +x = add execute to existing, 755 = exact permissions |
| Q20 | UID vs GID? | UID = user ID, GID = primary group ID |
| Q21 | OOM Killer? | Kernel kills processes when RAM is full |
| Q22 | -f vs -F? | -F retries if file is rotated/missing |
| Q23 | Safe update? | Review first, test on staging, have rollback |
| Q24 | Enabled vs active? | Enabled = boot, active = currently running |
| Q25 | Service failed? | `journalctl -u service-name` |
| Q26 | Container high memory? | Restart or increase limit |
| Q27 | ps vs ps -a? | ps = running, ps -a = all (including stopped) |
| Q28 | %util meaning? | % time device busy (95%+ = saturated) |
| Q29 | Which process on port? | `ss -tlnp \| grep :port` or `lsof -i :port` |
| Q30 | dmesg timestamp? | Seconds since boot, use `dmesg -T` for readable |

---

*Visual Output Analysis & Cross-Interview Q&A for Linux Commands*
*Total Commands Covered: 15*
*Total Q&A Scenarios: 30*