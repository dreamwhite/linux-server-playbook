# 08 — DNS

## Purpose

Publish and verify provider-independent DNS records that map stable service names to the Golden Server or to external service targets.

## Background

DNS is a distributed, cached database. The authoritative provider publishes a zone; recursive resolvers cache answers for their time to live (TTL); clients query those resolvers. There is no universal “propagation complete” event. After a change, different resolvers may legitimately return old cached data until the previous TTL expires.

The registrar controls delegation through parent-zone NS records. Editing a DNS panel has no effect unless that provider is authoritative for the domain.

## Engineering rationale

Use names as stable interfaces and treat addresses as replaceable implementation details. Keep TTLs long enough to avoid needless query load and short enough to support the expected migration window. Lower a TTL before a planned move, wait at least the old TTL, make the change, validate it, then restore the normal TTL.

Publish an AAAA record only when IPv6 is configured end to end: the service listens, both firewalls allow it, monitoring tests it, and TLS covers the name. Many clients prefer IPv6; a broken AAAA record can make a healthy IPv4 service appear unreliable.

### Authority and resolution paths

```mermaid
flowchart LR
    R["Registrar"] --> P["Parent-zone delegation"]
    P --> A["Authoritative DNS provider"]
    A --> Z["Zone records and TTL"]
    Z --> C["Recursive resolver cache"]
    C --> L["Client"]
    L --> Q{"A or AAAA answer"}
    Q --> V4["Validated IPv4 service path"]
    Q --> V6["Validated IPv6 service path"]
    O["Address-owning provider"] --> PTR["Reverse DNS PTR"]
    PTR --> N["Canonical server name"]
    N -. "forward confirmation" .-> Z
```

The registrar selects authority; the authoritative provider publishes state;
recursive resolvers cache it. Editing a non-authoritative panel changes none of
these paths.

## Requirements

- Control of the registrar and authoritative DNS zone.
- The server's intended public IPv4 and, when supported, IPv6 addresses.
- The canonical server FQDN.
- A chosen normal TTL; this playbook uses 3600 seconds as an example.
- `dig`, provided by `bind9-dnsutils` on Ubuntu 26.04.

Install the query tools on the administration workstation or server when needed.

```bash
sudo apt update
sudo apt install bind9-dnsutils
```

## Procedure

### 1. Confirm authoritative delegation

```bash
dig +short example.com NS
dig example.com SOA
dig +trace example.com NS
```

Make changes only in the provider named by the active delegation, or deliberately update the registrar delegation first.

### 2. Understand the record types

**A** maps a name to one IPv4 address.

```dns
server.example.com. 3600 IN A 203.0.113.10
```

**AAAA** maps a name to one IPv6 address. It is not an “IPv4 fallback” record.

```dns
server.example.com. 3600 IN AAAA 2001:db8::10
```

**CNAME** makes one name an alias of another canonical name.

```dns
www.example.com. 3600 IN CNAME server.example.com.
```

A CNAME owner name cannot also carry A, AAAA, MX, TXT, or most other data. Zone apex names also need NS and SOA records and therefore cannot normally be ordinary CNAMEs; use provider-supported ALIAS/ANAME flattening only with a clear understanding that it is provider-specific.

**MX** routes mail for a domain to a hostname, using a numeric preference where lower values are preferred.

```dns
example.com. 3600 IN MX 10 mail.example.net.
```

The MX target is a hostname, not an IP address, and should resolve through A or AAAA rather than CNAME. Mail-server deployment and anti-abuse records are outside this playbook.

**TXT** stores text used by domain verification and policies such as SPF. Preserve provider-required quoting and split rules for long values.

```dns
example.com. 3600 IN TXT "verification-token=replace-with-real-value"
```

**TTL** is the maximum cache lifetime advertised with an answer. Changing a TTL does not invalidate answers already cached under the previous TTL.

### 3. Publish the server records

Create the A record. Create AAAA only after the IPv6 listener and firewall checks pass. Avoid wildcard records unless the routing and certificate strategy explicitly requires every unmatched name to resolve.

If reverse DNS is required, configure the PTR at the VPS provider after forward records are live. Aim for forward-confirmed reverse DNS:

- `server.example.com` resolves to the server address;
- that address's PTR resolves to `server.example.com`.

### 4. Plan a low-downtime address change

At least one existing TTL before the maintenance window, lower the relevant record TTL—for example from 3600 to 300. Wait the entire old TTL before assuming caches have adopted the lower value. At change time, update the address, verify authoritative answers and service health, then restore the normal TTL after the migration is stable.

Do not leave low TTLs permanently without an operational reason. They increase dependency on authoritative availability and recursive query volume.

## Validation

Query the authoritative nameserver directly first, then independent recursive resolvers. Replace the nameserver with the actual authoritative host.

```bash
dig @ns1.dns-provider.example server.example.com A +noall +answer
dig @ns1.dns-provider.example server.example.com AAAA +noall +answer
dig @1.1.1.1 server.example.com A +noall +answer
dig @8.8.8.8 server.example.com A +noall +answer
dig server.example.com CNAME +noall +answer
dig example.com MX +noall +answer
dig example.com TXT +noall +answer
dig -x 203.0.113.10 +noall +answer
```

Check full response metadata when diagnosing caching or delegation.

```bash
dig server.example.com A
dig +trace server.example.com A
```

Expected state:

- Parent delegation names the intended authoritative provider.
- Authoritative A and optional AAAA answers contain exactly the intended addresses and TTL.
- Independent recursive resolvers converge after the previous cache lifetime.
- No unintended CNAME conflict or wildcard answer exists.
- PTR and forward records agree when reverse DNS is configured.
- The named service is reachable over every published address family.

## Troubleshooting

### Some resolvers return the old address

Inspect the answer TTL and wait for caches populated under the previous TTL. Repeated edits do not accelerate expiration and make diagnosis harder.

```bash
dig @1.1.1.1 server.example.com A
dig @8.8.8.8 server.example.com A
```

### Authoritative answer is correct but the domain is still wrong publicly

Confirm that the queried server is actually in the parent delegation and that glue records are correct when nameservers are inside the delegated domain.

```bash
dig +trace example.com NS
dig example.com NS
```

### IPv4 works but clients intermittently fail

Look for a published but unusable AAAA record. Test IPv6 DNS, routing, firewall rules, listener, and service independently. Remove AAAA only if IPv6 is intentionally withdrawn.

```bash
dig +short server.example.com AAAA
curl -6 --fail --verbose https://server.example.com/
```

### Reverse DNS does not change

PTR authority belongs to the address provider, not the forward-DNS provider. Update it in the VPS control plane and allow the provider's published cache interval.

## Lessons learned

- DNS propagation is cache expiration, not a synchronized push.
- Lower the TTL before a migration and wait out the old TTL.
- A record in a non-authoritative panel is operationally inert.
- Publish AAAA only with a validated IPv6 service path.
- Forward and reverse DNS are administered in different control planes.

## References

- [RFC 1034 — Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 — Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 1912 — Common DNS Operational and Configuration Errors](https://www.rfc-editor.org/rfc/rfc1912)
- [BIND 9 `dig` manual](https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility)
- [Vultr DNS](https://docs.vultr.com/products/network/dns)
