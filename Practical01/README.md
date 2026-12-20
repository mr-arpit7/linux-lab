# Practical 01: Basic Linux Commands & File Operations

**Aim:** Execute basic Linux/Unix commands for system info, directory navigation, and file handling.

## Commands Used

| Command | Purpose |
|---|---|
| `pwd` | Print the current working directory |
| `whoami` | Display the logged-in username |
| `date` | Show the current system date and time |
| `uname -a` | Print system and kernel information |
| `ls`, `ls -lq`, `ls -la` | List directory contents (default, long/safe, and with hidden files) |
| `mkdir -p` | Create directory path if it doesn't exist |
| `cd` | Change working directory |
| `touch` | Create an empty file |
| `echo "..." > file` | Write text into a file using redirection |
| `cat` | Display file contents |
| `cp` | Copy a file |
| `mv` | Move or rename a file |
| `rm` | Delete a file |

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

![Practical 01 Output](./output.png)

**Result:** Executed basic system info, directory listing, and file management commands successfully.
