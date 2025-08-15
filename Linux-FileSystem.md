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

