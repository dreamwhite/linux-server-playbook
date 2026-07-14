# 02 — Provider Notes

## Purpose

Identify infrastructure controls that exist outside the guest operating system and define how they support—but do not replace—the rest of this playbook.

## Background

A cloud VPS is a virtual machine whose compute, storage, console, network edges, and lifecycle are controlled by a provider. The guest can be perfectly configured and still be unreachable because of a provider firewall, wrong public address, failed virtual disk, or account-level incident. Conversely, an open provider edge can expose a service that the operator assumed was private.

Provider-specific instructions are supplementary. Chapters 01 and 03–10 remain understandable and executable on any provider that offers Ubuntu 26.04 LTS, console recovery, and ordinary IP connectivity.

## Engineering rationale

Use two independent control planes:

- the provider plane for instance lifecycle, coarse ingress filtering, address assignment, snapshots, and out-of-band recovery;
- the Ubuntu guest for users, SSH policy, host firewall, packages, services, and logs.

Mirrored provider and host firewall rules provide defense in depth. They also create a consistency obligation: every intended port change must be applied and validated at both layers.

### Control-plane model

```mermaid
flowchart LR
    O["External operator"] --> E["Provider network edge"]
    E --> P["Provider firewall"]
    P --> G["Ubuntu guest network"]
    G --> U["UFW policy"]
    U --> L["Live service listener"]
    C["Provider console"] -. "out-of-band access" .-> G
    R["Provider rescue system"] -. "mount and repair guest disk" .-> G
    E --> A["Address assignment"]
    S["Snapshot or backup"] -. "restore path" .-> G
```

Snapshots are taken at stable milestones and before high-risk changes, but they are not backups. A snapshot shares the provider's administrative and failure domain, may be crash-consistent rather than application-consistent, and is useful only if restoration has been tested.

## Requirements

- Access to the provider account with multi-factor authentication enabled.
- Provider console or serial console access tested before SSH hardening.
- A documented region, plan, image, address family, and backup policy.
- A provider firewall or security-group equivalent.
- Control of reverse DNS when required.

## Procedure

### Provider-agnostic concepts

**Cloud VPS** — A virtual machine with dedicated guest administration and provider-managed physical infrastructure. Shared CPU plans are suitable for bursty general workloads; sustained CPU or I/O requirements need an appropriate plan, not operating-system tuning alone.

**Public IP** — An internet-routable address. Record both IPv4 and IPv6. IPv6 is not automatically protected by IPv4 rules; every security control must cover both families.

**Private IP** — An address reachable only within a provider virtual network or peered network. Private does not mean authenticated. Apply service authentication and least-privilege network rules.

**DNS** — Forward DNS is normally managed at an authoritative DNS provider and maps names to targets. It is not coupled automatically to instance lifecycle unless automation makes it so.

**Reverse DNS** — A PTR record controlled by the address owner, normally the VPS provider. It maps an address to a name. For mail systems, forward-confirmed reverse DNS is commonly required; mail deployment remains outside this playbook.

**Provider firewall** — A network-edge filter applied before packets reach Ubuntu. Use explicit inbound rules and cover IPv4 and IPv6. Keep the host firewall enabled because provider policy can be detached or changed independently.

**Recovery console** — Out-of-band terminal access that does not depend on guest SSH or UFW. Test keyboard input and login before remote-access changes.

**Rescue mode** — A temporary recovery operating system used to mount and repair an unbootable or unreachable guest disk. Document how the provider exposes disks and whether encryption keys are required.

**Floating or reserved IP** — An address that can be reassigned between instances. It supports replacement and failover but does not by itself provide health checks or state replication.

**Volumes** — Provider-managed block devices independent of the boot disk. Define filesystem, mount options, ownership, backup, and failure behavior in the workload design. Do not assume a volume is backed up with the instance.

**Backups** — Scheduled provider-managed restore points. Verify retention, included disks, regional scope, encryption, and restore procedure. Keep independent backups for data that cannot be recreated.

**Snapshots** — Operator-triggered point-in-time images, best used before risky changes and as known build milestones. Name them with server, state, and date. Delete obsolete snapshots under a retention policy.

### Preflight checklist for any provider

1. Enable account MFA and restrict API credentials.
2. Choose the required region based on latency, regulation, and service availability.
3. Select the official Ubuntu 26.04 LTS 64-bit image, not a marketplace stack.
4. Import the public half of the dedicated server key.
5. Choose a plan with measured headroom for the intended workloads.
6. Enable IPv6 only when all controls and monitoring cover it.
7. Attach a default-deny provider firewall that initially permits SSH from the operator's trusted source.
8. Enable backups according to the data recovery objective.
9. Set a stable hostname and descriptive provider label.
10. Deploy, record assigned addresses, and test console access.
11. Complete [server preparation](01-server-preparation.md).
12. Create a snapshot after the complete Golden Server validation, before applications are added.

