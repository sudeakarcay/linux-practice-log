# Linux Practice Log

A hands-on log of Linux/server administration practice, done as part of my path toward a junior platform engineering role. Each entry documents real tasks performed on a live Ubuntu server (DigitalOcean droplet), not just theory.

## Day 1

**Server setup**
- Provisioned an Ubuntu 24.04 droplet on DigitalOcean (Basic plan)
- Connected via SSH, updated the system (`apt update && apt upgrade`)

**User & access management**
- Created a non-root sudo user (`adduser`, `usermod -aG sudo`)
- Learned that creating a Linux user and granting SSH key access are two independent steps — had to manually add my public key to the new user's `~/.ssh/authorized_keys` with correct ownership and permissions (`chmod 700`/`600`)
- Disabled root login over SSH (`PermitRootLogin no` in `/etc/ssh/sshd_config`, followed by `systemctl restart ssh`) after verifying the new user could authenticate and use `sudo`

**Group-based permissions**
- Created a dedicated group (`proje-x`), added a second user to it
- Set directory ownership and permissions (`chown root:proje-x`, `chmod 770`) so only root and group members can access it
- Verified the permission model by confirming a non-member user is denied access while a group member succeeds

**Process management**
- Started a background loop process, located it with `ps`/`jobs`, and stopped it with `kill`
- Learned the difference between a graceful `kill` (SIGTERM) and a forced `kill -9` (SIGKILL)

**Logging**
- Used `journalctl` and `/var/log/auth.log` to review login attempts, sudo/su usage, and authentication failures
- Practiced filtering logs with `grep`

**Scripting**
- Wrote a simple system health check script (`health-report.sh`) reporting disk usage, memory usage, and uptime
- Learned about default file permissions, `umask`, and why executable permission is never set automatically on new files

## Tools & Commands Covered
`ssh`, `scp`, `adduser`, `usermod`, `chown`, `chmod`, `ls -l`, `grep`, `ps`, `kill`, `jobs`, `journalctl`, `systemctl`, `df`, `free`, `uptime`, `umask`

## Next Up
- nginx setup + firewall (ufw)
- systemd service creation
- Cron jobs and backup scripting
