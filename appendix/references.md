# Appendix — References

## Purpose

Maintain the primary-source catalog used to verify commands, package behavior, engineering decisions, and provider-specific guidance in this playbook.

## Background

Linux administration guidance ages at different rates. Protocol RFCs are stable; provider interfaces, supported Ubuntu releases, package layouts, and vendor repository instructions change frequently. Links alone do not make a statement current, so each new Ubuntu LTS baseline must be checked against the live source and actual packages.

## Engineering rationale

The reference hierarchy is:

1. Ubuntu release notes, package contents, source, and official Server documentation for Ubuntu behavior;
2. upstream vendor documentation for vendor repositories and products;
3. protocol RFCs and upstream manuals for standards;
4. provider product documentation for control-plane steps;
5. community discussions only when they explain a historical implementation detail, corroborated by current package behavior.

This prevents a search result, blog post, or older LTS procedure from silently becoming the server standard.

## Requirements

- Internet access to review current documentation.
- The target Ubuntu release and package version.
- A documented review date.
- Direct package inspection when documentation and runtime behavior disagree.

The references below were reviewed for the Ubuntu 26.04 baseline on 2026-07-14.

## Procedure

### Ubuntu 26.04 and system administration

- [Ubuntu 26.04 LTS release notes](https://documentation.ubuntu.com/release-notes/26.04/)
- [Ubuntu 26.04 summary for LTS users](https://documentation.ubuntu.com/release-notes/26.04/summary-for-lts-users/)
- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)
- [Package management](https://documentation.ubuntu.com/server/how-to/software/package-management/)
- [Automatic updates](https://documentation.ubuntu.com/server/how-to/software/automatic-updates/)
- [Security suggestions](https://documentation.ubuntu.com/server/explanation/security/security_suggestions/)
- [Time synchronization](https://documentation.ubuntu.com/server/explanation/networking/about-time-synchronisation/)
- [Ubuntu 26.04 manual pages](https://manpages.ubuntu.com/manpages/resolute/)
- [cloud-init documentation](https://docs.cloud-init.io/)

### OpenSSH and systemd

- [Ubuntu OpenSSH server documentation](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)
- [Ubuntu 26.04 `openssh-server` package](https://packages.ubuntu.com/resolute/openssh-server)
- [Ubuntu 26.04 `openssh-server` file list](https://packages.ubuntu.com/resolute/amd64/openssh-server/filelist)
- [Ubuntu OpenSSH source package](https://code.launchpad.net/ubuntu/+source/openssh)
- [Ubuntu socket-activation implementation history](https://discourse.ubuntu.com/t/sshd-now-uses-socket-based-activation-ubuntu-22-10-and-later/30189)
- [OpenSSH manuals](https://www.openssh.com/manual.html)
- [sshd manual](https://manpages.ubuntu.com/manpages/resolute/en/man8/sshd.8.html)
- [sshd_config manual](https://manpages.ubuntu.com/manpages/resolute/en/man5/sshd_config.5.html)
- [systemd.socket manual](https://manpages.ubuntu.com/manpages/resolute/en/man5/systemd.socket.5.html)
- [systemd.unit manual](https://manpages.ubuntu.com/manpages/resolute/en/man5/systemd.unit.5.html)

The Ubuntu 26.04 source package is authoritative for the shipped `ssh.socket`, `ssh.service`, `sshd-socket-generator`, README, and package tests. It is the source to inspect when future package updates change listener behavior.

### Firewall and abuse response

- [Ubuntu firewall documentation](https://documentation.ubuntu.com/server/how-to/security/firewalls/)
- [UFW manual](https://manpages.ubuntu.com/manpages/resolute/en/man8/ufw.8.html)
- [Netfilter documentation](https://www.netfilter.org/documentation/)
- [Fail2Ban project](https://github.com/fail2ban/fail2ban)
- [Fail2Ban jail defaults](https://github.com/fail2ban/fail2ban/blob/master/config/jail.conf)
- [fail2ban-client manual](https://manpages.ubuntu.com/manpages/resolute/en/man1/fail2ban-client.1.html)
- [jail.conf manual](https://manpages.ubuntu.com/manpages/resolute/en/man5/jail.conf.5.html)

### Docker

- [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Docker Linux post-installation](https://docs.docker.com/engine/install/linux-postinstall/)
- [Docker Compose plugin](https://docs.docker.com/compose/install/linux/)
- [Docker packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
- [Docker daemon attack surface](https://docs.docker.com/engine/security/#docker-daemon-attack-surface)
- [Docker daemon troubleshooting](https://docs.docker.com/engine/daemon/troubleshoot/)

Docker's support matrix and repository instructions are checked at build time. The repository must explicitly list Ubuntu 26.04 Resolute before this playbook is used on that release.

### DNS

- [RFC 1034 — Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 — Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 1912 — Common DNS Operational and Configuration Errors](https://www.rfc-editor.org/rfc/rfc1912)
- [BIND 9 Administrator Reference Manual](https://bind9.readthedocs.io/)
- [IANA IPv4 special-purpose registry](https://www.iana.org/assignments/iana-ipv4-special-registry/iana-ipv4-special-registry.xhtml)
- [IANA IPv6 special-purpose registry](https://www.iana.org/assignments/iana-ipv6-special-registry/iana-ipv6-special-registry.xhtml)

### Vultr

- [Vultr Cloud Compute provisioning](https://docs.vultr.com/products/compute/instances/cloud-compute/provisioning)
- [Vultr Cloud Compute](https://docs.vultr.com/products/compute/instances/cloud-compute)
- [Vultr snapshots](https://docs.vultr.com/products/storage/snapshots)
- [Vultr snapshot restoration](https://docs.vultr.com/products/storage/snapshots/management/restore)
- [Vultr backups](https://docs.vultr.com/products/storage/backups)
- [Vultr DNS](https://docs.vultr.com/products/network/dns)
- [Vultr reverse DNS](https://docs.vultr.com/products/network/dns/management/configure-rdns)

### Maintenance process

Before changing the baseline Ubuntu LTS or after a material vendor change:

1. Re-read release notes and support matrices.
2. Provision a disposable server from the exact intended image.
3. Inspect package-owned units, generators, defaults, and source definitions.
4. Execute every chapter and validation check.
5. Restore the resulting snapshot to a new instance and validate it.
6. Update rationale, commands, troubleshooting, and the review date together.

## Validation

A reference is acceptable when it is reachable, supports the adjacent claim, applies to Ubuntu 26.04 or is explicitly version-independent, and is more authoritative than available alternatives. Commands copied from a source are still tested on a disposable server before adoption.

Check repository links periodically with a Markdown link checker, but review redirects and content manually; an HTTP success does not prove the page still supports the statement.

## Troubleshooting

### A link has moved

Search the same official domain for the current canonical page, update all occurrences, and verify the content rather than preserving a redirect indefinitely.

### Official documentation conflicts with the server

Record the exact package version. Inspect package files, changelog, source, and effective runtime state. Prefer shipped behavior for immediate diagnosis, then determine whether the difference is a documentation lag, local override, provider image customization, or package defect.

### A provider interface no longer matches the steps

Use the provider's current product documentation and retain the conceptual requirement. Update UI labels without making provider-specific controls prerequisites for the provider-independent chapters.

## Lessons learned

- Version labels and review dates are part of maintainable documentation.
- Official documentation can lag a package update; package contents and live state resolve the immediate behavior.
- Provider UI steps should remain supplementary to stable engineering concepts.
- A source must support the claim beside it, not merely discuss the same product.
- Revalidate the entire build when adopting a new LTS baseline.

## References

This document is the consolidated reference catalog. Chapter-level reference sections intentionally repeat the most relevant primary sources so each operational document remains useful when read independently.
