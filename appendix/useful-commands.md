# Appendix — Useful Commands

## Purpose

Provide a compact, task-oriented command reference for inspecting a Golden Linux Server without replacing the chapter procedures or their safety constraints.

## Background

Commands are most useful when the question they answer is clear. This appendix groups read-only inspection first and keeps state-changing recovery actions in the owning chapters. Example names, addresses, users, and ports must be replaced with inventory values.

## Engineering rationale

Prefer commands that report effective and live state over commands that merely display one source file. For remote access, for example, combine OpenSSH's parsed configuration, systemd's assembled unit, the kernel socket table, firewall policy, and an external connection test.

## Requirements

- Ubuntu 26.04 LTS.
- A named administrator with sudo access.
- The relevant package installed before its commands are used.
- Awareness that command output can contain addresses, usernames, key fingerprints, and logs that require protected handling.

## Procedure

### System identity and health

```bash
cat /etc/os-release
uname -a
hostnamectl status
timedatectl status
uptime
systemctl --failed
sudo journalctl -b -p warning..alert --no-pager
```

### Packages and reboot state

```bash
sudo apt update
apt list --upgradable
apt-cache policy PACKAGE_NAME
dpkg-query -W -f='${binary:Package}\t${Version}\n' PACKAGE_NAME
test -f /run/reboot-required && cat /run/reboot-required.pkgs
sudo unattended-upgrade --dry-run --debug
```

`PACKAGE_NAME` is a placeholder. The unattended-upgrade dry run can produce extensive output; use it during maintenance review, not as a routine health check.

### Accounts and privilege

```bash
id admin
getent group sudo
getent group docker
awk -F: '$3 == 0 { print $1 }' /etc/passwd
sudo passwd --status root
sudo -l -U admin
sudo journalctl _COMM=sudo --since today --no-pager
```

### File ownership and permissions

```bash
namei -l /home/admin/.ssh/authorized_keys
stat -c '%U:%G %a %n' /home/admin /home/admin/.ssh /home/admin/.ssh/authorized_keys
find /home/admin/.ssh -maxdepth 1 -type f -ls
```

### OpenSSH client

```bash
ssh -G production-server
ssh -vvv production-server
ssh-keygen -lf ~/.ssh/id_ed25519_production_server_example_com.pub
ssh-keyscan -p 2222 server.example.com
```

`ssh-keyscan` retrieves a presented host key; it does not authenticate that key. Compare the fingerprint through an independent trusted channel before accepting it.

### OpenSSH server and socket activation

```bash
sudo sshd -t
sudo sshd -T
sudo systemctl status ssh.socket ssh.service --no-pager
sudo systemctl cat ssh.socket
sudo systemctl show ssh.socket -p Listen -p ActiveState -p SubState
sudo ss -ltnp | grep -E ':(22|2222)\b'
sudo journalctl -u ssh.socket -u ssh.service --since '-30 minutes' --no-pager
```

### Network and DNS

```bash
ip -brief address
ip route
ip -6 route
resolvectl status
resolvectl query server.example.com
dig server.example.com A +noall +answer
dig server.example.com AAAA +noall +answer
dig -x 203.0.113.10 +noall +answer
curl -4 --fail --verbose https://server.example.com/
curl -6 --fail --verbose https://server.example.com/
```

### Listeners and processes

```bash
sudo ss -lntup
sudo lsof -nP -iTCP -sTCP:LISTEN
systemctl list-units --type=service --state=running
systemctl list-sockets --all
```

### UFW

```bash
sudo ufw status verbose
sudo ufw status numbered
sudo ufw show raw
sudo journalctl -k --since '-30 minutes' | grep 'UFW'
```

### Docker

```bash
docker version
docker info
docker compose version
docker buildx version
docker ps --all
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'
docker system df
sudo systemctl status docker.service containerd.service --no-pager
sudo journalctl -u docker.service -u containerd.service --since '-30 minutes' --no-pager
sudo iptables -S DOCKER-USER
```

Do not use broad Docker prune commands as routine maintenance. Images, stopped containers, build cache, and volumes may be deliberate recovery assets or data.

### Fail2Ban

```bash
sudo fail2ban-client -t
sudo fail2ban-client ping
sudo fail2ban-client status
sudo fail2ban-client status sshd
sudo journalctl -u fail2ban.service --since '-30 minutes' --no-pager
```

### Storage and boot

```bash
lsblk -f
findmnt
findmnt --verify
df -hT
df -ih
sudo du -xhd1 /var
sudo journalctl --list-boots
sudo journalctl -b -1 -p warning..alert --no-pager
```

### External exposure

Run from a system outside the server and, where relevant, outside the trusted administrator CIDR.

```bash
nmap -Pn -p 22,80,443,2222 203.0.113.10
nc -vz 203.0.113.10 2222
```

## Validation

Before using output as evidence, confirm the command ran on the intended host and at the intended time.

```bash
date --iso-8601=seconds
hostname --fqdn
whoami
```

Cross-check high-impact conclusions with at least two layers. A listener check plus an external probe is stronger than either alone; effective SSH policy plus a negative password test is stronger than reading one configuration file.

## Troubleshooting

If a command is missing, identify its owning package rather than installing an unverified substitute.

```bash
command -v COMMAND_NAME
apt-file search 'bin/COMMAND_NAME'
```

`COMMAND_NAME` is a placeholder and `apt-file` requires its own index. Consult the owning chapter before adding packages to the baseline.

If output is empty, decide whether that means healthy absence, insufficient permission, wrong boot/time range, or a failed filter. Repeat without the final filter where safe.

## Lessons learned

- A command without a diagnostic question encourages random changes.
- Read effective state first; edit only the layer that owns the mismatch.
- Timestamp and identify the host when collecting evidence.
- Empty output must be interpreted, not automatically treated as success.
- Keep destructive cleanup out of a quick-reference appendix.

## References

- [Ubuntu manual pages](https://manpages.ubuntu.com/)
- [systemctl manual](https://manpages.ubuntu.com/manpages/resolute/en/man1/systemctl.1.html)
- [journalctl manual](https://manpages.ubuntu.com/manpages/resolute/en/man1/journalctl.1.html)
- [ip manual](https://manpages.ubuntu.com/manpages/resolute/en/man8/ip.8.html)
- [ss manual](https://manpages.ubuntu.com/manpages/resolute/en/man8/ss.8.html)
