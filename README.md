# Linux Capstone Project 2 — Web Server Setup
 
A production-style Linux web server built from scratch on **Ubuntu (VMware VM)**, covering Nginx installation, firewall configuration, log monitoring, and shell scripting for automated health checks.
 
## Overview
 
This project simulates the work of a junior Linux engineer setting up and maintaining a web server: installing and configuring Nginx, locking down the server with a firewall, monitoring logs, and writing shell scripts that keep the server healthy without manual intervention.
 
## Environment
 
- **OS:** Ubuntu Server (LTS)
- **Platform:** VMware Workstation/Fusion VM
- **Web Server:** Nginx
- **Firewall:** ufw (Uncomplicated Firewall)
## What's Included
 
| File | Description |
|---|---|
| `server_health_check.sh` | Checks that Nginx and ufw are running, ports 80/22 are open, disk usage and memory are within safe thresholds, and the site returns HTTP 200. Auto-restarts failed services and logs results to `/var/log/health_check.log`. Runs every 5 minutes via cron. |
| `manage_nginx.sh` | Simple start/stop/restart/status control script for the Nginx service, with success/failure feedback. |
 
## Features Implemented
 
- Nginx installed, configured, and serving a custom static site
- Firewall rules restricting access to only HTTP (80) and SSH (22)
- Blocked-port testing to confirm the firewall is actually enforcing rules
- Log analysis of Nginx access/error logs using `grep` and `awk`
- System log monitoring via `/var/log/syslog` and `journalctl`
- Network diagnostics: `ping`, `dig`, `nslookup`, `ss`, `curl`, `wget`
- Automated health checks scheduled with `crontab`
- Service management script with proper exit codes and usage messages
## Usage
 
Make both scripts executable and drop them in `/usr/local/bin/`:
 
```bash
chmod +x server_health_check.sh manage_nginx.sh
sudo cp server_health_check.sh manage_nginx.sh /usr/local/bin/
```
 
Run the health check manually:
 
```bash
sudo /usr/local/bin/server_health_check.sh
```
 
Manage the Nginx service:
 
```bash
sudo /usr/local/bin/manage_nginx.sh {start|stop|restart|status}
```
 
Schedule the health check to run every 5 minutes:
 
```bash
sudo crontab -e
# Add:
*/5 * * * * /usr/local/bin/server_health_check.sh
```
 
## Sample Health Check Output
 
```
[2026-08-12 10:00:00] PASS: nginx is running
[2026-08-12 10:00:00] PASS: ufw is running
[2026-08-12 10:00:00] PASS: Port 80 (HTTP) is open
[2026-08-12 10:00:00] PASS: Port 22 (SSH) is open
[2026-08-12 10:00:00] PASS: Disk usage is 34% (below 80% threshold)
[2026-08-12 10:00:00] PASS: Free memory is 62%
[2026-08-12 10:00:00] PASS: HTTP response code is 200
[2026-08-12 10:00:00] Health Check Complete: PASS=7 | FAIL=0
```
 
## Key Learnings
 
- How Nginx's event-driven architecture differs from Apache's process/thread-per-connection model
- How a default-deny firewall policy reduces a server's attack surface
- How lightweight automated monitoring can catch and self-heal failures before they cause real downtime
- Core Linux sysadmin tooling: package management (`apt`/`dpkg`), service management (`systemctl`), log analysis (`grep`/`awk`/`journalctl`), and cron scheduling
## Author
 Sanjeev Kumar Rao
 
## License
 
This project was created for educational purposes as part of a Linux systems administration capstone.
