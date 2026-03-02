📚 Table of Contents

📁 File Management

🔍 Search & Text Processing

🔄 Redirection & Streams

📦 Archive Management

🔐 File Transfer & Remote Access

🚀 Why This Repository

📁 File Management
📂 Listing Files
ls              # List files
ls -l           # Long listing format
ls -la          # Include hidden files
ls -t           # Sort by modification time
📍 Navigation
pwd             # Show current directory

cd dir          # Change directory
cd ..           # Move up one level
cd ~            # Go to home directory
cd /etc         # Go to /etc directory
📄 File & Directory Operations
mkdir haris             # Create directory
mv haris huzaifa        # Rename or move directory
cp A B                  # Copy file
cp -rf Y Z              # Copy directory recursively
❌ Remove Files & Directories
rm X            # Delete file
rm -r Y         # Delete directory with contents
rm -f X         # Force delete without confirmation
rm -rf Y        # Force delete recursively (USE CAREFULLY)
rmdir Y         # Delete only if empty

⚠️ rm -rf permanently deletes files. No recovery.

📑 View & Create Files
touch file.txt              # Create empty file

head X                      # First 10 lines
tail X                      # Last 10 lines
tail -f /var/log/auth.log   # Real-time log monitoring
tail -n +1 X                # Print file from line 1

less X                      # Interactive file viewer
🔗 Symbolic Links
ln -s A S       # Create symbolic link S → A
📊 Compare Files
cmp A B                     # No output if identical
diff A B                    # Show differences
cmp harry.txt huzaifa.txt   # Example
🔍 Search & Text Processing
grep patt file                  # Search pattern
grep -r patt /path/to/src       # Recursive search
grep -v patt file               # Invert match
grep -l patt file               # Show filenames only

find /path -name "file.txt"     # Find files
🔄 Redirection & Streams
cmd > file.txt          # Overwrite file with output
cmd >> file.txt         # Append output
cmd < file.txt          # Read input from file

cmd > /dev/null         # Suppress output
📦 Archive Management
🗜️ TAR (.tar)
tar -cf archive.tar Y       # Create archive
tar -xf archive.tar         # Extract archive
tar -tvf archive.tar        # View contents
tar -v                      # Verbose mode
🗜️ GZIP (.gz)
gzip Y              # Create Y.gz
gzip -l Y.gz        # List contents
gzip -d Y.gz        # Extract
gunzip Y.gz         # Extract
🗜️ BZIP2 (.bz2)
bzip2 Y             # Compress
bunzip2 Y.bz2       # Extract
🔐 File Transfer & Remote Access
🔑 SSH
ssh user@access
ssh access
ssh -p port user@access
📤 SCP
scp source destination
Examples:
scp alice@pi:/home/source bob@arduino:/destination
scp -P port user@host:/path /local/path
scp -r user@host:/path /local/path

Options:

-r → Recursive

-P → Custom port

📂 SFTP
sftp user@access
sftp access
sftp -P port user@access
🔄 RSYNC (Advanced Sync Tool)
rsync -a path1 path2

Preserves:

Permissions

Ownership

Symbolic links

Attributes

Remote Example:

rsync -avz host1:/path1 /local/path2

Options:

-a → Archive mode

-v → Verbose

-z → Compression

🚀 Why This Repository?

✅ Structured for all levels
✅ Clean GitHub UI formatting
✅ Covers real-world commands
✅ DevOps & SysAdmin ready
✅ Quick revision friendly

💡 Who Is This For?

🧑‍🎓 Students learning Linux

💻 Developers working with servers

⚙️ DevOps Engineers

🛠 System Administrators

🔐 Security & Networking Professionals

🤝 Contributing

Want to improve this guide?

Fork the repository

Add more categories (Networking, Processes, Permissions, Package Management, etc.)

Submit a pull request

Let’s build the ultimate Linux reference together 🚀

⭐ Support

If this repository helps you:

Star ⭐ the repository

Share with others

Contribute improvements