### Vultr appendix

Vultr's interface changes independently of this repository. The current workflow is under **Products → Compute → Deploy**.

#### Create the instance

1. Choose **Shared CPU** unless workload measurements justify another compute class.
2. Select the region and plan.
3. Under **Configure Software**, choose **Operating System** and the official Ubuntu 26.04 LTS image. Do not choose a Marketplace application.
4. Under **Server Settings**, attach the imported SSH public key and the firewall group.
5. Set an FQDN-style server hostname and a human-readable label.
6. Under connectivity, enable public IPv4. Enable public IPv6 only when it is intentionally supported.
7. Consider automatic backups. A backup plan is separate from snapshots.
8. Deploy and wait until the instance and cloud-init have completed initialization.

Vultr also offers **Limited User Login**, which creates a sudo-capable `linuxuser`. If it is selected, document that choice and adapt the user-management chapter rather than creating a duplicate administrator.

#### Import an SSH key

Generate the key locally as described in the SSH chapter. In the Vultr console, add only the `.pub` content under the account's SSH keys, give it a server/environment-specific label, and select it during deployment. Never upload the private key.

```bash
cat ~/.ssh/id_ed25519_production_server_example_com.pub
```

#### Configure the Vultr Firewall

Create a firewall group with no broad inbound access. Initially allow the current SSH port only from the operator's trusted IPv4 and IPv6 source ranges. Before changing SSH to port `2222`, add that TCP rule at Vultr first. Keep port 22 temporarily, validate the new path, then remove the port 22 rule.

Add TCP 80 and 443 only when a deployed reverse proxy is ready to accept them. Do not expose Docker application ports directly as a convenience.

#### Take a snapshot

After the complete validation passes, stop or quiesce write-heavy workloads when applicable, then open the instance's **Snapshots** area and create a clearly named snapshot. For this project-independent baseline, use a name such as `golden-ubuntu-26.04-YYYY-MM-DD`. A snapshot used to create another instance does not guarantee retention of the original IP address.

#### Configure DNS and reverse DNS

Vultr DNS is optional. If it is authoritative for the domain, create the records described in [DNS](08-dns.md) and ensure the registrar delegates to Vultr's nameservers. Managing records in a panel that is not authoritative has no effect.

Reverse DNS is configured on the instance's public network settings for each IPv4 or IPv6 address. Set the PTR to the server FQDN only after forward DNS points that name back to the same address.

```bash
dig +short server.example.com A
dig +short server.example.com AAAA
dig +short -x 203.0.113.10
```

## Validation

- Account MFA is enabled and API credentials follow least privilege.
- Instance region, plan, image, and addresses match the inventory.
- Console access works without SSH.
- Provider firewall attachment and rules are verified for both address families.
- Backups show successful restore points under the intended retention policy.
- A Golden Server snapshot exists and has a recorded restore test date.
- Forward and reverse DNS are consistent when reverse DNS is used.

From an external trusted system, confirm intended ports; substitute the real address and port list.

```bash
nmap -Pn -p 22,80,443,2222 203.0.113.10
```

## Troubleshooting

### Host is reachable in the console but not over SSH

Compare the instance address, provider firewall attachment, source CIDR, address family, and host UFW rules. A correct rule attached to the wrong instance or firewall group is a common failure.

### Snapshot restore boots without networking

Use the console and inspect the restored network configuration. Images restored to a new virtual NIC or address may retain stale static settings. Restore provider DHCP conventions before retrying.

### DNS panel changes have no effect

Query the domain's NS records. The registrar may delegate the zone elsewhere, making the edited panel non-authoritative.

```bash
dig +short example.com NS
dig @ns1.example-dns.invalid server.example.com A
```

Use a real authoritative nameserver in the second command.

## Lessons learned

- Test out-of-band access before depending on it.
- Provider and host firewalls must be changed as one transaction.
- Public IPv6 is a separate exposure path, not an extension of IPv4 policy.
- Snapshots make rollback convenient but do not satisfy an independent backup requirement.
- Provider labels are inventory metadata; the guest hostname remains the operating-system identity.

## References

- [Vultr Cloud Compute provisioning](https://docs.vultr.com/products/compute/instances/cloud-compute/provisioning)
- [Vultr Cloud Compute](https://docs.vultr.com/products/compute/instances/cloud-compute)
- [Vultr snapshots](https://docs.vultr.com/products/storage/snapshots)
- [Vultr backups](https://docs.vultr.com/products/storage/backups)
- [Vultr DNS](https://docs.vultr.com/products/network/dns)
- [Vultr reverse DNS](https://docs.vultr.com/products/network/dns/management/configure-rdns)
