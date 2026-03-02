# 🐧 Linux Command Line Cheatsheet

> A complete beginner-friendly reference to master the Linux terminal — from file management to file transfers.

---

## 📋 Table of Contents

- [📁 File Management](#-file-management)
- [📄 File Viewing & Editing](#-file-viewing--editing)
- [🔗 Links & Redirection](#-links--redirection)
- [🔍 Search & Find](#-search--find)
- [🗜️ Archive Management](#️-archive-management)
- [🌐 File Transfer](#-file-transfer)

---

## 📁 File Management

### 📂 Listing Files

| Command | Description |
|---------|-------------|
| `ls` | List files and directories |
| `ls -l` | Long format listing with permissions, size, date |
| `ls -la` | Long format including hidden files (dotfiles) |
| `ls -t` | List sorted by modification time (newest first) |

```bash
# Example
ls -la /home/user
```

---

### 🧭 Navigation

| Command | Description |
|---------|-------------|
| `cd /path/to/dir` | Change to a specific directory |
| `cd ..` | Go up one directory level |
| `cd ~` | Go to your home directory |
| `cd /etc` | Go to the `/etc` system config directory |
| `pwd` | Print current working directory |

```bash
# Example
cd /var/log
pwd
# Output: /var/log
```

---

### 📁 Creating Directories & Files

| Command | Description |
|---------|-------------|
| `mkdir haris` | Create a new directory named `haris` |
| `touch filename.txt` | Create an empty file (or update its timestamp) |

```bash
# Create multiple directories at once
mkdir dir1 dir2 dir3

# Create a file
touch notes.txt
```

---

### ✂️ Moving & Copying

| Command | Description |
|---------|-------------|
| `mv haris huzaifa` | Rename/move `haris` to `huzaifa` |
| `cp A B` | Copy file `A` to `B` |
| `cp -rf Y Z` | Recursively copy directory `Y` into `Z` (force overwrite) |

```bash
# Move a file to another location
mv report.txt /home/user/documents/

# Copy a whole folder
cp -rf project/ backup_project/
```

---

### 🗑️ Deleting Files & Directories

| Command | Description |
|---------|-------------|
| `rm X` | Delete file `X` |
| `rm -r Y` | Delete directory `Y` and all its contents recursively |
| `rm -f X` | Force delete without confirmation prompt |
| `rm -rf Y` | ⚠️ Force delete directory `Y` and everything inside it |
| `rmdir Y` | Delete directory `Y` **only if it is empty** |

> ⚠️ **Warning:** `rm -rf` is irreversible. Double-check your path before running it!

```bash
# Safe delete empty directory
rmdir empty_folder

# Delete everything in a folder (no confirmation!)
rm -rf old_project/
```

---

### 🔄 Comparing Files

| Command | Description |
|---------|-------------|
| `cmp A B` | Compare two files byte by byte. No output = identical |
| `diff A B` | Show line-by-line differences between two files |

```bash
# Example
cmp harry.txt huzaifa.txt
# (no output means files are identical)

diff config_old.txt config_new.txt
```

---

## 📄 File Viewing & Editing

| Command | Description |
|---------|-------------|
| `head X` | Display the first 10 lines of file `X` |
| `tail -f /var/log/auth.log` | Show last 10 lines **and** follow new entries in real-time |
| `tail -n+1 X` | Display all lines starting from line 1 |
| `less X` | Scroll through a file interactively (press `q` to quit) |

```bash
# Monitor live log output
tail -f /var/log/auth.log

# Page through a large file
less /var/log/syslog
```

---

## 🔗 Links & Redirection

### 🔗 Symbolic Links

```bash
ln A S       # Create a symbolic (soft) link S pointing to A
```

| Command | Description |
|---------|-------------|
| `ln A S` | Create a symlink `S` that points to `A` |

---

### ↪️ Output Redirection

| Command | Description |
|---------|-------------|
| `cmd > file.txt` | Redirect output to `file.txt` **(overwrites existing content)** |
| `cmd >> file.txt` | Append output to `file.txt` **(does not overwrite)** |
| `cmd > /dev/null` | Suppress / discard command output completely |
| `cmd < file.txt` | Use `file.txt` as input for `cmd` |

```bash
# Save output of ls to a file
ls -la > directory_list.txt

# Append today's date to a log
date >> my_log.txt

# Suppress noisy output
ping google.com > /dev/null

# Use a file as input
sort < unsorted.txt
```

---

## 🔍 Search & Find

### 🔎 grep — Search Inside Files

| Command | Description |
|---------|-------------|
| `grep pattern /path/to/file` | Search for `pattern` in a file |
| `grep -r pattern /path/` | Recursively search in all files under a directory |
| `grep -v pattern X` | Show lines that do **NOT** match the pattern |
| `grep -l pattern X` | List only filenames that contain the pattern |

```bash
# Find all lines with "error" in a log file
grep "error" /var/log/syslog

# Recursive search for "TODO" in a project
grep -r "TODO" ./my_project/

# Files containing the word "admin"
grep -l "admin" /etc/*
```

### 🔎 find — Search for Files

```bash
# Find files by name
find /home -name "*.txt"

# Find files modified in the last 7 days
find /var -mtime -7

# Find and delete temp files
find /tmp -name "*.tmp" -delete
```

---

## 🗜️ Archive Management

### 📦 tar — TAR Archives (`.tar`)

| Command | Description |
|---------|-------------|
| `tar -cf archive.tar Y` | Create a `.tar` archive of `Y` |
| `tar -xf archive.tar` | Extract a `.tar` archive |
| `tar -tvf archive.tar` | List contents of archive verbosely |
| `tar -v` | Verbose output (combine with other flags) |

```bash
# Create archive
tar -cf backup.tar my_folder/

# Extract archive
tar -xf backup.tar

# View contents without extracting
tar -tvf backup.tar
```

---

### 🗜️ gzip — GZIP Archives (`.gz`)

| Command | Description |
|---------|-------------|
| `gzip Y` | Compress file `Y` → creates `Y.gz` |
| `gzip -l Y.gz` | List contents/info of `Y.gz` |
| `gzip -d Y.gz` / `gunzip Y.gz` | Decompress and recover original file `Y` |

```bash
# Compress a file
gzip large_file.log

# Decompress
gunzip large_file.log.gz
# OR
gzip -d large_file.log.gz
```

---

### 🗜️ bzip2 — BZIP2 Archives (`.bz2`)

```bash
# Compress
bzip2 file.txt         # Creates file.txt.bz2

# Decompress
bunzip2 file.txt.bz2
```

> 💡 **Tip:** Combine tar + gzip for `.tar.gz` archives:
> ```bash
> tar -czf archive.tar.gz folder/   # Create
> tar -xzf archive.tar.gz           # Extract
> ```

---

## 🌐 File Transfer

### 🔐 SSH — Secure Shell

| Command | Description |
|---------|-------------|
| `ssh user@host` | Connect to `host` as `user` |
| `ssh host` | Connect using your local username |
| `ssh -p port user@host` | Connect on a specific port |

```bash
# Connect to a remote server
ssh alice@192.168.1.10

# Connect on custom port 2222
ssh -p 2222 alice@192.168.1.10
```

---

### 📤 scp — Secure Copy

```bash
scp [user1@]host1:[path1] [user2@]host2:[path2]
```

| Command | Description |
|---------|-------------|
| `scp file.txt user@host:/path/` | Copy local file to remote |
| `scp user@host:/path/file.txt .` | Copy remote file to current directory |
| `scp -P port ...` | Use a specific port |
| `scp -r folder/ user@host:/path/` | Recursively copy a directory |

```bash
# Copy a file to a remote server
scp report.pdf alice@pi:/home/alice/documents/

# Copy from remote to local
scp bob@arduino:/home/bob/data.csv ./local_data/

# Recursive copy with custom port
scp -P 2222 -r project/ user@server:/var/www/
```

> 📝 **Note:** Always use **absolute paths** (e.g., `/home/user/file.txt`) with `scp` to avoid errors.

---

### 📡 sftp — Secure FTP

| Command | Description |
|---------|-------------|
| `sftp user@host` | Connect as `user` |
| `sftp host` | Connect using your local username |
| `sftp -P port user@host` | Connect on a specific port |

```bash
# Start SFTP session
sftp alice@192.168.1.10

# Inside sftp session:
# get file.txt        → download file
# put local.txt       → upload file
# ls                  → list remote files
# bye                 → exit
```

---

### 🔄 rsync — Sync Files Efficiently

| Command | Description |
|---------|-------------|
| `rsync -a path1 path2` | Sync `path1` to `path2` locally, preserving all attributes |
| `rsync -avz host:[path1] path2` | Sync from remote to local with compression and verbose output |

```bash
# Local sync with all attributes preserved
rsync -a /source/folder/ /backup/folder/

# Remote sync with compression (great for slow connections)
rsync -avz server1:/var/www/ /local/backup/
```

> ⚡ **Why rsync over scp?** rsync only transfers **changed** files — much faster for large syncs!

---

## 💡 Quick Tips

> 🔑 **Tab Completion** — Press `Tab` to auto-complete file and directory names  
> 🔼 **Command History** — Use `↑` / `↓` arrows to cycle through previous commands  
> 🔍 **Search History** — Press `Ctrl + R` and start typing to search your history  
> ⛔ **Cancel Command** — Press `Ctrl + C` to stop a running command  
> 🧹 **Clear Terminal** — Type `clear` or press `Ctrl + L`  

---

## 📖 Quick Reference Card

```
NAVIGATE       ls  cd  pwd
CREATE         mkdir  touch
COPY/MOVE      cp  mv
DELETE         rm  rmdir
VIEW           cat  less  head  tail
SEARCH         grep  find
COMPARE        cmp  diff
COMPRESS       tar  gzip  bzip2
TRANSFER       ssh  scp  sftp  rsync
REDIRECT       >  >>  <  /dev/null
```

---

<div align="center">

**Made with ❤️ for Linux learners everywhere**

⭐ Star this repo if it helped you!

</div>
