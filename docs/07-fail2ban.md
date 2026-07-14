# 07 — Fail2Ban

## Purpose

Reduce repeated SSH authentication abuse by converting log evidence into temporary source-address bans.

## Background

Fail2Ban monitors authentication events, groups repeated failures by source, and runs a configured ban action. It complements OpenSSH policy and firewalls; it does not replace them.

Key-only SSH still receives invalid-user probes, unauthorized-key attempts, incomplete handshakes, and deliberate resource consumption. Fail2Ban reduces repeated traffic and log volume from individual sources. It does not stop distributed attacks, a stolen valid key, attacks through an allowed proxy, or an adversary rotating addresses.

Ubuntu services log to the systemd journal. This playbook selects Fail2Ban's `systemd` backend explicitly for the SSH jail rather than depending on a traditional `/var/log/auth.log` path.

## Engineering rationale

The standard enables only the SSH jail at the Golden Server stage. Jails for applications are enabled only with the application that owns the corresponding log format and operational policy.

Local changes live under `/etc/fail2ban/jail.d/`; package-owned `jail.conf` is never edited. A conservative threshold—five failures in ten minutes, banned for one hour—limits routine noise without turning a single user error into an extended lockout. The packaged UFW action keeps host-firewall operations visible through the selected firewall layer and, by default, rejects traffic from the offending source to the host rather than only the SSH port. That broader temporary response is intentional.

When the provider and UFW restrict SSH to a small trusted CIDR, Fail2Ban provides limited additional prevention. It remains useful where administrator sources are dynamic, during broader access windows, and as observable evidence of repeated misuse.

### SSH enforcement pipeline

```mermaid
flowchart LR
    A["Repeated SSH failures"] --> J["systemd journal"]
    J --> B["Fail2Ban systemd backend"]
    B --> F["sshd filter"]
    F --> C{"Threshold within findtime?"}
    C -- "No" --> O["Observe and retain evidence"]
    C -- "Yes" --> Q["sshd jail decision"]
    Q --> U["Install temporary UFW rule"]
    U --> K["Kernel packet filter"]
    K --> X["Temporary source rejection"]
    T["bantime expiry or operator action"] --> R["Remove temporary UFW rule"]
    R --> Y["Source no longer banned"]
```

Fail2Ban reacts to evidence after failed authentication. It does not validate
keys, replace OpenSSH policy, or prevent an attacker using a valid credential.

## Requirements

- OpenSSH key-only login on the final port, `2222` in this playbook.
- UFW active and validated.
- A current privileged session plus provider console access.
- The operator's actual source address known before adding any optional ignore rule.

## Procedure

### 1. Install from Ubuntu repositories

```bash
sudo apt update
sudo apt install fail2ban
```

Inspect packaged defaults and available actions without editing them.

```bash
fail2ban-client --version
sudo sed -n '1,220p' /etc/fail2ban/jail.conf
sudo test -f /etc/fail2ban/action.d/ufw.conf
```

### 2. Create the SSH jail override

```bash
sudoedit /etc/fail2ban/jail.d/sshd.local
```

```ini
[sshd]
enabled = true
port = 2222
backend = systemd
banaction = ufw
maxretry = 5
findtime = 10m
bantime = 1h
ignoreip = 127.0.0.1/8 ::1
```

Do not add an entire office, VPN, or home network to `ignoreip` without accepting that compromised systems in that range cannot be banned. If a trusted source is added, use the narrowest correct address or CIDR and document it in inventory.

The jail port follows the actual SSH listener so jail metadata remains accurate and future action changes do not target an obsolete port. The selected packaged UFW action currently rejects the offending source to any host destination, but the configuration should not depend on that incidental breadth.

### 3. Validate configuration before restart

```bash
sudo fail2ban-client -t
```

Configuration validation must end successfully. Then enable and restart the service.

```bash
sudo systemctl enable fail2ban.service
sudo systemctl restart fail2ban.service
sudo systemctl status fail2ban.service --no-pager
```

### 4. Inspect the active jail

```bash
sudo fail2ban-client status
sudo fail2ban-client status sshd
sudo fail2ban-client get sshd maxretry
sudo fail2ban-client get sshd findtime
sudo fail2ban-client get sshd bantime
sudo journalctl -u fail2ban.service --since '-30 minutes' --no-pager
```

### 5. Test the action without banning the operator

Use the non-routable documentation address below to prove that the jail can create and remove a ban. Never substitute the address of the active SSH client.

```bash
sudo fail2ban-client set sshd banip 192.0.2.123
sudo fail2ban-client status sshd
sudo ufw status numbered
sudo fail2ban-client set sshd unbanip 192.0.2.123
sudo fail2ban-client status sshd
```

An end-to-end authentication-failure test should be performed from a separate test address with console access ready. Avoid manufacturing failures from the only administration path.

## Validation

```bash
sudo fail2ban-client -t
systemctl is-enabled fail2ban.service
systemctl is-active fail2ban.service
sudo fail2ban-client ping
sudo fail2ban-client status
sudo fail2ban-client status sshd
sudo journalctl -u fail2ban.service -u ssh.service --since today --no-pager
sudo ufw status numbered
```

Expected state:

- Fail2Ban starts without warnings or configuration errors.
- Only intended baseline jails are enabled; `sshd` is listed.
- The SSH jail watches the systemd journal and uses port 2222.
- The synthetic ban appears in UFW and is successfully removed.
- The operator's current address is not banned.

## Troubleshooting

### SSH jail reports no log file

The jail is likely using a file backend while OpenSSH events are in the journal. Confirm `backend = systemd`, remove any custom `logpath` for this jail, validate, and restart.

```bash
sudo journalctl -u ssh.service --since '-10 minutes' --no-pager
sudo fail2ban-client -t
sudo systemctl restart fail2ban.service
```

### Fail2Ban is active but no SSH jail exists

Inspect parsed configuration errors, file name, section header, and the service journal. Local files should end in `.local` or `.conf` and be readable by root.

```bash
sudo ls -la /etc/fail2ban/jail.d
sudo fail2ban-client -t
sudo journalctl -u fail2ban.service -b --no-pager
```

### The administrator is banned

Use an already-open session or provider console. Identify the jail and unban the exact address. Then correct the cause rather than permanently ignoring a broad network.

```bash
sudo fail2ban-client status sshd
sudo fail2ban-client set sshd unbanip 198.51.100.25
```

### Bans do not affect SSH

Compare the jail metadata, active SSH listener, selected ban action, effective UFW rule, and address family. A synthetic IPv4 ban does not prove that an observed IPv6 offender will produce the intended IPv6 rule.

```bash
sudo fail2ban-client status sshd
sudo ss -ltnp | grep ':2222\b'
sudo ufw status verbose
```

## Lessons learned

- Fail2Ban is a response to observed behavior, not a substitute for authentication policy.
- Select the log backend that matches the actual logging path.
- Test ban and unban actions with a reserved address before relying on them.
- Broad ignore lists hide compromised trusted networks.
- Firewall port, SSH listener, and jail port must change together.

## References

- [Fail2Ban project](https://github.com/fail2ban/fail2ban)
- [Fail2Ban jail configuration](https://github.com/fail2ban/fail2ban/blob/master/config/jail.conf)
- [fail2ban-client manual](https://manpages.ubuntu.com/manpages/resolute/en/man1/fail2ban-client.1.html)
- [jail.conf manual](https://manpages.ubuntu.com/manpages/resolute/en/man5/jail.conf.5.html)
