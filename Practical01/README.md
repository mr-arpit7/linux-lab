# Practical 01: Basic Linux Commands & File Operations

## Aim
To practice fundamental Linux/Unix shell commands for inspecting the system environment, navigating directories, and creating, viewing, copying, renaming, and deleting files.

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

## Key Takeaways
- Commands like `pwd`, `whoami`, `date`, and `uname -a` provide quick context about the active shell session and system.
- `ls -la` reveals hidden dotfiles (such as `.bashrc` and `.profile`) along with permissions, ownership, size, and timestamps.
- Core file management workflows can be completed directly from the terminal using `mkdir`, `cd`, `touch`, output redirection (`>`), `cat`, `cp`, `mv`, and `rm`.
