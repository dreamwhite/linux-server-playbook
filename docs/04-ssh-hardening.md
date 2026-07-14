# 04 — SSH Hardening

## Purpose

Make remote administration key-only, attributable, resistant to common abuse, and safely recoverable on Ubuntu 26.04 LTS.

## Background

OpenSSH has two relevant sides:

- the client (`ssh`, `scp`, and `sftp`) initiates an encrypted connection and proves the server's host identity;
- the server (`sshd`) accepts the connection, negotiates cryptography, authenticates the user, and creates the session.

Ubuntu has used systemd socket activation for OpenSSH by default since 22.10. On Ubuntu 26.04, `ssh.socket` owns the listening network sockets and supplies them to `ssh.service`. The daemon does not necessarily bind its own port.

`ssh.socket` and `ssh.service` therefore answer different questions:

- `ssh.socket`: which addresses and ports accept new TCP connections;
- `ssh.service`: which `sshd` process validates and serves those connections.

Ubuntu 26.04 also provides `sshd.service` as an alias of `ssh.service`. Use `ssh.service` in this playbook because that is the canonical packaged unit name. The template unit `sshd@.service` is not the normal path for Ubuntu's default `Accept=no` socket.

The packaged socket defaults to explicit IPv4 and IPv6 listeners on port 22. Ubuntu's `sshd-socket-generator` reads global `Port`, `ListenAddress`, and `AddressFamily` settings from `sshd_config` during a systemd manager reload. For non-default values it generates a runtime drop-in under `/run/systemd/generator/ssh.socket.d/`.

This has an operational consequence: editing `sshd_config` alone is insufficient. The configuration must pass `sshd` validation, systemd must rerun the generator, and the socket must be restarted. Restarting only `ssh.service` does not move a port held by `ssh.socket`.

## Engineering rationale

The standard uses:

- one Ed25519 key pair per server and environment;
- a passphrase-protected private key held only on the workstation;
- a named sudo administrator;
- public-key authentication only;
- no remote root login;
- a non-default example port, `2222`, to reduce commodity scanning noise;
- both IPv4 and IPv6 listeners when both families are intentionally public;
- configuration snippets rather than editing the package-owned main file;
- Ubuntu's socket generator as the normal 26.04 configuration path.

A non-default port is not a security boundary. Internet scanners find it. The controls that matter are key-only authentication, protected private keys, least privilege, firewall filtering, rate response, patching, and monitoring.

Ed25519 is chosen for modern security, compact keys, fast operations, and first-class OpenSSH support. Reusing one key across servers expands the impact of key theft and makes targeted revocation difficult. Separate production and non-production keys even when the same human operates both.

### Safe SSH port transition

```mermaid
sequenceDiagram
    participant O as Operator session
    participant P as Provider firewall
    participant U as UFW
    participant S as ssh.socket and ssh.service
    participant T as Second terminal

    Note over O,T: Keep the original session and provider console available
    O->>P: Permit TCP 2222 while retaining TCP 22
    O->>U: Permit TCP 2222 while retaining TCP 22
    O->>S: Add SSH policy for port 2222
    O->>S: Validate with sshd -t and inspect effective policy
    O->>S: Reload systemd and restart socket and service
    O->>S: Inspect generated unit and live listeners
    T->>S: Establish a new key-only session on port 2222
    alt New session succeeds
        O->>P: Remove TCP 22 rule
        O->>U: Remove TCP 22 rule
        O->>S: Remove transition port 22 and revalidate
    else New session fails
        O->>S: Preserve working path and diagnose
    end
```

## Requirements

- The named administrator from [User Management](03-user-management.md) has a proven sudo-capable login.
- The original privileged SSH session remains open.
- Provider console access is proven.
- The provider firewall permits both TCP 22 and the new TCP port from the trusted source during migration.
- Any already-active host firewall permits both ports during migration.
- The chosen port is documented and is not used by another service.

Check the proposed port before changing anything.

```bash
sudo ss -ltnp
getent services 2222/tcp
sudo ufw status verbose
```

## Procedure

### 1. Generate a dedicated client key

