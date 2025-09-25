# 🐧 Linux Command Cheatsheet

A handy reference for essential Linux commands — from user info to networking.  
This cheatsheet is meant to be simple, practical, and beginner-friendly while still covering advanced use cases.  

---

## 📑 Table of Contents
- [User Information](#-user-information)
- [File Operations](#-file-operations)
- [File Permissions](#-file-permissions)
- [Process Management](#-process-management)
- [Disk Usage](#-disk-usage)
- [Networking](#-networking)
- [Package Management](#-package-management)
- [System Info](#-system-info)
- [Search & Filters](#-search--filters)
- [Archiving & Compression](#-archiving--compression)
- [Shortcuts & Tricks](#-shortcuts--tricks)

---

## 👤 User Information
| Command        | Description                           | Example   |
|----------------|---------------------------------------|-----------|
| `whoami`       | Display current logged-in user        | `whoami`  |
| `id`           | Show user ID and group ID             | `id`      |
| `last`         | Show last logged-in users             | `last`    |
| `w`            | Show who is logged in and what they do| `w`       |
| `groups`       | Show groups current user belongs to   | `groups`  |

---

## 📂 File Operations
| Command                          | Description                           |
|----------------------------------|---------------------------------------|
| `ls -l`                          | List files in long format             |
| `cd /path`                       | Change directory                      |
| `pwd`                            | Print working directory               |
| `cp file1 file2`                 | Copy file                             |
| `mv file1 file2`                 | Move/Rename file                      |
| `rm file`                        | Remove file                           |
| `rm -r dir`                      | Remove directory recursively          |
| `touch file.txt`                 | Create empty file                     |
| `mkdir dirname`                  | Create new directory                  |
| `tree`                           | Show directory structure (if installed)|

---

## 🔑 File Permissions
| Command             | Description                                      |
|---------------------|--------------------------------------------------|
| `chmod 755 file`    | Change file permissions (rwxr-xr-x)              |
| `chown user file`   | Change file owner                                |
| `chgrp group file`  | Change group ownership                           |
| `umask`             | Show default permission mask                     |

---

## ⚙️ Process Management
| Command          | Description                              |
|------------------|------------------------------------------|
| `ps aux`         | Show all running processes               |
| `top`            | Real-time process monitoring             |
| `htop`           | Better version of `top` (if installed)   |
| `kill PID`       | Kill process by PID                      |
| `killall name`   | Kill processes by name                   |
| `jobs`           | Show background jobs                     |
| `fg %1`          | Bring job 1 to foreground                |
| `bg %1`          | Resume job 1 in background               |

---

## 💽 Disk Usage
| Command           | Description                            |
|-------------------|----------------------------------------|
| `df -h`           | Show disk usage in human-readable form |
| `du -sh *`        | Show size of each file/dir in current dir |
| `lsblk`           | List block devices                     |
| `mount`           | Show mounted filesystems               |
| `umount /mnt`     | Unmount filesystem                     |

---

## 🌐 Networking
| Command                        | Description                              |
|--------------------------------|------------------------------------------|
| `ping google.com`              | Test connectivity                        |
| `ifconfig` / `ip a`            | Show network interfaces                  |
| `netstat -tulnp`               | Show open ports and services             |
| `ss -tulnp`                    | Alternative to netstat                   |
| `curl https://example.com`     | Fetch content from URL                   |
| `wget https://example.com`     | Download file from URL                   |
| `scp file user@host:/path`     | Copy file over SSH                       |
| `ssh user@host`                | Connect to remote server via SSH         |

---

## 📦 Package Management

### Debian/Ubuntu
| Command                     | Description                       |
|-----------------------------|-----------------------------------|
| `apt update`                | Refresh package index             |
| `apt upgrade`               | Upgrade installed packages        |
| `apt install pkg`           | Install package                   |
| `apt remove pkg`            | Remove package                    |
| `dpkg -i file.deb`          | Install .deb package              |

### RHEL/CentOS/Fedora
| Command                     | Description                       |
|-----------------------------|-----------------------------------|
| `yum install pkg`           | Install package                   |
| `yum remove pkg`            | Remove package                    |
| `dnf update`                | Update system (Fedora)            |
| `rpm -ivh file.rpm`         | Install .rpm package              |

---

## 🖥 System Info
| Command          | Description                           |
|------------------|---------------------------------------|
| `uname -a`       | Show kernel and system info           |
| `hostname`       | Show system hostname                  |
| `uptime`         | Show how long system has been running |
| `dmesg | less`   | Show kernel log                       |
| `cat /etc/os-release` | Show Linux distribution          |
| `free -h`        | Show memory usage                     |
| `lscpu`          | Show CPU info                         |

---

## 🔎 Search & Filters
| Command                   | Description                               |
|---------------------------|-------------------------------------------|
| `grep "text" file`        | Search text in file                       |
| `grep -r "text" dir/`     | Search text recursively                   |
| `find /path -name file`   | Find file by name                         |
| `locate file`             | Locate file (using index)                 |
| `cat file | less`         | View file with scrolling                  |
| `sort file`               | Sort contents of file                     |
| `uniq file`               | Remove duplicate lines                    |

---

## 📦 Archiving & Compression
| Command                   | Description                               |
|---------------------------|-------------------------------------------|
| `tar -cvf archive.tar dir/`  | Create tar archive                     |
| `tar -xvf archive.tar`       | Extract tar archive                    |
| `gzip file`                  | Compress file into .gz                 |
| `gunzip file.gz`             | Decompress .gz file                    |
| `zip archive.zip file`       | Create zip file                        |
| `unzip archive.zip`          | Extract zip file                       |

---

## ⚡ Shortcuts & Tricks
- `Ctrl + C` → Kill running process  
- `Ctrl + Z` → Suspend process  
- `!!` → Run last command again  
- `!ls` → Run last command starting with `ls`  
- `history` → Show command history  
- `alias ll='ls -la'` → Create shortcut for commands  

---

## 📌 Contribution
Feel free to fork this repo and add your favorite Linux commands.  
PRs are welcome!  

---

## 📜 License
This project is licensed under [MIT License](LICENSE).
