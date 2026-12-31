# Day 02 – Linux Fundamentals & Command Line Administration

## 1. Overview

This lab introduces fundamental Linux administration skills using Ubuntu Server 26.04.1 LTS.

The objective is to develop practical experience with Linux commands, filesystem navigation, file management, permissions, and basic system inspection.

## 2. Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server 26.04.1 LTS |
| Virtualization | Oracle VirtualBox |
| Hostname | ubuntu-server-01 |
| Architecture | x86_64 |
| Shell | Bash |

## 3. Learning Objectives

- Understand Linux filesystem hierarchy.
- Navigate directories using CLI.
- Manage files and directories.
- Understand basic Linux file permissions.
- Inspect system resources and information.
- Perform basic troubleshooting using Linux commands.

## 4. Linux Commands Practiced

| Command | Purpose |
|---|---|
| `whoami` | Display current username |
| `hostname` | Display system hostname |
| `pwd` | Display current working directory |
| `date` | Display system date and time |
| `uname -a` | Display kernel information |
| `uptime` | Display system uptime |
| `clear` | Clear terminal screen |
| `ls -la` | List files including hidden files |
| `cd` | Change directory |
| `mkdir` | Create directories |
| `touch` | Create empty files |
| `echo` | Display or write text |
| `cat` | Display file contents |
| `chmod` | Modify file permissions |
| `free -h` | Display memory usage |
| `df -h` | Display filesystem disk usage |
| `lsblk` | Display block devices |

## 5. Filesystem Navigation

Explored important Linux directories:

- `/etc` – System configuration files.
- `/home` – User home directories.
- `/var` – Variable data and system logs.
- `/tmp` – Temporary files.
- `/usr` – User applications and utilities.
- `/root` – Root user's home directory.
- `/boot` – Boot-related files.

## 6. File Management

Created a practice directory:

```bash
mkdir -p ~/linux-practice
cd ~/linux-practice
```

Created files and directories:

```bash
touch notes.txt
touch server-info.txt
mkdir backup
```

Practiced writing and appending file contents:

```bash
echo "IT Infra Lab Day 02" > notes.txt
echo "Linux Administration Practice" >> notes.txt
cat notes.txt
```

### Important Difference

- `>` replaces existing file contents.
- `>>` appends content to an existing file.

## 7. Linux File Permissions

Inspected file permissions:

```bash
ls -l
```

Modified file permissions:

```bash
chmod 600 notes.txt
```

Expected permission:

```text
-rw-------
```

Permission reference:

| Permission | Meaning |
|---|---|
| r | Read |
| w | Write |
| x | Execute |

## 8. System Resource Inspection

Executed:

```bash
free -h
df -h
lsblk
```

Purpose:

- `free -h` – Inspect RAM usage.
- `df -h` – Inspect filesystem storage usage.
- `lsblk` – Inspect disks and block devices.

## 9. Troubleshooting Knowledge

| Problem | Investigation Command |
|---|---|
| Directory not found | `pwd`, `ls` |
| Permission denied | `ls -l` |
| Disk space issue | `df -h` |
| Unknown username | `whoami` |
| Unknown hostname | `hostname` |

## 10. Key Takeaways

This lab provided practical experience with fundamental Linux administration tasks.

The commands practiced are essential for routine system administration, server inspection, filesystem management, and initial troubleshooting.

## 11. Lab Status

- [x] Linux basic commands
- [x] Filesystem navigation
- [x] File and directory management
- [x] File permissions
- [x] System resource inspection
- [x] Basic troubleshooting

**Status:** Practical exercises completed.

**Project:** IT Infra Lab  
**Module:** Linux Administration  
**Day:** 02