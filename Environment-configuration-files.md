In Linux, environment configuration files are used to set up environment variables, shell behavior, and user-specific or system-wide settings. These files are read during shell startup and can vary depending on the shell (bash, zsh, etc.) and whether the session is interactive, login, or non-login.

Here’s a categorized overview of the most common environment configuration files:

User-Specific Configuration Files

These are located in the user's home directory (~) and affect only that user.

File | Purpose

~/.bashrc | Used for non-login interactive shells. Common place to set aliases, functions, and environment variables.

~/.bash_profile or ~/.profile | Used for login shells. Can be used to set environment variables and call ~/.bashrc.

~/.bash_logout | Commands to run when a login shell exits.

~/.zshrc | Configuration file for zsh interactive shells.

~/.zprofile | Login shell configuration for zsh.


/etc/environment | System-wide environment variable definitions. Simple KEY=value format.

/etc/profile | System-wide initialization for login shells.

/etc/bash.bashrc | System-wide configuration for interactive non-login shells.

/etc/profile.d/*.sh | Scripts sourced by /etc/profile for modular configuration.

