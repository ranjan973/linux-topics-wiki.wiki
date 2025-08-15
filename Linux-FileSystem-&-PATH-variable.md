🗂️ Linux File System Hierarchy

The Linux file system is organized as a single-rooted tree, starting from / (the root directory). Everything — files, directories, devices — is part of this hierarchy.

📁 Top-Level Directories

/ | Root of the file system. All other directories branch from here.

/bin | Essential user binaries (e.g., ls, cp, bash).

/sbin | System binaries (e.g., fsck, reboot). Used by root/admin.

/etc | Configuration files for the system and applications.

/dev | Device files (e.g., /dev/sda, /dev/null).

/proc | Virtual filesystem providing process and kernel info.

/sys | Interface to kernel devices and modules.

/var | Variable data like logs, mail, spool files.

/tmp | Temporary files. Cleared on reboot.

/usr | Secondary hierarchy for user programs and data.

/home | User home directories (e.g., /home/anand).

/lib, /lib64 | Essential shared libraries for binaries in /bin and /sbin.

/opt | Optional software packages.

/mnt, /media | Mount points for temporary and removable media.

/boot | Boot loader files (e.g., GRUB, kernel images).

/run | Runtime data for processes since boot.

Key Concepts

Everything is a file: Devices, processes, sockets — all represented as files.

Mounting: External file systems (USB, network shares) are mounted into the hierarchy.

Permissions: Controlled via chmod, chown, and umask.

Inodes: Metadata structure that stores info about files (not the name).

The PATH variable in Linux is an environment variable that tells the shell where to look for executable files when you type a command.

🧠 What is PATH?
When you run a command like ls or python, the shell doesn’t search the entire file system.
Instead, it looks in the directories listed in the PATH variable.
If the command is found in one of those directories, it runs. If not, you get a “command not found” error.

View Your Current PATH

echo $PATH
Typical output:

/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

Each path is separated by a colon (:).

Add a Directory to PATH

Let’s say you have scripts in /home/anand/scripts:

export PATH=$PATH:/home/anand/scripts

To make it permanent, add it to your shell config file:

For Bash: ~/.bashrc

For Zsh: ~/.zshrc

echo 'export PATH=$PATH:/home/anand/scripts' >> ~/.bashrc
source ~/.bashrc


