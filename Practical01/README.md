# Practical 01: Pre-Lab: Explore the Linux Environment and Basic Commands

- **Course:** Linux/Unix Shell Scripting Lab (`N-SECIT401P`)
- **Module:** Module I – Linux Ecosystem & Command Line Proficiency
- **Mapped CO:** CO1
- **Difficulty:** Basic
- **Environment:** PRoot-Distro Linux (`aarch64`), Bash shell

## Aim
To become familiar with the Linux terminal, shell environment, filesystem navigation, and essential commands for creating and managing files and directories.

## Prerequisites & Requirements
- Basic computer operation and familiarity with files and folders.
- **Software / Tools:** Ubuntu/PRoot Linux, Bash terminal, and a text editor such as Nano.

## Theory / Concept
- **Shell & Kernel:** The shell accepts commands from the user and passes them to the operating system kernel to execute.
- **Hierarchical Filesystem:** Linux organizes all files and directories under a single root directory (`/`).
- **Command Syntax:** A Linux command generally follows the pattern `command [options] [arguments]`.
- **Paths & Redirection:** Paths can be absolute (starting from `/`) or relative (to the current directory). Output redirection (`>`) writes command output directly into a file.

## Procedure
1. Open the Linux terminal.
2. Display the current working directory (`pwd`), logged-in user (`whoami`), date/time (`date`), and system information (`uname -a`).
3. List directory contents using `ls`, `ls -lq`, and `ls -la` to inspect both visible and hidden files.
4. Create a dedicated practice directory (`~/NSECIT401P/Practical01`) and switch into it.
5. Create an empty text file (`introduction.txt`) using `touch` and verify it with `ls`.
6. Write `"Linux shell scripting laboratory"` into `introduction.txt` using `echo` redirection and view it using `cat`.
7. Copy the file to `introduction_backup.txt`, rename the backup to `copy_of_introduction.txt`, and verify both files with `ls -l`.
8. Remove the copied file (`copy_of_introduction.txt`) and move up one directory (`cd ..`).

## Commands Executed
```bash
pwd
whoami
date
uname -a
ls
ls -lq
ls -la
mkdir -p ~/NSECIT401P/Practical01
cd ~/NSECIT401P/Practical01
touch introduction.txt
ls
echo "Linux shell scripting laboratory" > introduction.txt
cat introduction.txt
cp introduction.txt introduction_backup.txt
mv introduction_backup.txt copy_of_introduction.txt
ls -l
rm copy_of_introduction.txt
cd ..
```

## Observation (Command-Wise)

| S. No. | Command Executed | Observation |
| :--- | :--- | :--- |
| 1 | `pwd` | Printed the current working directory: `/root`. |
| 2 | `whoami` | Displayed the currently logged-in user: `root`. |
| 3 | `date` | Showed the system date and time: `Thu Dec 17 06:26:57 UTC 2026`. |
| 4 | `uname -a` | Displayed full kernel and architecture details (`Linux localhost 6.17.0-PRoot-Distro ... aarch64 GNU/Linux`). |
| 5 | `ls` | Returned empty output because `/root` had no non-hidden files. |
| 6 | `ls -lq` | Displayed `total 0`, confirming no visible files existed in `/root`. |
| 7 | `ls -la` | Listed hidden dotfiles (`.bashrc`, `.profile`) along with `.`, `..`, permissions, ownership, sizes, and timestamps. |
| 8 | `mkdir -p ~/NSECIT401P/Practical01` | Created the dedicated `Practical01` directory and its parent folder `NSECIT401P`. |
| 9 | `cd ~/NSECIT401P/Practical01` | Changed the working directory to `~/NSECIT401P/Practical01`. |
| 10 | `touch introduction.txt` | Created an empty text file named `introduction.txt`. |
| 11 | `ls` | Confirmed `introduction.txt` was present in the directory. |
| 12 | `echo "Linux shell scripting laboratory" > introduction.txt` | Wrote the text line into `introduction.txt` using output redirection (`>`). |
| 13 | `cat introduction.txt` | Printed the file contents: `Linux shell scripting laboratory`. |
| 14 | `cp introduction.txt introduction_backup.txt` | Created a duplicate file named `introduction_backup.txt`. |
| 15 | `mv introduction_backup.txt copy_of_introduction.txt` | Renamed `introduction_backup.txt` to `copy_of_introduction.txt`. |
| 16 | `ls -l` | Listed both files with identical size (`33` bytes) and permissions (`-rw-r--r--`). |
| 17 | `rm copy_of_introduction.txt` | Permanently deleted the practice copy `copy_of_introduction.txt`. |
| 18 | `cd ..` | Moved up to the parent directory `~/NSECIT401P`. |

