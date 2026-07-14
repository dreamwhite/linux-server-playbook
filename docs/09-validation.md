# 09 — Validation

## Purpose

Provide repeatable acceptance checks for every playbook chapter and a single evidence-based definition of a completed Golden Linux Server.

## Background

Configuration intent is not runtime state. A file can be correct while an old daemon remains active; a local listener can exist behind a closed provider firewall; a DNS answer can be correct at the authoritative server while clients retain cached data. Validation must cross those boundaries.

## Engineering rationale

Every checklist item has an observable result. The standard uses three viewpoints:

- **control plane:** provider settings, DNS authority, backup and console state;
- **host:** effective configuration, services, sockets, firewall, logs, packages;
- **external client:** real reachability over IPv4 and IPv6 from intended and unintended sources.

Evidence is recorded with the server inventory. Secrets, private keys, password hashes, API tokens, and complete environment dumps are never attached to validation records.

### Evidence model

```mermaid
flowchart LR
    C["Control-plane evidence"] --> E["Timestamped validation record"]
    H["Host effective and live state"] --> E
    X["External positive and negative tests"] --> E
    E --> Q{"All chapter criteria proven?"}
    Q -- "No" --> R["Resolve or approve a time-bounded exception"]
    R --> E
    Q -- "Yes" --> B["Controlled reboot"]
    B --> P["Persistence checks"]
    P --> G["Golden Server acceptance"]
    G --> S["Named baseline snapshot"]
```

Agreement across all three viewpoints is required. A correct file, a healthy
local service, or a successful external connection proves only one boundary.

## Requirements

- All prior chapters have been executed in order.
- A privileged session and a separate external test workstation are available.
- Provider console access is available during negative network tests.
- The real server values have replaced documentation examples.
- The operator has a timestamped evidence location with restricted access.

## Procedure

Run every chapter checklist. Mark an item complete only after observing the stated result. Record exceptions with owner, rationale, compensating control, and review date. A checklist with unexplained exceptions does not define a Golden Server.

Capture a compact host report. Review it before storing because logs and network output may disclose operational metadata.

```bash
date --iso-8601=seconds
hostnamectl status
grep -E '^(PRETTY_NAME|VERSION_CODENAME)=' /etc/os-release
uname -r
systemctl --failed
sudo ss -lntup
sudo ufw status verbose
```

### Chapter 01 — Server preparation checklist

- [ ] Provider inventory records instance ID, image, region, plan, IPv4, IPv6, and creation date.
- [ ] Ubuntu reports version 26.04 LTS and codename `resolute`.
- [ ] APT index refresh completes without repository or signature errors.
- [ ] No unexpected package upgrade remains.
- [ ] No reboot marker remains after the initial reboot.
- [ ] Automatic update timers are enabled and recent runs contain no unresolved error.
- [ ] The running kernel is the intended installed kernel.
- [ ] Static hostname is the approved FQDN and timezone is UTC.
- [ ] Chrony reports synchronized time and usable sources.
- [ ] IPv4, optional IPv6, DNS resolution, and HTTPS egress work.
- [ ] No unexpected systemd unit is failed.

```bash
grep -E '^(PRETTY_NAME|VERSION_CODENAME)=' /etc/os-release
sudo apt update
apt list --upgradable
test ! -e /run/reboot-required
systemctl is-enabled apt-daily.timer apt-daily-upgrade.timer
uname -r
hostnamectl --static
timedatectl show -p Timezone -p NTPSynchronized
chronyc tracking
systemctl --failed
```

### Chapter 02 — Provider checklist

- [ ] Provider account MFA is enabled.
- [ ] API credentials are absent or least-privileged and inventoried.
- [ ] The official Ubuntu 26.04 LTS image was used.
- [ ] Provider console login is proven.
- [ ] Provider firewall is attached to the correct instance.
- [ ] Provider ingress permits only the intended public contract for IPv4 and IPv6.
- [ ] Automatic backup status and retention meet the recovery objective.
- [ ] A post-validation Golden Server snapshot exists.
- [ ] Snapshot restoration has a recorded test or scheduled test date.
- [ ] Reverse DNS is intentional and correct when used.

Validate public exposure from outside the provider network.

```bash
nmap -Pn -p 22,80,443,2222 203.0.113.10
```

