# Practical 01: Pre-Lab: Explore the Linux Environment and Basic Commands

| Module | Mapped CO(s) | Difficulty |
|---|---|---|
| Module I – Linux Ecosystem & Command Line Proficiency | CO1 | Basic |

## Aim
To become familiar with the Linux terminal, shell environment, filesystem navigation, and essential commands for creating and managing files and directories.

## Commands Used

```bash
# System & environment information
pwd                                       # Print current working directory
whoami                                    # Display current logged-in user
date                                      # Show current system date and time
uname -a                                  # Print kernel and system information

# Directory listing
ls                                        # List files in current directory
ls -lq                                    # Long listing with non-graphic characters replaced by '?'
ls -la                                    # Long listing including hidden files

# Directory & file operations
mkdir -p ~/NSECIT401P/Practical01         # Create directory (and parents if needed)
cd ~/NSECIT401P/Practical01               # Change into the Practical01 directory
touch introduction.txt                    # Create an empty file
ls                                        # Verify file creation
echo "Linux shell scripting laboratory" > introduction.txt  # Write text into the file
cat introduction.txt                      # Display file contents
cp introduction.txt introduction_backup.txt                 # Copy the file
mv introduction_backup.txt copy_of_introduction.txt         # Rename the copied file
ls -l                                     # Verify files and permissions in long format
rm copy_of_introduction.txt               # Delete the renamed copy
cd ..                                     # Move up to the parent directory
```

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

## Screenshot

![Practical 01 Output](./assets/output.png)

## Observation
- System and user details were displayed successfully: current directory `/root`, user `root`, date/time `Thu Dec 17 06:26:57 UTC 2026`, and kernel `6.17.0-PRoot-Distro aarch64 GNU/Linux`.
- Running `ls` and `ls -lq` returned no visible files in `/root`, whereas `ls -la` displayed hidden dotfiles (`.bashrc` and `.profile`) along with their permissions, ownership, sizes, and timestamps.
- Inside `~/NSECIT401P/Practical01`, `introduction.txt` was created, populated with `"Linux shell scripting laboratory"`, verified with `cat`, copied to `introduction_backup.txt`, and renamed to `copy_of_introduction.txt`.
- `ls -l` confirmed both files existed with identical 33-byte size and permissions `-rw-r--r--`.
- `copy_of_introduction.txt` was deleted with `rm`, and `cd ..` returned to `~/NSECIT401P`. All outputs matched the expected behaviour from the lab manual.

## Conclusion
Successfully explored the Linux shell environment, system information utilities, and filesystem navigation commands. Gained hands-on experience creating, viewing, copying, renaming, and safely removing files and directories inside a dedicated practice folder (`CO1` achieved).

## Discussion Questions & Answers

### Pre-Lab / Observation Questions

**1. What is a shell? How is it different from the Linux kernel?**
- The **shell** (e.g., Bash) is a command-line interpreter that accepts user commands, interprets them, and passes them to the operating system for execution.
- The **kernel** is the core of the operating system that directly manages hardware resources (CPU, memory, storage, devices), processes, and filesystems.
- **Key difference:** The shell acts as the user interface layer on top of the OS, while the kernel runs underneath it and actually executes system operations on hardware.

**2. What is the purpose of the `pwd` command?**
- `pwd` (*Print Working Directory*) displays the full absolute path of the directory you are currently in (for example, `/root` or `/home/user/NSECIT401P/Practical01`).

**3. Differentiate between an absolute path and a relative path.**

| Aspect | Absolute Path | Relative Path |
|---|---|---|
| **Starting point** | Always starts from the root directory (`/`) | Starts from the current working directory |
| **Example** | `/root/NSECIT401P/Practical01/introduction.txt` | `Practical01/introduction.txt` or `../` |
| **Dependency** | Works the same regardless of current directory | Changes depending on where you currently are |

**4. What is the use of the `ls -l` command?**
- `ls -l` lists directory contents in **long (detailed) format**, showing file type and permissions, link count, owner, group, file size in bytes, last modified date/time, and filename.

### Post-Lab Questions

**1. Which command displays hidden files?**
- `ls -a` displays all files including hidden files (dotfiles starting with `.`, such as `.bashrc` and `.profile`). Using `ls -la` shows hidden files together with their detailed attributes.

**2. What is the difference between `cp` and `mv`?**
- **`cp` (copy):** Duplicates a file or directory to a new location/name while keeping the original intact.
- **`mv` (move/rename):** Moves a file or directory to a new location or renames it; the original path no longer exists afterward.

**3. Why should students practise file deletion only inside a dedicated directory?**
- Because `rm` permanently deletes files from the Linux filesystem without sending them to a Recycle Bin/Trash. Working inside a separate practice directory prevents accidental deletion of important personal files or critical system files.
