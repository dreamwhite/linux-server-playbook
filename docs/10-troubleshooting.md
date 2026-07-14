# 10 — Troubleshooting

## Purpose

Provide a deterministic diagnostic path for failures encountered while building and operating the Golden Linux Server baseline.

## Background

Remote server failures often cross layers. A connection refusal can originate from no listener, a host firewall rejection, a provider edge rule, a route, or the wrong address. Changing several layers at once destroys evidence and creates new failure modes.

## Engineering rationale

Troubleshoot from observed state toward configuration intent:

1. preserve the working session and capture the exact symptom;
2. decide whether failure is name resolution, routing, filtering, listening, protocol, authentication, or authorization;
3. inspect logs and effective configuration at that boundary;
4. change one responsible layer;
5. repeat the original test and a regression test.

Recovery access is preferred to speculative firewall disabling or package reinstallation. A fix is complete only when its root cause and persistence are understood.

### Diagnostic boundary model

```mermaid
flowchart TD
    S["Capture the exact symptom and preserve evidence"] --> D{"Name resolves correctly?"}
    D -- "No" --> DNS["Delegation, authority, cache, and records"]
    D -- "Yes" --> R{"Route reaches the intended address?"}
    R -- "No" --> NET["Client route, server route, and address assignment"]
    R -- "Yes" --> F{"TCP path reaches the host?"}
    F -- "No" --> FW["Provider firewall, UFW, address family, and source CIDR"]
    F -- "Yes" --> L{"Expected listener is active?"}
    L -- "No" --> UNIT["Effective configuration, unit ownership, and live sockets"]
    L -- "Yes" --> A{"Protocol authentication succeeds?"}
    A -- "No" --> AUTH["Identity, account state, permissions, and policy"]
    A -- "Yes" --> Z["Authorization or application boundary"]
    DNS --> C["Change one responsible layer"]
    NET --> C
    FW --> C
    UNIT --> C
    AUTH --> C
    Z --> C
    C --> T["Repeat the original and regression tests"]
    T --> V["Run the affected chapter validation"]
```

## Requirements

- Provider console or rescue access.
- The server inventory: address, hostname, SSH port, administrator, provider firewall, and last known change.
- Accurate timestamps and the operator's public source address.
- A second external test host when source filtering is involved.
- Permission to change only the affected server and provider resources.

## Procedure

### Triage sequence

On the client, distinguish DNS, route, TCP, host identity, and authentication failures.

```bash
dig +short server.example.com A
dig +short server.example.com AAAA
ssh -vvv production-server
```

From the provider console or a surviving session, establish current time, boot, addresses, routes, listeners, failed units, firewall state, and recent high-priority events.

```bash
date --iso-8601=seconds
uptime
ip -brief address
ip route
ip -6 route
sudo ss -lntup
systemctl --failed
sudo ufw status verbose
sudo journalctl -b -p warning..alert --no-pager
```

Use service-specific logs only after the failing boundary is known. Preserve output before restart because a restart may erase the most useful transient state.

## Validation

After any resolution:

- repeat the exact failing test;
- run the affected chapter's validation checklist;
- test the previous working path for regression;
- verify the change survives a reload or reboot when persistence was involved;
- record symptom, root cause, resolution, and prevention in the server inventory or this chapter.

Do not call an incident resolved merely because retrying once succeeds.

## Troubleshooting

### SSH still listens on port 22 after a port change

#### Symptoms

- Connection to port 2222 is refused or times out.
- Port 22 still accepts TCP connections.
- Effective daemon output may show port 2222.
- Restarting `ssh.service` does not change the listener.

#### Diagnosis

Compare daemon configuration with systemd's assembled socket and the live kernel socket table.

```bash
sudo sshd -t
sudo sshd -T | grep -E '^(port|listenaddress|addressfamily) '
sudo systemctl status ssh.socket ssh.service --no-pager
sudo systemctl cat ssh.socket
sudo systemctl show ssh.socket -p Listen
sudo ss -ltnp | grep -E ':(22|2222)\b'
sudo find /etc/systemd/system/ssh.socket.d /run/systemd/generator/ssh.socket.d -maxdepth 1 -type f -print -exec sed -n '1,120p' {} \; 2>/dev/null
```

#### Root cause

Ubuntu uses socket activation. `ssh.socket`, not the running daemon, owns the listeners. Editing `sshd_config` and restarting only `ssh.service` leaves the existing systemd socket unchanged. On Ubuntu 26.04, `sshd-socket-generator` converts global SSH listener settings during `daemon-reload`; a stale manual socket drop-in can append or replace the generated list. A manual override that adds `ListenStream=2222` without first clearing the list keeps port 22 as well.

#### Resolution

Prefer the Ubuntu 26.04 generator path: validate the SSH file, reload systemd, restart the socket, restart the daemon, and inspect live state.

```bash
sudo sshd -t
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
sudo systemctl restart ssh.service
sudo systemctl cat ssh.socket
sudo systemctl show ssh.socket -p Listen
sudo ss -ltnp | grep -E ':(22|2222)\b'
```