Run this on the operator workstation, not on the server. Use a clear filename and accept a strong passphrase.

```bash
ssh-keygen -t ed25519 -a 64 -f ~/.ssh/id_ed25519_production_server_example_com -C 'admin@server.example.com production'
ssh-keygen -lf ~/.ssh/id_ed25519_production_server_example_com.pub
```

The `-a` value increases passphrase-derivation work when the private key is stored. It does not change server authentication performance.

Install the public key while the existing path is still available.

```bash
ssh-copy-id -i ~/.ssh/id_ed25519_production_server_example_com.pub admin@203.0.113.10
```

Define an explicit client profile so the identity and port do not depend on memory.

```sshconfig
Host production-server
    HostName server.example.com
    User admin
    Port 2222
    IdentityFile ~/.ssh/id_ed25519_production_server_example_com
    IdentitiesOnly yes
```

Protect and validate the client configuration.

```bash
chmod 600 ~/.ssh/config ~/.ssh/id_ed25519_production_server_example_com
chmod 644 ~/.ssh/id_ed25519_production_server_example_com.pub
ssh -G production-server | grep -E '^(hostname|user|port|identityfile) '
```

### 2. Inspect the current Ubuntu activation path

On the server, capture the unit definition, generated drop-ins, unit state, and live listeners before editing.

```bash
sudo systemctl cat ssh.socket
sudo systemctl cat ssh.service
sudo systemctl status ssh.socket ssh.service --no-pager
sudo systemctl show ssh.socket -p Listen -p ActiveState -p SubState
sudo ss -ltnp | grep -E ':(22|2222)\b'
sudo find /etc/systemd/system/ssh.socket.d /run/systemd/generator/ssh.socket.d -maxdepth 1 -type f -print 2>/dev/null
```

Do not assume that `ssh.service` being active proves which port is open. The listener owner shown by `ss` may be systemd.

### 3. Create a hardening snippet with a transition port

Ubuntu includes `/etc/ssh/sshd_config.d/*.conf` near the top of the main file, and OpenSSH uses the first obtained value for most directives. A `00-` prefix makes this policy precede cloud-image snippets. Review existing files first to avoid hidden `Match` blocks or conflicting policy.

```bash
sudo find /etc/ssh/sshd_config.d -maxdepth 1 -type f -name '*.conf' -print -exec sed -n '1,200p' {} \;
sudoedit /etc/ssh/sshd_config.d/00-personal-hardening.conf
```

During migration, listen on both ports. The two `Port` directives are intentional.

```sshconfig
Port 22
Port 2222
AddressFamily any

PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
AuthenticationMethods publickey

LoginGraceTime 30
MaxAuthTries 3
X11Forwarding no

UsePAM yes
```

`UsePAM yes` retains Ubuntu session and account processing. Disabling both password and keyboard-interactive authentication prevents PAM from becoming an alternate password prompt. TCP forwarding is not globally disabled because it is a legitimate administration tool; restrict it later with `Match` rules if the server's threat model requires that.

### 4. Validate effective daemon policy before activation

Syntax validation must be silent and successful.

```bash
sudo sshd -t
sudo sshd -T | grep -E '^(port|addressfamily|permitrootlogin|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|authenticationmethods|logingracetime|maxauthtries|x11forwarding|usepam) '
```

For policy affected by `Match`, test with a connection specification. Substitute the administrator and real client/server addresses.

```bash
sudo sshd -T -C user=admin,addr=198.51.100.25,host=server.example.com,laddr=203.0.113.10,lport=2222
```

### 5. Rerun the generator and restart the socket

This is the required Ubuntu 26.04 sequence. Restart the daemon as well so non-listener authentication changes are active for new connections. Existing child sessions remain available under Ubuntu's packaged service behavior, but the original session must still be kept open.

```bash
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
sudo systemctl restart ssh.service
```

Inspect the generated and effective socket configuration.

```bash
sudo systemctl cat ssh.socket
sudo systemctl status ssh.socket ssh.service --no-pager
sudo systemctl show ssh.socket -p Listen
sudo ss -ltnp | grep -E ':(22|2222)\b'
```

