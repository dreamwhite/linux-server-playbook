# 03 — User Management

## Purpose

Create a named administrator with controlled privilege escalation and remove root from routine remote administration.

## Background

The root account has unrestricted authority and provides no attribution when shared. A named user plus `sudo` creates a boundary between ordinary and privileged work, preserves an audit trail in authentication logs, and reduces damage from an accidental command. It is not a sandbox: a sudo-capable administrator can become root.

## Engineering rationale

This playbook uses one named administrator per human operator, membership in Ubuntu's `sudo` group, key-based SSH, and a locked root password. It does not disable the root account itself because system recovery and service ownership still rely on UID 0. Remote root login is disabled later in OpenSSH.

Ubuntu's packaged sudo policy is retained. Custom blanket `NOPASSWD` rules are not used: requiring the administrator's local password provides a useful intent check and limits unattended privilege escalation from an already compromised session. Automation should use narrowly scoped service accounts and policy, outside this baseline.

### Administrative-access transition

```mermaid
flowchart LR
    R["Existing privileged session"] --> A["Create named administrator"]
    A --> K["Install dedicated public key"]
    K --> N["Open independent login"]
    N --> S["Prove sudo elevation"]
    S --> C{"Named access proven?"}
    C -- "No" --> F["Keep root path and diagnose"]
    F --> K
    C -- "Yes" --> L["Lock root password"]
    L --> H["Disable remote root in SSH chapter"]
    H --> X["Remove temporary root-key fallback"]
```

## Requirements

- An existing root or sudo-capable session that remains open throughout validation.
- The administrator name, using lowercase portable characters; this guide uses `admin`.
- The operator's dedicated Ed25519 public key.
- A unique high-entropy password stored in a password manager, even though SSH password login will be disabled.

## Procedure

### 1. Inspect existing accounts and groups

```bash
getent passwd
getent group sudo
awk -F: '$3 == 0 { print $1 }' /etc/passwd
```

There must be only one UID 0 account unless a documented exception exists.

### 2. Create the administrator

`adduser` creates the home directory, primary group, and prompts for a password. Leave optional identity fields blank if they are not part of the inventory standard.

```bash
sudo adduser admin
sudo usermod --append --groups sudo admin
```

Do not add the administrator to application groups preemptively. Every supplementary group can convey capabilities; the Docker group added later is effectively root-equivalent.

### 3. Install the public key safely

When the current login already uses the intended public key, copy only `authorized_keys`, preserving strict ownership and modes.

```bash
sudo install -d -m 0700 -o admin -g admin /home/admin/.ssh
sudo install -m 0600 -o admin -g admin ~/.ssh/authorized_keys /home/admin/.ssh/authorized_keys
```

Otherwise, paste the known public key through a root-owned staging file, inspect it, then install it. The line must begin with a supported key type such as `ssh-ed25519` and end with the expected comment.

```bash
sudoedit /tmp/admin_authorized_keys
ssh-keygen -lf /tmp/admin_authorized_keys
sudo install -m 0600 -o admin -g admin /tmp/admin_authorized_keys /home/admin/.ssh/authorized_keys
sudo rm /tmp/admin_authorized_keys
```

### 4. Validate a new session before changing root access

Keep the original session open. From the workstation, open a second connection and prove both identity and sudo access.

```bash
ssh admin@203.0.113.10
id
sudo -v
sudo id
```

The privileged identity must report UID 0, while the login shell remains owned by `admin`.

### 5. Lock the root password

Locking prevents password authentication as root without deleting the account or keys. OpenSSH root login is separately disabled in the next chapter.

```bash
sudo passwd --lock root
sudo passwd --status root
```

Remove provider-installed root authorized keys only after the named administrator and recovery console have both been validated. Retaining them temporarily is safer during the transition; leaving them indefinitely undermines the named-user standard.

```bash
sudo ls -la /root/.ssh
sudo cp -a /root/.ssh/authorized_keys /root/.ssh/authorized_keys.pre-hardening
sudo truncate --size 0 /root/.ssh/authorized_keys
```

Delete the temporary backup after SSH hardening and final validation, or store recovery access through an approved break-glass process rather than an undocumented key.

```bash
sudo rm /root/.ssh/authorized_keys.pre-hardening
```

### 6. Manage account lifecycle

Lock a departing or temporarily inactive user immediately; locking the password does not remove already authorized SSH keys, so also move the key file out of the active path or expire the account.

```bash
sudo usermod --lock admin
sudo usermod --expiredate 1 admin
sudo mv /home/admin/.ssh/authorized_keys /home/admin/.ssh/authorized_keys.disabled
```

Restore deliberately after review.

```bash
sudo usermod --unlock admin
sudo usermod --expiredate -1 admin
sudo mv /home/admin/.ssh/authorized_keys.disabled /home/admin/.ssh/authorized_keys
```

To remove an operator, archive required files first and then remove the account and home directory according to the retention policy.

```bash
sudo deluser --remove-home admin
```

## Validation

```bash
id admin
getent group sudo
sudo -l -U admin
sudo passwd --status root
sudo namei -l /home/admin/.ssh/authorized_keys
sudo stat -c '%U:%G %a %n' /home/admin /home/admin/.ssh /home/admin/.ssh/authorized_keys
awk -F: '$3 == 0 { print $1 }' /etc/passwd
sudo journalctl _COMM=sudo --since today --no-pager
```

Expected state:

- `admin` exists and is a member of `sudo`.
- A fresh key-based login works.
- Sudo credential validation prompts for and accepts the administrator password.
- The root password status is locked.
- Only `root` has UID 0.
- The administrator owns the SSH directory and key file; modes are 700 and 600.

## Troubleshooting

### Public key is refused

Verify ownership of every path component, key fingerprint, line integrity, and server logs. A home directory writable by another user or a wrapped key line can cause rejection.

```bash
sudo namei -l /home/admin/.ssh/authorized_keys
sudo ssh-keygen -lf /home/admin/.ssh/authorized_keys
sudo journalctl -u ssh.service --since '-10 minutes' --no-pager
```

### User is not allowed to run sudo

Confirm group membership in a fresh login session. Existing shells do not automatically receive new supplementary groups.

```bash
getent group sudo
id admin
su - admin
id
```

### Account remains accessible after password lock

This is expected when public keys remain authorized. Password locking and SSH-key authorization are separate mechanisms. Remove or disable `authorized_keys`, expire the account, and terminate active sessions if incident response requires it.

```bash
sudo loginctl terminate-user admin
sudo usermod --expiredate 1 admin
```

## Lessons learned

- Never close the only privileged session until a second named-user session is proven.
- A locked password does not revoke SSH keys or existing sessions.
- Group changes take effect in new login sessions.
- `sudo` provides attribution only when accounts are not shared.
- File ownership along the entire path matters to OpenSSH, not only the key file mode.

## References

- [Ubuntu user management](https://documentation.ubuntu.com/server/how-to/security/user-management/)
- [Ubuntu OpenSSH server](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)
- [sudoers manual](https://manpages.ubuntu.com/manpages/resolute/en/man5/sudoers.5.html)
- [passwd manual](https://manpages.ubuntu.com/manpages/resolute/en/man1/passwd.1.html)