### Chapter 03 — User-management checklist

- [ ] Every human administrator has a separate named account.
- [ ] The approved administrator belongs to `sudo` and no unexplained account does.
- [ ] Only `root` has UID 0.
- [ ] The root password is locked.
- [ ] Root has no undocumented authorized key.
- [ ] Administrator SSH directory and file ownership are correct.
- [ ] A fresh administrator login and password-protected sudo elevation succeed.
- [ ] Account removal and break-glass ownership are recorded.

```bash
getent group sudo
awk -F: '$3 == 0 { print $1 }' /etc/passwd
sudo passwd --status root
sudo find /root/.ssh /home/admin/.ssh -maxdepth 1 -type f -ls 2>/dev/null
sudo stat -c '%U:%G %a %n' /home/admin /home/admin/.ssh /home/admin/.ssh/authorized_keys
sudo -l -U admin
```

### Chapter 04 — SSH-hardening checklist

- [ ] A unique passphrase-protected Ed25519 key exists for this server and environment.
- [ ] The private key exists only in approved client storage; only its public key is on the server.
- [ ] OpenSSH configuration passes syntax validation.
- [ ] Effective policy has key-only authentication, no remote root login, three maximum authentication attempts, and no X11 forwarding.
- [ ] The final port is 2222 or the documented alternative.
- [ ] `ssh.socket` listens only on intended addresses and the final port.
- [ ] IPv4 and IPv6 listeners match published DNS and firewall policy.
- [ ] A fresh external key login and sudo elevation succeed.
- [ ] A forced password-only login fails.
- [ ] Port 22 fails externally and is absent from both firewalls.
- [ ] Provider console remains usable.

```bash
sudo sshd -t
sudo sshd -T | grep -E '^(port|permitrootlogin|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|authenticationmethods|maxauthtries|x11forwarding) '
sudo systemctl cat ssh.socket
sudo systemctl show ssh.socket -p Listen -p ActiveState -p SubState
sudo ss -ltnp | grep -E ':(22|2222)\b'
```

From the workstation:

```bash
ssh production-server
ssh -p 2222 -o PubkeyAuthentication=no -o PreferredAuthentications=password,keyboard-interactive admin@203.0.113.10
ssh -p 22 -o ConnectTimeout=5 admin@203.0.113.10
```

The last two checks must fail for the expected reasons.

### Chapter 05 — UFW checklist

- [ ] UFW is active.
- [ ] Default incoming and routed policies deny; outgoing policy allows.
- [ ] The SSH rule uses the final port and intended source restriction.
- [ ] No port 22 rule remains.
- [ ] HTTP and HTTPS are allowed only when a public listener requires them.
- [ ] IPv6 policy is active when public IPv6 exists.
- [ ] Kernel logs show no unexpected firewall errors.
- [ ] External scans from trusted and untrusted sources match policy.

```bash
sudo ufw status verbose
sudo ufw status numbered
grep '^IPV6=' /etc/default/ufw
sudo journalctl -k --since today | grep 'UFW'
```

### Chapter 06 — Docker checklist

- [ ] Docker APT source uses HTTPS, suite `resolute`, stable component, and a scoped keyring.
- [ ] Package candidates come from Docker's official repository.
- [ ] `docker.io` and conflicting runtimes are absent.
- [ ] Engine and containerd are enabled and active.
- [ ] Docker Engine, Compose, and Buildx report versions.
- [ ] The trusted administrator is intentionally in the root-equivalent Docker group.
- [ ] Docker socket permissions have not been loosened.
- [ ] `hello-world` runs and is removed successfully.
- [ ] No application container or unexpected published port remains.
- [ ] The Docker/UFW exposure model is recorded for future applications.

```bash
apt-cache policy docker-ce docker-ce-cli containerd.io
dpkg-query -W -f='${binary:Package}\t${Version}\n' docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl is-enabled docker.service containerd.service
systemctl is-active docker.service containerd.service
docker version
docker compose version
docker buildx version
docker run --rm hello-world
docker ps --all
docker ps --format 'table {{.Names}}\t{{.Ports}}'
stat -c '%U:%G %a %n' /var/run/docker.sock
```

### Chapter 07 — Fail2Ban checklist