## Terminal Output
```text
root@localhost:~# pwd
/root
root@localhost:~# whoami
root
root@localhost:~# date
Thu Dec 17 06:26:57 UTC 2026
root@localhost:~# uname -a
Linux localhost 6.17.0-PRoot-Distro #1 SMP PREEMPT_DYNAMIC Fri, 10 Oct 2025 00:00:00 +0000 aarch64 aarch64 aarch64 GNU/Linux
root@localhost:~# ls
root@localhost:~# ls -lq
total 0
root@localhost:~# ls -la
total 15
drwx------.  2 root root 3452 Dec 14 17:07 .
drwxr-xr-x. 26 root root 3452 Dec 17 06:11 ..
-rw-r--r--.  1 root root 3106 Apr 22  2024 .bashrc
-rw-r--r--.  1 root root  161 Apr 22  2024 .profile
root@localhost:~# mkdir -p ~/NSECIT401P/Practical01
root@localhost:~# cd ~/NSECIT401P/Practical01
root@localhost:~/NSECIT401P/Practical01# touch introduction.txt
root@localhost:~/NSECIT401P/Practical01# ls
introduction.txt
root@localhost:~/NSECIT401P/Practical01# echo "Linux shell scripting laboratory" > introduction.txt
root@localhost:~/NSECIT401P/Practical01# cat introduction.txt
Linux shell scripting laboratory
root@localhost:~/NSECIT401P/Practical01# cp introduction.txt introduction_backup.txt
root@localhost:~/NSECIT401P/Practical01# mv introduction_backup.txt copy_of_introduction.txt
root@localhost:~/NSECIT401P/Practical01# ls -l
total 8
-rw-r--r--. 1 root root 33 Dec 17 06:40 copy_of_introduction.txt
-rw-r--r--. 1 root root 33 Dec 17 06:38 introduction.txt
root@localhost:~/NSECIT401P/Practical01# rm copy_of_introduction.txt
root@localhost:~/NSECIT401P/Practical01# cd ..
root@localhost:~/NSECIT401P#
```

## Environment Note
Executed in a PRoot-Distro ARM64 Linux environment using the Bash shell. Exact system details, timestamps, and hostname will vary across machines.

## Output Screenshots
![Practical 01 Output](./assets/output.png)

## Conclusion
Successfully explored the Linux terminal, checked system and user information, navigated the filesystem, and performed core file and directory operations (`mkdir`, `cd`, `touch`, `echo`, `cat`, `cp`, `mv`, `rm`) inside a dedicated practice directory.

**CO Mapping Justification:**
- **CO1:** Addressed by explaining and using the Linux shell environment and basic command-line utilities to interact with a Unix-based operating system.

## Pre-Lab / Observation Questions

### Q1. What is a shell? How is it different from the Linux kernel?
- A **shell** (e.g., Bash) is a command-line interpreter that takes commands from the user, interprets them, and sends requests to the operating system.
- The **kernel** is the core of the OS that directly manages hardware resources (CPU, memory, storage), processes, and filesystems.
- The shell provides the user interface layer, while the kernel runs underneath and actually performs the system operations.

### Q2. What is the purpose of the `pwd` command?
`pwd` (*Print Working Directory*) displays the full absolute path of the directory you are currently working in (e.g., `/root`).

### Q3. Differentiate between an absolute path and a relative path.
- **Absolute path:** Starts from the root directory (`/`) and identifies the exact location regardless of your current directory (e.g., `/root/NSECIT401P/Practical01/introduction.txt`).
- **Relative path:** Starts from the current working directory and depends on where you are located (e.g., `Practical01/introduction.txt` or `..`).

### Q4. What is the use of the `ls -l` command?
`ls -l` displays directory contents in **long (detailed) format**, including file type and permissions, link count, owner, group, file size in bytes, last modified timestamp, and filename.

## Post-Lab Questions

### Q1. Which command displays hidden files?
`ls -a` displays all files including hidden files (dotfiles beginning with `.`, such as `.bashrc` and `.profile`). Use `ls -la` to view hidden files with full details.

### Q2. What is the difference between `cp` and `mv`?
- **`cp` (copy):** Creates a duplicate copy of a file or directory while keeping the original intact.
- **`mv` (move/rename):** Moves a file or directory to a new location or renames it, so the original path no longer exists.

### Q3. Why should students practise file deletion only inside a dedicated directory?
Because `rm` deletes files permanently without moving them to a Recycle Bin or Trash. Practising inside a dedicated directory prevents accidental loss of important personal or system files.