Expected generated content includes a reset followed by IPv4 and IPv6 listeners for each configured port. `BindIPv6Only=ipv6-only` keeps the families explicit rather than depending on dual-stack socket behavior.

### 6. Test the new path from a second terminal

Use a fresh workstation terminal. Do not close the existing server session.

```bash
ssh -vvv -p 2222 -i ~/.ssh/id_ed25519_production_server_example_com -o IdentitiesOnly=yes admin@203.0.113.10
```

Prove identity and sudo access in the new session.

```bash
id
sudo -v
```

Test IPv6 separately when enabled.

```bash
ssh -6 -p 2222 -i ~/.ssh/id_ed25519_production_server_example_com -o IdentitiesOnly=yes admin@2001:db8::10
```

Confirm a password-only attempt cannot authenticate. This command deliberately disables public-key methods; it should end with permission denied.

```bash
ssh -p 2222 -o PubkeyAuthentication=no -o PreferredAuthentications=password,keyboard-interactive admin@203.0.113.10
```

### 7. Remove port 22

Only after the new session succeeds, edit the snippet and remove the `Port 22` line.

```bash
sudoedit /etc/ssh/sshd_config.d/00-personal-hardening.conf
sudo sshd -t
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
sudo systemctl restart ssh.service
```

The final file begins with one port.

```sshconfig
Port 2222
AddressFamily any

PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
AuthenticationMethods publickey

LoginGraceTime 30
MaxAuthTries 3
X11Forwarding no

UsePAM yes
```

Verify port 22 is gone before removing its provider firewall rule.

```bash
sudo sshd -T | grep '^port '
sudo systemctl show ssh.socket -p Listen
sudo ss -ltnp | grep -E ':(22|2222)\b'
```

### 8. Explicit socket override: fallback and recovery reference

The Ubuntu 26.04 standard does **not** need a persistent manual socket override when the generator is working. However, older migrations and manually created drop-ins can supersede generated settings. When an explicit override is required, clear the inherited list before adding listeners; otherwise port 22 remains alongside the new port.

```bash
sudo systemctl edit ssh.socket
```

For both public families on port `2222`, the override is:

```ini
[Socket]
ListenStream=
ListenStream=0.0.0.0:2222
ListenStream=[::]:2222
```

Then apply and validate it.

```bash
sudo sshd -t
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
sudo systemctl restart ssh.service
sudo systemctl cat ssh.socket
sudo systemctl show ssh.socket -p Listen
sudo ss -ltnp | grep -E ':(22|2222)\b'
```

If the generator is healthy, prefer removing the manual override and returning authority to `sshd_config`.

```bash
sudo systemctl revert ssh.socket
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
sudo systemctl restart ssh.service
```

Do not revert the unit if the server has a reviewed override for another purpose; inspect the assembled unit first.

### 9. Incident record: port remained on 22

The practical failure sequence was:

1. `Port 2222` was added to `sshd_config`.
2. `ssh.service` was restarted.
3. A new connection to 2222 was refused, while port 22 still accepted connections.
4. The effective daemon report showed port 2222, apparently contradicting the live state.
5. `ss` showed systemd holding port 22.
6. The systemd unit status showed the socket active.
7. The assembled socket unit revealed `ListenStream` on port 22 and, on the affected host, an old drop-in.

The contradiction existed because OpenSSH's effective-configuration mode validates daemon policy, while systemd owned the actual listener. Restarting the daemon could not replace a socket it did not create. On current Ubuntu, a manager reload reruns `sshd-socket-generator`; restarting `ssh.socket` activates the generated listeners. The affected host also required removing the stale drop-in—or explicitly resetting `ListenStream` and declaring the new IPv4 and IPv6 sockets—before restarting the socket. The final checks covered the assembled unit, unit properties, kernel sockets, and a new external SSH login.

This debugging order remains valid for future Ubuntu releases even if the packaging changes: determine who owns the listener, inspect the unit and all drop-ins, inspect effective daemon policy, then change the responsible layer.

## Validation