- [ ] Configuration validation succeeds.
- [ ] Fail2Ban is enabled and active.
- [ ] Only intended jails are enabled.
- [ ] The SSH jail uses port 2222 and the systemd backend.
- [ ] Thresholds and ban duration match policy.
- [ ] A synthetic reserved-address ban appears in UFW and can be removed.
- [ ] The administrator address is not banned or broadly ignored.
- [ ] Recent service logs contain no backend or action error.

```bash
sudo fail2ban-client -t
sudo fail2ban-client ping
sudo fail2ban-client status
sudo fail2ban-client status sshd
sudo journalctl -u fail2ban.service --since today --no-pager
sudo ufw status numbered
```

### Chapter 08 — DNS checklist

- [ ] Parent-zone delegation names the intended authoritative provider.
- [ ] A record contains the current public IPv4 address.
- [ ] AAAA is absent unless the full IPv6 service path is validated.
- [ ] TTL matches the normal or explicitly documented migration value.
- [ ] CNAME, MX, and TXT records have no owner-name conflicts.
- [ ] Independent recursive resolvers return the intended answers after cache expiry.
- [ ] PTR is correct and forward-confirmed when reverse DNS is used.
- [ ] Every published address family reaches the intended service.

```bash
dig +short example.com NS
dig server.example.com A +noall +answer
dig server.example.com AAAA +noall +answer
dig @1.1.1.1 server.example.com A +noall +answer
dig @8.8.8.8 server.example.com A +noall +answer
dig -x 203.0.113.10 +noall +answer
```

### Chapter 10 — Recovery and troubleshooting readiness checklist

- [ ] Provider console access has been tested after hardening.
- [ ] Rescue-mode disk access procedure is linked in inventory.
- [ ] At least one person can locate SSH, UFW, Docker, Fail2Ban, and boot logs.
- [ ] The current SSH port and both firewall locations are recorded.
- [ ] Snapshot and backup restore responsibilities are assigned.
- [ ] No unresolved warning from the troubleshooting chapter applies to this host.

### Complete Golden Server checklist

- [ ] Every chapter checklist above is complete or has an approved, time-bounded exception.
- [ ] The server is fully updated and has booted the intended kernel.
- [ ] Named key-only administration and sudo are proven.
- [ ] Root and port 22 cannot be used remotely.
- [ ] Provider and UFW ingress match and expose no unnecessary port.
- [ ] Docker is official, functional, and has no deployed application.
- [ ] Fail2Ban observes and can ban SSH abuse.
- [ ] DNS accurately describes every published network path.
- [ ] Console, backup, snapshot, and recovery information is current.
- [ ] Validation evidence is timestamped and stored without secrets.
- [ ] A snapshot named as the validated Ubuntu 26.04 Golden baseline has been created.

## Validation

The validation chapter succeeds when all checklists are complete, negative tests fail for the intended reason, external results agree with host and provider state, and the operator can reconnect after a controlled reboot.

Perform the final reboot before creating the Golden snapshot.

```bash
sudo systemctl reboot
```

After reconnecting:

```bash
uptime
systemctl --failed
sudo systemctl is-active ssh.socket docker.service containerd.service fail2ban.service
sudo ufw status verbose
sudo ss -lntup
docker run --rm hello-world
sudo fail2ban-client status sshd
```

## Troubleshooting

If control-plane, host, and external evidence disagree, do not average the results. Identify the boundary:

- correct file, wrong effective value: include order or override problem;
- correct effective value, wrong live state: reload or restart problem;
- correct host listener, failed external test: host/provider firewall, routing, or address problem;
- correct authoritative DNS, wrong recursive result: delegation or cached-answer problem.

Use [Troubleshooting](10-troubleshooting.md) and retain the failed output before applying a fix.

## Lessons learned

- Negative tests are first-class evidence: old ports and password paths must be proven closed.
- A reboot is the simplest test of persistence.
- External validation catches control-plane and address-family gaps that host checks cannot.
- Evidence should be sufficient to reproduce a conclusion without collecting secrets.
- A server is Golden at a recorded point in time; patching and configuration changes require renewed validation.

## References

- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)
- [OpenSCAP concepts](https://www.open-scap.org/features/standards/)
- [Nmap reference guide](https://nmap.org/book/man.html)
- [Consolidated references](../appendix/references.md)