If an explicit override is intentionally required, it must reset the list:

```ini
[Socket]
ListenStream=
ListenStream=0.0.0.0:2222
ListenStream=[::]:2222
```

Apply it only with a current session and console access preserved.

```bash
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
sudo systemctl restart ssh.service
```

#### Lessons learned

- Inspect the component that owns the network socket.
- Effective OpenSSH configuration and the live socket table answer different questions.
- Reset list-valued systemd settings before replacing them.
- Test a new login before deleting port 22 rules.

### Docker repository update or installation fails

#### Symptoms

- APT reports `NO_PUBKEY`, invalid signature, or unreadable keyring.
- The repository has no Release file.
- `docker-ce` has no installation candidate.
- APT proposes Ubuntu's `docker.io` instead.
- Package conflicts mention containerd or runc.

#### Diagnosis

Verify the release, clock, architecture, source content, scoped key file, HTTPS access, and package origins.

```bash
grep -E '^(PRETTY_NAME|VERSION_CODENAME)=' /etc/os-release
dpkg --print-architecture
timedatectl status
sudo sed -n '1,120p' /etc/apt/sources.list.d/docker.sources
ls -l /etc/apt/keyrings/docker.asc
curl --fail --silent --show-error --head https://download.docker.com/linux/ubuntu/dists/resolute/InRelease
sudo apt update
apt-cache policy docker-ce docker.io containerd.io containerd runc
```

#### Root cause

Typical causes are a source suite copied from another Ubuntu release, a source file containing an unexpanded variable, an unreadable or wrong signing key, incorrect system time, unsupported architecture/release, interception of HTTPS, or packages from a previous runtime family.

#### Resolution

Rebuild the source definition from the running OS values using the procedure in [Docker](06-docker.md), retrieve the key only from Docker's documented HTTPS URL, remove conflicting packages only after confirming no retained workload depends on them, then refresh APT and inspect candidates before installation.