```bash
sudo sshd -t
sudo sshd -T | grep -E '^(port|permitrootlogin|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|authenticationmethods|logingracetime|maxauthtries|x11forwarding) '
sudo systemctl is-enabled ssh.socket
sudo systemctl is-active ssh.socket
sudo systemctl status ssh.socket ssh.service --no-pager
sudo systemctl cat ssh.socket
sudo systemctl show ssh.socket -p Listen
sudo ss -ltnp | grep -E ':(22|2222)\b'
sudo journalctl -u ssh.socket -u ssh.service --since '-30 minutes' --no-pager
```

From the workstation:

```bash
ssh production-server
ssh -p 22 -o ConnectTimeout=5 admin@203.0.113.10
```

Expected state:

- Only port 2222 is in the effective OpenSSH and systemd listener configuration.
- IPv4 and IPv6 listeners match the server's intended address-family exposure.
- Root, password, and keyboard-interactive logins are disabled.
- A fresh dedicated-key login succeeds and sudo works.
- Port 22 is refused or filtered from outside.
- Provider and host firewalls no longer allow port 22.

## Troubleshooting

### Effective daemon port is 2222 but the live listener is 22

Inspect socket activation and all drop-ins. Rerun the generator and restart the socket, not only the service.

```bash
sudo systemctl cat ssh.socket
sudo find /etc/systemd/system/ssh.socket.d /run/systemd/generator/ssh.socket.d -maxdepth 1 -type f -print -exec sed -n '1,120p' {} \; 2>/dev/null
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
sudo ss -ltnp | grep -E ':(22|2222)\b'
```

### Both 22 and 2222 remain open

Multiple `Port` directives or appended `ListenStream` entries are active. An empty `ListenStream=` is required before replacement values in a manual override. Inspect the fully assembled unit rather than only the file just edited.

### New port works locally but not remotely

Check host UFW, provider firewall, client address family, and the actual public address. A local listener proves only the server side of the socket.

```bash
sudo ufw status numbered
sudo ss -ltnp | grep ':2222\b'
```

### Key authentication fails

Confirm the offered key with verbose client output, compare fingerprints, inspect permissions, and read server logs from the still-open session.

```bash
ssh-keygen -lf ~/.ssh/id_ed25519_production_server_example_com.pub
ssh -vvv production-server
```

```bash
sudo ssh-keygen -lf /home/admin/.ssh/authorized_keys
sudo namei -l /home/admin/.ssh/authorized_keys
sudo journalctl -u ssh.service --since '-10 minutes' --no-pager
```

### `ssh.socket` fails after restart

Look for an address that is unavailable, duplicate listener, invalid drop-in, or a process already using the port.

```bash
sudo systemctl status ssh.socket --no-pager
sudo journalctl -u ssh.socket -b --no-pager
sudo ss -ltnp
sudo systemd-analyze verify ssh.socket
```

Use the provider console to revert the last change if no remote session remains.

## Lessons learned

- On socket-activated Ubuntu, daemon policy and live listener state are related but distinct.
- OpenSSH syntax and effective-configuration checks do not by themselves prove the live port.
- A systemd list override must be reset before replacement or old listeners accumulate.
- Always validate IPv4 and IPv6 independently.
- Keep the old port and current session until a new external login is proven.
- A dedicated key is useful only if its private half is passphrase-protected, backed up securely, and revocable per server.

## References

- [Ubuntu OpenSSH server documentation](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)
- [Ubuntu 26.04 OpenSSH release notes](https://documentation.ubuntu.com/release-notes/26.04/summary-for-lts-users/#openssh)
- [Ubuntu 26.04 openssh-server package files](https://packages.ubuntu.com/resolute/amd64/openssh-server/filelist)
- [Ubuntu OpenSSH socket activation design](https://discourse.ubuntu.com/t/sshd-now-uses-socket-based-activation-ubuntu-22-10-and-later/30189)
- [sshd_config manual](https://manpages.ubuntu.com/manpages/resolute/en/man5/sshd_config.5.html)
- [systemd.socket manual](https://manpages.ubuntu.com/manpages/resolute/en/man5/systemd.socket.5.html)
