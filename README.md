# Personal Linux Server Playbook

## Purpose

This repository records a personal engineering standard for turning a newly provisioned Ubuntu 26.04 LTS server into a **Golden Linux Server**. It is an operational runbook for experienced engineers, not a Linux tutorial and not an application deployment guide.

A Golden Server is:

- updated;
- hardened;
- reproducible;
- Docker-ready;
- production-ready;
- independent of any application or project.

Application deployment, reverse-proxy configuration, databases, observability stacks, and project secrets are intentionally outside scope.

## Background

Production server preparation is a sequence of coupled changes. An SSH port change affects the host firewall, the provider firewall, Fail2Ban, client configuration, and the validation plan. Treating those changes as isolated commands creates configuration drift and lockout risk. This playbook keeps the decisions, safe execution order, validation evidence, and recovery paths together.

## Engineering rationale

The standard favors:

- Ubuntu LTS images from the provider rather than custom images;
- small, reviewable configuration snippets rather than editing package-owned defaults;
- upstream repositories for components whose vendor supports that installation path;
- deny-by-default ingress and explicit exposure;
- key-only administration through a named sudo user;
- validation from both inside and outside the server;
- provider controls as a second layer, not a replacement for host controls;
- documented recovery access before risky remote changes.

The playbook is deliberately manual and explicit. Once its behavior is stable, the same decisions can be encoded in cloud-init, Ansible, or an image pipeline without losing the rationale.

## Build dependency map

The numbered chapters form one controlled build, while provider controls and
recovery remain active across the entire lifecycle.

```mermaid
flowchart TD
    P["02 Provider controls"] --> S["01 OS baseline"]
    subgraph FOUNDATION["Foundation and administrative access"]
        direction LR
        S --> U["03 Named administrator"]
        U --> H["04 SSH hardening"]
        H --> F["05 Host firewall"]
    end
    subgraph PLATFORM["Platform completion"]
        direction LR
        D["06 Docker Engine"] --> B["07 Fail2Ban"]
        B --> N["08 DNS"]
        N --> V["09 Golden Server validation"]
    end
    P --> H
    P --> F
    F --> D
    H --> B
    F --> B
    P --> V
    T["10 Troubleshooting and recovery"] -. "supports every stage" .-> S
    T -. "supports every stage" .-> V
    V --> G["Validated Golden Server snapshot"]
```

## Requirements

- A fresh 64-bit Ubuntu 26.04 LTS server.
- Provider console or recovery access.
- A workstation with OpenSSH and a secure password manager.
- Control of the server's forward DNS zone when a hostname is required.
- A maintenance window for upgrades and reboot.
- A second terminal for all SSH and firewall changes.

Replace example values such as `admin`, `server.example.com`, `203.0.113.10`, `2001:db8::10`, and port `2222` before execution. IP addresses from the documentation ranges are intentionally non-routable.

## Procedure

Read and execute the chapters in order. Do not skip validation at the end of a chapter.

1. [Server preparation](docs/01-server-preparation.md)
2. [Provider notes](docs/02-provider-notes.md)
3. [User management](docs/03-user-management.md)
4. [SSH hardening](docs/04-ssh-hardening.md)
5. [UFW firewall](docs/05-ufw-firewall.md)
6. [Docker](docs/06-docker.md)
7. [Fail2Ban](docs/07-fail2ban.md)
8. [DNS](docs/08-dns.md)
9. [Validation](docs/09-validation.md)
10. [Troubleshooting](docs/10-troubleshooting.md)

The appendices provide [useful commands](appendix/useful-commands.md) and a consolidated [reference catalog](appendix/references.md).

### Execution discipline

Before a remote-access change:

- verify that the provider console works;
- keep the current SSH session open;
- open the new firewall path before closing the old one;
- validate syntax before restarting a service or socket;
- test a new login in a second terminal;
- remove the old path only after the new path is proven.

Record the date, operator, image identifier, public addresses, hostname, chosen SSH port, and validation result in the server inventory. The repository defines the standard; the inventory records each application of it.

## Validation

A build is complete only when every item in the [Golden Server checklist](docs/09-validation.md#complete-golden-server-checklist) has evidence. A successful command without follow-up inspection is not evidence that the intended state is active.

At minimum, retain:

- the Ubuntu release and running kernel;
- pending package and reboot state;
- effective SSH configuration and listening sockets;
- UFW and provider firewall rules;
- Docker package source, versions, and test-container result;
- Fail2Ban jail state;
- forward and reverse DNS answers.

## Troubleshooting

Start with [Troubleshooting](docs/10-troubleshooting.md). Use the provider console if network access is uncertain. Do not repeatedly restart remote-access components without first inspecting effective configuration, unit dependencies, listeners, firewall state, and logs.

## Lessons learned

- Order is a security control: update first, establish a named administrator, then harden access.
- Configuration files express intent; effective configuration and live listeners prove reality.
- A snapshot is a rollback mechanism, not a tested backup.
- Changing the SSH port reduces commodity log noise but does not replace key authentication or filtering.
- Docker-published ports require separate review because they can bypass normal UFW expectations.
- The standard must evolve with each Ubuntu LTS; release notes and package behavior are revalidated before adopting a new baseline.

## References

- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)
- [Ubuntu 26.04 LTS release notes](https://documentation.ubuntu.com/release-notes/26.04/)
- [Docker Engine installation for Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [OpenSSH manuals](https://www.openssh.com/manual.html)
- [Consolidated references](appendix/references.md)

## License

This repository uses the SPDX short-form declaration
[`SPDX-License-Identifier: MIT`](LICENSE).
