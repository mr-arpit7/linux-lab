# Practical 02: Manage Files, Permissions, Processes and Basic User Information

- **Course:** Linux/Unix Shell Scripting Lab (`N-SECIT401P`)
- **Module:** Module I – Linux Ecosystem & Command Line Proficiency
- **Mapped CO:** CO1, CO2
- **Difficulty:** Basic–Intermediate
- **Environment:** PRoot-Distro Linux (`aarch64`), Bash shell

## Aim
To perform file and directory administration, inspect and modify file permissions, monitor processes, and examine user information in Linux.

## Prerequisites & Requirements
- Completion of Practical 1 and familiarity with `pwd`, `ls`, `mkdir`, `touch`, and the terminal.
- **Software / Tools:** Ubuntu/PRoot Linux, Bash shell; optionally a faculty-provided Ubuntu VM or permitted Docker environment.

## Theory / Concept
- **File Permissions:** Linux controls read (`r` = 4), write (`w` = 2), and execute (`x` = 1) access separately for **Owner (`u`)**, **Group (`g`)**, and **Others (`o`)**.
- **Symbolic vs. Numeric `chmod`:** Symbolic mode modifies specific bits (e.g., `chmod u+x`), while numeric mode sets all three triplets at once (e.g., `chmod 640` gives owner `rw-` [6], group `r--` [4], and others `---` [0]).
- **Processes & PIDs:** A process is a running instance of a program identified by a unique **Process ID (PID)**. Appending `&` runs a command in the background, `$!` stores the last background job's PID, and `kill` terminates a process by PID.
- **User & Group Info:** `whoami`, `id`, and `groups` inspect the active account and its assigned group memberships.

## Procedure
1. Create a practice directory (`~/NSECIT401P/Practical02`) and switch into it.
2. Create `sample.txt` by redirecting `"Permission practice file"` into it, then inspect its default permissions using `ls -l`.
3. Modify file permissions using symbolic (`chmod u+x`) and numeric (`chmod 640`) notation, verifying each change with `ls -l`.
4. Display current user and group details using `whoami`, `id`, and `groups`.
5. Monitor running processes using `ps`, `ps -ef | head`, and `top` (press `q` to quit `top`).
6. Launch a harmless background process (`sleep 300 &`), capture its PID in `$PID`, verify it using `ps -p "$PID"`, terminate only that process using `kill "$PID"`, and confirm it stopped.

## Commands Executed
```bash
mkdir -p ~/NSECIT401P/Practical02
cd ~/NSECIT401P/Practical02
echo "Permission practice file" > sample.txt
ls -l sample.txt
chmod u+x sample.txt
ls -l sample.txt
chmod 640 sample.txt
ls -l sample.txt
whoami
id
groups
ps
ps -ef | head
top
sleep 300 &
PID=$!
echo "Started practice process with PID: $PID"
ps -p "$PID"
kill "$PID"
ps -p "$PID"
```

## Observation (Command-Wise)

| S. No. | Command Executed | Observation |
| :--- | :--- | :--- |
| 1 | `mkdir -p ~/NSECIT401P/Practical02` | Created the dedicated `Practical02` practice directory safely. |
| 2 | `cd ~/NSECIT401P/Practical02` | Switched the working directory to `~/NSECIT401P/Practical02`. |
| 3 | `echo "Permission practice file" > sample.txt` | Created `sample.txt` containing `"Permission practice file"`. |
| 4 | `ls -l sample.txt` | Displayed default permissions `-rw-r--r--.`, owner/group `root`, and size `25` bytes. |
| 5 | `chmod u+x sample.txt` | Added execute (`x`) permission for the owner using symbolic mode. |
| 6 | `ls -l sample.txt` | Confirmed updated owner permissions: `-rwxr--r--.` |
| 7 | `chmod 640 sample.txt` | Set owner to read/write (`6`), group to read (`4`), and others to no access (`0`). |
| 8 | `ls -l sample.txt` | Confirmed final permission string was `-rw-r-----.` |
| 9 | `whoami` | Printed the current logged-in user: `root`. |
| 10 | `id` | Printed user and group IDs: `uid=0(root) gid=0(root) groups=0(root)`. |
| 11 | `groups` | Listed group memberships for the current user (`root`). |
| 12 | `ps` | Listed active processes (`bash` and `ps`) in the current terminal (`pts/0`). |
| 13 | `ps -ef \| head` | Displayed the header and top system processes with UID, PID, PPID, STIME, TTY, TIME, and CMD. |
| 14 | `top` | Opened the live interactive process monitor (exited cleanly by pressing `q`). |
| 15 | `sleep 300 &` | Started a harmless 300-second background job (`[1] 291`). |
| 16 | `PID=$!` | Saved the PID (`291`) of the most recently launched background process. |
| 17 | `echo "Started practice process with PID: $PID"` | Printed `Started practice process with PID: 291`. |
| 18 | `ps -p "$PID"` | Confirmed `sleep` (`PID 291`) was actively running on `pts/0`. |
| 19 | `kill "$PID"` | Sent the termination signal (`SIGTERM`) to stop only the practice `sleep` process. |
| 20 | `ps -p "$PID"` | Displayed only column headers along with `[1]+  Terminated              sleep 300`, confirming termination. |

