**### Swapping in Linux****
 Overview
Swapping in Linux refers to the process of moving data from RAM to disk (swap space) when the system runs out of physical memory. It's a memory management technique that helps maintain system stability under memory pressure.

🔍 Key Concepts
1. Swap Space
Definition: A designated area on disk used as virtual memory.
Types:
Swap Partition: A dedicated disk partition.
Swap File: A file on an existing filesystem.
2. Swappiness
Definition: A kernel parameter that controls the tendency to use swap.
Range: 0 (avoid swap) to 100 (aggressively use swap).
Default: Usually 60.
Check: cat /proc/sys/vm/swappiness
Set Temporarily: sudo sysctl vm.swappiness=10
Set Permanently: Add vm.swappiness=10 to /etc/sysctl.conf
3. Monitoring Swap Usage
free -h
swapon --show
top or htop
vmstat
⚙️ Managing Swap
🔧 Create a Swap File

📝 Make Swap Persistent
Add to /etc/fstab:

/swapfile none swap sw 0 0
❌ Disable Swap

🧪 Best Practices for DevOps
Monitor swap usage in production environments to avoid performance bottlenecks.
Tune swappiness based on workload:
Low for latency-sensitive apps (e.g., databases).
Higher for batch processing or memory-intensive tasks.
Use swap sparingly on SSDs to reduce wear.
Automate swap management with configuration management tools like Ansible or Puppet.
🧠 Advanced Topics
ZRAM: Compressed RAM-based swap for better performance.
Swapiness tuning per cgroup (with cgroup v2).
Swap accounting in containers (especially with Docker and Kubernetes).