```bash
sudo apt update
apt-cache policy docker-ce docker-ce-cli containerd.io
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Never bypass signature verification or mark the repository globally trusted.

#### Lessons learned

- Repository failures are provenance failures, not annoyances to suppress.
- Derive suite and architecture from the host.
- Inspect APT candidates before installing a similarly named package.
- Runtime-package migrations require a data decision before removal.

### DNS change appears not to propagate

#### Symptoms

- The DNS panel shows the new value but clients receive the old address.
- Different recursive resolvers return different answers.
- The authoritative provider returns no record.
- The server works by IP but not by hostname.

#### Diagnosis

Trace delegation, identify authoritative servers, query one directly, then compare recursive resolvers and TTLs.

```bash
dig +trace example.com NS
dig +short example.com NS
dig @ns1.dns-provider.example server.example.com A +noall +answer
dig @1.1.1.1 server.example.com A +noall +answer
dig @8.8.8.8 server.example.com A +noall +answer
dig server.example.com AAAA +noall +answer
```

Substitute an actual authoritative nameserver. Check for an unintended AAAA record when IPv4 appears healthy but client behavior is inconsistent.

#### Root cause

Common causes are editing a non-authoritative DNS panel, recursive caches retaining the previous answer until its old TTL expires, incorrect registrar delegation, a CNAME at the wrong owner, or a broken AAAA path preferred by some clients.

#### Resolution

Correct the record at the authoritative provider. If delegation is wrong, correct it at the registrar and allow parent-zone TTLs. If the authoritative answer is already correct, stop editing and wait for the previous TTL while querying known recursive resolvers. Repair or deliberately remove a broken AAAA record only after deciding IPv6 policy.

```bash
dig +trace server.example.com A
dig +trace server.example.com AAAA
```

#### Lessons learned

- “Propagation” is usually cache expiration.
- The TTL that matters after a change is often the old one.
- Always establish authority before editing records.
- Validate both address families at DNS and service layers.

### SSH authentication fails while the port is reachable

#### Symptoms

- The TCP connection succeeds and displays an SSH banner.
- The client reports `Permission denied (publickey)`.
- The client offers many keys or the wrong key.
- One administrator works while another does not.

#### Diagnosis

On the client, inspect the resolved profile, offered identity, and key fingerprint.

```bash
ssh -G production-server | grep -E '^(hostname|user|port|identityfile|identitiesonly) '
ssh-keygen -lf ~/.ssh/id_ed25519_production_server_example_com.pub
ssh -vvv production-server
```

On the server through the console or another session, inspect effective policy, account state, permissions, key fingerprint, and the authentication journal.

```bash
sudo sshd -T -C user=admin,addr=198.51.100.25,host=server.example.com,laddr=203.0.113.10,lport=2222 | grep -E '^(pubkeyauthentication|authorizedkeysfile|authenticationmethods|allowusers|allowgroups|denyusers|denygroups) '
sudo passwd --status admin
sudo chage --list admin
sudo namei -l /home/admin/.ssh/authorized_keys
sudo ssh-keygen -lf /home/admin/.ssh/authorized_keys
sudo journalctl -u ssh.service --since '-15 minutes' --no-pager
```

#### Root cause

Frequent causes are the wrong client identity, missing `IdentitiesOnly`, incorrect username, a wrapped or mismatched public key, unsafe ownership/modes along the home path, an expired/locked account, an `Allow`/`Deny` or `Match` rule, and a key algorithm prohibited by current policy.

#### Resolution

Correct the smallest failing layer. Select the intended dedicated identity in the client profile; restore the exact public key; correct ownership and modes; or update the account/policy only when it conflicts with documented intent.

```bash
sudo chown -R admin:admin /home/admin/.ssh
sudo chmod 700 /home/admin/.ssh
sudo chmod 600 /home/admin/.ssh/authorized_keys
sudo sshd -t
sudo systemctl restart ssh.service
```

Retest in a new terminal while retaining the recovery session.

#### Lessons learned

- A reachable SSH port isolates the problem to protocol or authentication layers.
- Compare fingerprints; filenames and comments are not proof of key identity.
- OpenSSH evaluates path safety and effective conditional policy.
- Verbose client output plus server journal usually identifies the rejected step.

### Firewall change causes a lockout or unexpected exposure

#### Symptoms

- SSH works in an existing session but new sessions time out.
- The service listens locally but is unreachable externally.
- A port is reachable despite UFW deny policy.
- IPv4 and IPv6 tests disagree.

#### Diagnosis

Use the console or existing session. Compare listeners, UFW rules, kernel logs, Docker publications, addresses, and provider firewall attachment. Test from an external source.

```bash
sudo ss -lntup
sudo ufw status numbered
sudo ufw show raw
sudo journalctl -k --since '-15 minutes' | grep 'UFW'
docker ps --format 'table {{.Names}}\t{{.Ports}}' 2>/dev/null
sudo iptables -S DOCKER-USER 2>/dev/null
ip -brief address
```

From outside:

```bash
nmap -Pn -p 22,80,443,2222 203.0.113.10
```

#### Root cause

Lockouts commonly result from enabling UFW before allowing the active SSH port, using the wrong source CIDR, deleting a numbered rule after earlier deletions shifted its number, or updating only one of the provider/host layers. Unexpected exposure often comes from Docker-published ports or an unreviewed IPv6 path.

#### Resolution

From the provider console, insert the narrow correct SSH rule, prove a new session, then remove the erroneous rule by exact specification. Correct the provider firewall in the same change. For Docker, remove or bind the publication to loopback and apply an intentional container filtering design.

```bash
sudo ufw allow proto tcp from 198.51.100.25 to any port 2222 comment 'SSH administration'
sudo ufw status numbered
```

Disable UFW only when the console recovery path cannot correct the rule incrementally. If it must be disabled, restore a deny-by-default rule set immediately and revalidate from outside.

#### Lessons learned

- Keep an existing session open until a new session succeeds.
- Rule numbers are transient; re-list before every numbered deletion.
- Host and provider firewalls form one public-access contract.
- Docker and IPv6 can create exposure not obvious from an IPv4 UFW review.

### Server fails to return after reboot

#### Symptoms

- Provider status says running but SSH and health checks fail.
- Console shows emergency mode, mount failure, or no network.
- A service works before reboot but not afterward.

#### Diagnosis

Use the console. Identify boot target, failed units, current boot errors, network state, and persistent enablement.

```bash
systemctl get-default
systemctl --failed
sudo journalctl -b -p warning..alert --no-pager
ip -brief address
ip route
sudo systemctl status ssh.socket ufw docker.service containerd.service fail2ban.service --no-pager
```

For a mount-related emergency, inspect generated mount units and block devices before editing filesystem tables.

```bash
findmnt --verify
lsblk -f
```

#### Root cause

Typical causes include a bad persistent mount, service enabled only for the current session, network configuration tied to an old interface or restored snapshot address, failed package configuration, and a socket or firewall rule that was never validated after reload.

#### Resolution

Correct the specific failed persistent configuration from the console or rescue system. Start and enable only the intended units, validate them, then reboot once more to prove persistence.

```bash
sudo systemctl enable ssh.socket docker.service containerd.service fail2ban.service
sudo systemctl daemon-reload
systemctl --failed
sudo systemctl reboot
```

#### Lessons learned

- A final controlled reboot is part of acceptance, not optional cleanup.
- Runtime success does not prove boot-time persistence.
- Console and rescue access must be tested before the server carries applications.

## Lessons learned

- Preserve evidence before restarting components.
- Diagnose the boundary first; change one layer at a time.
- Effective configuration, live state, and external behavior must agree.
- Use recovery access to repair the intended policy, not to bypass it permanently.
- Add newly confirmed failure modes to this chapter with reproducible symptoms and validation.

## References

- [Ubuntu systemd journal tutorial](https://documentation.ubuntu.com/server/how-to/logging/use-journald/)
- [Ubuntu OpenSSH server documentation](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)
- [Ubuntu firewall documentation](https://documentation.ubuntu.com/server/how-to/security/firewalls/)
- [Docker troubleshooting](https://docs.docker.com/engine/daemon/troubleshoot/)
- [BIND 9 `dig` manual](https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility)