## Terminal Output
```text
root@localhost:~# mkdir -p ~/NSECIT401P/Practical02
root@localhost:~# cd ~/NSECIT401P/Practical02
root@localhost:~/NSECIT401P/Practical02# echo "Permission practice file" > sample.txt
root@localhost:~/NSECIT401P/Practical02# ls -l sample.txt
-rw-r--r--. 1 root root 25 Dec 22 14:40 sample.txt
root@localhost:~/NSECIT401P/Practical02# chmod u+x sample.txt
root@localhost:~/NSECIT401P/Practical02# ls -l sample.txt
-rwxr--r--. 1 root root 25 Dec 22 14:40 sample.txt
root@localhost:~/NSECIT401P/Practical02# chmod 640 sample.txt
root@localhost:~/NSECIT401P/Practical02# ls -l sample.txt
-rw-r-----. 1 root root 25 Dec 22 14:40 sample.txt
root@localhost:~/NSECIT401P/Practical02# whoami
root
root@localhost:~/NSECIT401P/Practical02# id
uid=0(root) gid=0(root) groups=0(root)
root@localhost:~/NSECIT401P/Practical02# groups
root
root@localhost:~/NSECIT401P/Practical02# ps
  PID TTY          TIME CMD
  142 pts/0    00:00:00 bash
  285 pts/0    00:00:00 ps
root@localhost:~/NSECIT401P/Practical02# ps -ef | head
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 14:35 ?        00:00:00 /init
root       141     1  0 14:35 ?        00:00:00 /bin/login -f root
root       142   141  0 14:35 pts/0    00:00:00 -bash
root       286   142  0 14:41 pts/0    00:00:00 ps -ef
root       287   142  0 14:41 pts/0    00:00:00 head
root@localhost:~/NSECIT401P/Practical02# top
root@localhost:~/NSECIT401P/Practical02# sleep 300 &
[1] 291
root@localhost:~/NSECIT401P/Practical02# PID=$!
root@localhost:~/NSECIT401P/Practical02# echo "Started practice process with PID: $PID"
Started practice process with PID: 291
root@localhost:~/NSECIT401P/Practical02# ps -p "$PID"
  PID TTY          TIME CMD
  291 pts/0    00:00:00 sleep
root@localhost:~/NSECIT401P/Practical02# kill "$PID"
root@localhost:~/NSECIT401P/Practical02# ps -p "$PID"
  PID TTY          TIME CMD
[1]+  Terminated              sleep 300
root@localhost:~/NSECIT401P/Practical02#
```

## Environment Note
Executed in a PRoot-Distro ARM64 Linux environment using the Bash shell. Optional Docker inspection commands (`docker --version`, `docker ps`, `docker images`) apply only when Docker is installed and permitted by faculty.

## Output Screenshots
![Practical 02 Output Part 1](./assets/output-1.png)
![Practical 02 Output Part 2](./assets/output-2.png)

## Conclusion
Successfully inspected and modified Linux file permissions using both symbolic and numeric `chmod`, examined user and group information (`whoami`, `id`, `groups`), monitored processes (`ps`, `ps -ef`, `top`), and safely started and terminated a background process using its PID.

**CO Mapping Justification:**
- **CO1:** Addressed by understanding Linux user, process, and permission mechanisms.
- **CO2:** Addressed by applying command-line utilities (`chmod`, `ps`, `top`, `kill`, `id`) to perform basic administrative operations.

## Post-Lab Questions

### Q1. Explain the meaning of read, write, and execute permissions.
- **Read (`r` = 4):** Allows viewing a file's contents; on a directory, allows listing filenames inside it.
- **Write (`w` = 2):** Allows modifying a file's contents; on a directory, allows creating, renaming, or deleting files within it.
- **Execute (`x` = 1):** Allows running a file as a program or script; on a directory, allows entering (`cd`) and accessing files inside it.

### Q2. What is the difference between `chmod 755` and `chmod 644`?
- **`chmod 755` (`rwxr-xr-x`):** Owner has read, write, and execute (`7`); group and others have read and execute (`5`). Commonly used for scripts, executables, and directories.
- **`chmod 644` (`rw-r--r--`):** Owner has read and write (`6`); group and others have read-only access (`4`). Commonly used for regular text, data, and configuration files.

### Q3. What information is displayed by `ps -ef`?
`ps -ef` displays all running processes (`-e`) in full format (`-f`), including **UID** (owner), **PID** (process ID), **PPID** (parent process ID), **C** (CPU usage), **STIME** (start time), **TTY** (controlling terminal), **TIME** (cumulative CPU time), and **CMD** (command with arguments).

### Q4. Why should `kill` be used carefully?
Passing the wrong PID to `kill` can accidentally terminate critical system processes, background services, or other user sessions and cause unsaved data loss—especially when using `kill -9` (`SIGKILL`) or running as `root`/`sudo`. Always verify the exact PID with `ps` before running `kill`.

### Q5. What is a container, and how does it differ from a virtual machine?
- A **container** packages an application and its dependencies into an isolated user-space environment while **sharing the host OS kernel**, making it lightweight and fast to start.
- A **virtual machine (VM)** emulates full hardware through a hypervisor and runs a **complete separate guest OS and kernel**, offering stronger isolation at the cost of higher memory, storage, and startup overhead.
