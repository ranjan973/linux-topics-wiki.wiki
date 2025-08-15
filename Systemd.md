System and Service Manager.

Acts as a init system during system startup which starts up other processes

Controller for all processes on the system

STarts as PID 1 and acts as a parent for all other services

 What is systemd?
systemd is a system and service manager for Linux operating systems. It’s the default init system for most modern Linux distributions (like Ubuntu, CentOS, Fedora, Debian). It replaces older init systems like SysVinit and Upstart.

Key Features
Parallel service startup for faster boot times.
Service management via systemctl.
Logging via journald.
Socket activation, device management, and mount control.
Timers as a replacement for cron jobs.
Unit files to define services, targets, sockets, etc.

Task | Command
-- | --
Start a service | sudo systemctl start nginx
Stop a service | sudo systemctl stop nginx
Enable at boot | sudo systemctl enable nginx
Disable at boot | sudo systemctl disable nginx
Check status | sudo systemctl status nginx
Reload config | sudo systemctl daemon-reload
List units | systemctl list-units

