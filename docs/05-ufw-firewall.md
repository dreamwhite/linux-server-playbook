# 05 — UFW Firewall

## Purpose

Apply a deny-by-default host firewall that exposes only intentionally approved services.

## Background

Ubuntu's Uncomplicated Firewall (UFW) is a host-level interface to Linux packet filtering. The provider firewall rejects traffic at the cloud edge; UFW enforces policy on the guest even if the provider policy is detached, misapplied, or bypassed by private-network traffic.

UFW is initially disabled on a standard image. Enabling it remotely without first permitting the active SSH path can lock out the operator.

## Engineering rationale

The baseline denies unsolicited incoming connections, allows outgoing connections, and denies routed traffic. Established replies remain possible through stateful filtering. Only SSH is mandatory for a newly prepared Golden Server. HTTP and HTTPS are documented here but opened only when a reverse proxy or application gateway is actually ready.

Opening unused ports is discouraged because a firewall rule is a standing authorization. A service installed later may become reachable without a deliberate exposure review, and empty ports provide no current operational benefit.

Provider and host firewalls intentionally overlap. Their rules must describe the same public contract, while UFW may additionally restrict traffic arriving over private interfaces.

### Ingress and container exposure model

```mermaid
flowchart LR
    I["Internet client"] --> P["Provider firewall"]
    P --> N["Ubuntu packet-filtering path"]
    N --> U["UFW host policy"]
    U --> H["Host service listener"]
    N --> D["Docker-managed NAT and filter rules"]
    D --> C["Published container port"]
    C --> W["Container workload"]
    L["Loopback publication"] --> C
    X["External validation"] -. "tests actual reachability" .-> H
    X -. "tests actual reachability" .-> C
```

A published Docker port follows Docker-managed packet-filter rules and must be
reviewed separately from an ordinary host listener. Binding a publication to
loopback changes the exposure boundary but does not replace an application
network policy.

## Requirements

- SSH hardening is complete and a fresh login on port `2222` works.
- The current SSH session remains open.
- Provider console access works.
- The provider firewall already permits the intended SSH port from the trusted source.
- IPv6 intent is explicit; if the server has public IPv6, UFW must manage it.

## Procedure

### 1. Inspect current state

```bash
sudo ufw status verbose
sudo ufw show raw
sudo ss -lntup
grep '^IPV6=' /etc/default/ufw
```

For a dual-stack server, `/etc/default/ufw` must contain:

```ini
IPV6=yes
```

If that value changes, reload UFW only after all required IPv6 rules are defined and console access is available.

### 2. Establish default policy

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw default deny routed
```

The routed default is relevant when containers or network forwarding are introduced. Docker manages additional packet-filter rules and requires separate review in the next chapter.

### 3. Permit SSH before enabling UFW

For a fixed operator address, prefer a source-restricted rule. Substitute the real trusted address or CIDR.

```bash
sudo ufw allow proto tcp from 198.51.100.25 to any port 2222 comment 'SSH administration'
```

For a dual-stack administration source, add the corresponding IPv6 source rule explicitly. An IPv4 CIDR rule does not authorize an IPv6 client.

```bash
sudo ufw allow proto tcp from 2001:db8::25 to any port 2222 comment 'SSH administration IPv6'
```

When the operator source cannot be stable, use a broad rule temporarily and replace it when a VPN, bastion, or stable source is available.

```bash
sudo ufw allow 2222/tcp comment 'SSH administration'
```

Preview and inspect the rule set.

```bash
sudo ufw --dry-run enable
sudo ufw status numbered
```

### 4. Enable logging and the firewall

Low logging captures useful blocked traffic without the volume of higher levels on an internet-facing host.

```bash
sudo ufw logging low
sudo ufw enable
sudo ufw status verbose
```

Immediately open a new SSH session from a second terminal before closing the first.

```bash
ssh production-server
```

### 5. Add HTTP and HTTPS only when used

When a public reverse proxy is installed and listening, expose standard web ports. Opening standard ports by number avoids relying on an application profile whose contents could change with a package.

```bash
sudo ufw allow 80/tcp comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'
```

If IPv6 is enabled in UFW, these non-source-specific rules cover both families. Confirm the displayed output rather than assuming.

### 6. Remove obsolete rules

List numbered rules immediately before deletion because rule numbers change after every removal.

```bash
sudo ufw status numbered
sudo ufw delete 1
sudo ufw status numbered
```

For an unambiguous exact rule, delete by specification.

```bash
sudo ufw delete allow 22/tcp
```

### Docker warning

Docker creates its own packet-filter and NAT rules. A container port published on all interfaces can be reachable even when UFW's incoming policy would appear to deny it. UFW status is therefore not sufficient evidence for Docker exposure.

Bind private application ports to loopback when only a host reverse proxy needs them, or design explicit filtering in the `DOCKER-USER` chain and test from outside. The application deployment standard must own those rules.

```bash
docker run --publish 127.0.0.1:8080:80 IMAGE
```

`IMAGE` is a placeholder; do not run this example until an approved application image is selected.

## Validation

```bash
sudo ufw status verbose
sudo ufw status numbered
sudo ufw show raw
sudo ss -lntup
sudo journalctl -k --since '-30 minutes' | grep 'UFW'
```

From an external trusted system:

```bash
nmap -Pn -p 22,80,443,2222 203.0.113.10
ssh production-server
```

From an external untrusted source, when source-restricted SSH is used, confirm port 2222 is filtered. Test IPv4 and IPv6 separately.

Expected state:

- UFW is active with deny incoming, allow outgoing, and deny routed defaults.
- SSH on 2222 is reachable only from the approved source policy.
- Port 22 is not allowed.
- Ports 80 and 443 are allowed only when a public service requires them.
- IPv4 and IPv6 produce the intended results.
- Provider firewall rules match the public UFW contract.

## Troubleshooting

### SSH stops working after UFW is enabled

Keep the original connection open. Check whether the rule uses the correct new port, source address, and IP family. If access is already lost, use the provider console to add the correct rule; disabling the entire firewall should be a last-resort recovery action followed by immediate correction.

```bash
sudo ufw status numbered
sudo ufw allow 2222/tcp comment 'SSH recovery'
```

### A supposedly blocked Docker port is reachable

Inspect Docker's published ports and the effective packet-filter rules. This is expected behavior when Docker has installed forwarding/NAT rules.

```bash
docker ps --format 'table {{.Names}}\t{{.Ports}}'
sudo iptables -S DOCKER-USER
sudo iptables -t nat -S DOCKER
```

Remove the publication or bind it to loopback, then implement and externally verify an intentional Docker filtering policy.

### IPv6 is exposed differently from IPv4

Confirm public IPv6 assignment, UFW IPv6 management, provider IPv6 rules, and IPv6 listeners. Do not solve the mismatch by disabling IPv6 unless the server's design explicitly excludes it.

```bash
ip -6 address show scope global
grep '^IPV6=' /etc/default/ufw
sudo ufw status verbose
sudo ss -lntup6
```

## Lessons learned

- Allow and test the new SSH path before enabling or tightening a firewall.
- A provider firewall does not remove the need for a host firewall.
- IPv4 and IPv6 require separate external tests.
- An allowed port should correspond to an identified, monitored service.
- UFW output alone does not describe Docker-published exposure.

## References

- [Ubuntu firewall documentation](https://documentation.ubuntu.com/server/how-to/security/firewalls/)
- [UFW manual](https://manpages.ubuntu.com/manpages/resolute/en/man8/ufw.8.html)
- [Docker packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
- [Docker and UFW](https://docs.docker.com/engine/network/packet-filtering-firewalls/#docker-and-ufw)
