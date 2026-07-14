# 01 — Server Preparation

## Purpose

Establish a known, current Ubuntu 26.04 LTS baseline before installing or configuring additional software.

## Background

A provider image is a point-in-time artifact. Even a newly created VPS can contain superseded package indexes, security updates, and an older kernel than the latest package already available for the release. Cloud images may also include provider repositories, agents, network configuration, and cloud-init state that must be understood before modification.

## Engineering rationale

> **Golden rule:** Never install software before updating the operating system.

Installing first makes the baseline ambiguous: dependency resolution uses stale indexes, installation may mix old and current packages, and troubleshooting cannot distinguish image defects from changes introduced by the operator. Updating and rebooting first gives every subsequent chapter the same supported package baseline and running kernel.

This playbook uses a full upgrade on a fresh image because dependency changes and kernel transitions are expected and there is no application workload to protect yet. It retains Ubuntu's phased-update policy; forcing every phased update reduces reproducibility in time, not risk.

The server timezone is UTC. Logs, incident timelines, and cross-region systems are easier to correlate when infrastructure uses one time standard. User-facing applications may render local time separately.

### Preparation sequence

```mermaid
flowchart LR
    I["Provider image"] --> R["Record original state"]
    R --> C["Wait for cloud-init"]
    C --> A["Inspect APT sources"]
    A --> U["Full upgrade"]
    U --> B["Reboot and reconnect"]
    B --> T["Set hostname and UTC"]
    T --> N["Verify network and DNS"]
    N --> M["Review dynamic MOTD"]
    M --> V["Validate the OS baseline"]
```

## Requirements

- A provider-supplied 64-bit Ubuntu 26.04 LTS image.
- The public IP address and the initial login user supplied by the provider.
- The expected SSH host-key fingerprint, when the provider publishes it.
- Working provider console or recovery access.
- A hostname in lowercase FQDN form, such as `server.example.com`.

## Procedure

### 1. Record the provider state

Before login, record the instance ID, image name, region, plan, assigned IPv4/IPv6 addresses, provider firewall, and whether backups are enabled. Confirm that the web console opens.

### 2. Make the first SSH connection

Use the provider-documented initial user. Common cloud images use a named sudo user; some providers initially expose `root`.

```bash
ssh root@203.0.113.10
```

If the provider uses a named user:

```bash
ssh ubuntu@203.0.113.10
```

Compare the host-key fingerprint with provider metadata when available. An unexplained mismatch on a reused address must be investigated rather than accepted automatically.

### 3. Inspect the unmodified system

```bash
cat /etc/os-release
uname -a
hostnamectl
timedatectl
ip -brief address
ip route
cloud-init status --long
```

Ubuntu 26.04 must report codename `resolute`. Wait for cloud-init to finish before competing with its package or user-management operations.

```bash
sudo cloud-init status --wait
```

### 4. Inspect package sources

Ubuntu 26.04 uses deb822 source definitions. Review all enabled sources and signing configuration before fetching packages.

```bash
sudo sed -n '1,240p' /etc/apt/sources.list.d/ubuntu.sources
find /etc/apt/sources.list.d -maxdepth 1 -type f -print
apt-cache policy
```

The standard Ubuntu archive should include the `resolute`, `resolute-updates`, and `resolute-security` suites. `resolute-backports` may be present but should not be used to pull packages without a recorded reason. Investigate provider or third-party sources; do not delete provider agents blindly.

### 5. Update and fully upgrade

Run the two operations separately so a repository failure is not hidden by later output.

```bash
sudo apt update
apt list --upgradable
sudo apt full-upgrade
```

Review removals before approving them. Unexpected removal of kernel, network, SSH, cloud-init, or provider-agent packages is a stop condition.

Remove dependencies only after reviewing the proposed list.

```bash
sudo apt autoremove --dry-run
sudo apt autoremove
sudo apt clean
```

### 6. Verify automatic security updates

Ubuntu Server enables unattended security updates by default. Retain that baseline and verify the package, configuration, timers, and latest result. Application-aware maintenance scheduling can refine the policy later, but silently disabling security updates is not acceptable.

```bash
dpkg-query -W unattended-upgrades
apt-config dump | grep -E 'APT::Periodic::(Update-Package-Lists|Unattended-Upgrade)'
systemctl status apt-daily.timer apt-daily-upgrade.timer --no-pager
sudo journalctl -u apt-daily-upgrade.service --since '-7 days' --no-pager
```

Third-party repositories are not automatically included in unattended upgrades. Their update policy must be reviewed with the component that adds them; Docker package updates, for example, remain visible through ordinary APT maintenance unless separately approved for unattended installation.

### 7. Reboot into the updated kernel

On a new server, reboot after the first full upgrade even if the reboot marker is absent. This tests the boot path while provider recovery remains the only configured dependency.

```bash
test -f /run/reboot-required && cat /run/reboot-required.pkgs
sudo systemctl reboot
```

Reconnect after the provider reports the instance running.

```bash
ssh root@203.0.113.10
```

### 8. Set identity and time

Use a stable FQDN as the static hostname. Avoid encoding an IP address in the name because addresses can change.

```bash
sudo hostnamectl set-hostname server.example.com
sudo timedatectl set-timezone Etc/UTC
```

Review `/etc/hosts`. Keep the provider-required localhost entries. If a local hostname mapping is needed, map it deliberately; do not map the public address unless there is a documented reason.

```text
127.0.0.1 localhost
127.0.1.1 server.example.com server

::1 localhost ip6-localhost ip6-loopback
```

Ubuntu 26.04 uses Chrony on fresh installations. Confirm synchronization rather than replacing the time service.

```bash
timedatectl status
systemctl status chrony --no-pager
chronyc tracking
chronyc sources -v
```

### 9. Verify network and resolution

```bash
ip -brief address
ip route show
ip -6 route show
resolvectl status
getent ahosts archive.ubuntu.com
ping -c 3 1.1.1.1
ping -c 3 archive.ubuntu.com
curl --fail --silent --show-error --head https://archive.ubuntu.com/
```

A failed ping alone does not prove loss of connectivity because ICMP may be filtered. DNS resolution plus a successful HTTPS request is stronger evidence.

### 10. Review and customize the dynamic MOTD

Ubuntu uses a dynamic Message of the Day (MOTD) because login-time operational state changes more frequently than a static banner. Pending updates, a required reboot, subscription state, and filesystem conditions can be relevant at the start of an administrative session without belonging in a permanently maintained text file.

Treat the MOTD as an operational signal, not a dashboard. A production login should expose information that can change the operator's immediate decision: the host and environment, outstanding maintenance, a reboot requirement, or an exceptional system state. Generic help links, promotional messages, and data already available from routine monitoring are login noise when they do not lead to action. Excessive output makes important warnings less visible and increases login latency.

#### Architecture

The MOTD path consists of three related interfaces:

- `/etc/motd` is the conventional system-wide message consumed by the PAM login stack. Historically it contained static text; on Ubuntu it is normally a symbolic link to `/run/motd.dynamic`. Do not replace that link blindly. Put locally governed static content in its own fragment unless the PAM policy deliberately defines a separate static file.
- `update-motd` is Ubuntu's MOTD assembly command. PAM invokes the same framework during login; an administrator can invoke it on demand to regenerate and print the message.
- `/etc/update-motd.d/` contains independent message producers. At each login, `pam_motd` runs every eligible executable file as root in the order selected by `run-parts --lsbsysinit` and concatenates standard output into `/run/motd.dynamic`.

The assembled runtime file is then displayed through `/etc/motd`; `/var/run` is a compatibility link to `/run` on current Ubuntu systems. Exact PAM arguments and runtime paths can be verified locally because images or authentication packages may override them.

```mermaid
flowchart LR
    L["Successful PAM login"] --> P["pam_motd"]
    P --> R["run-parts --lsbsysinit"]
    R --> V["Vendor fragments"]
    R --> C["Local fragments"]
    V --> O["Concatenated standard output"]
    C --> O
    O --> D["/run/motd.dynamic"]
    D --> E["/etc/motd symlink"]
    E --> S["Interactive session"]
```

```bash
grep -R --line-number 'pam_motd' /etc/pam.d
readlink -f /etc/motd
ls -l /etc/motd /run/motd* /var/run/motd* 2>/dev/null || true
```

Do not place secrets, credentials, private addresses that users are not authorized to see, or other privileged monitoring data in MOTD output. The message is part of the login interface and is visible to every account whose PAM session displays it.

#### Script execution order and composition

Names normally begin with a two-digit numeric prefix, such as `00-header`, `50-landscape-sysinfo`, and `98-reboot-required`. `run-parts` sorts eligible names lexically, so fixed-width numeric prefixes make the intended execution order explicit and leave ranges in which packages and local policy can insert additional stages. A local `60-local-context` entry, for example, runs after the common `50-*` entries and before `85-fwupd`.

Numeric ordering is a convention, not a dependency solver. Linux uses the same general technique wherever configuration must be assembled predictably from independently owned fragments. Examples include `/etc/profile.d`, `/etc/sysctl.d`, `/etc/systemd/system/<unit>.d/*.conf`, and `/etc/sudoers.d`. The exact parser, filename restrictions, precedence rules, and override semantics differ between subsystems; a numeric prefix does not make those mechanisms interchangeable.

This layout reflects a broader Linux design choice: packages, platform automation, and local policy can each own a small file instead of competing to edit one monolithic configuration. Composition reduces merge conflicts, makes provenance visible through package ownership, and allows one component to be enabled, disabled, or replaced without rewriting unrelated state.

Inspect the effective order before making changes:

```bash
sudo find /etc/update-motd.d -maxdepth 1 -type f \
  -printf '%f\t%M\t%u:%g\n' | sort
run-parts --lsbsysinit --test /etc/update-motd.d
```

`run-parts --lsbsysinit --test` is more authoritative than a directory listing: it reports the files that satisfy the same filename policy and executable-permission requirement used by the MOTD path.

#### Executable permissions

An MOTD fragment is a program, not passive configuration. `run-parts` executes a file only when its name is eligible and an execute bit permits execution. A readable script with mode `0644` remains installed but contributes no output.

To suppress a vendor-provided entry, prefer removing its executable bits rather than deleting the file:

```bash
sudo chmod a-x /etc/update-motd.d/50-motd-news
```

This preserves package ownership, source content, and the ability to compare local policy with a future package version. It also makes rollback explicit:

```bash
sudo chmod a+x /etc/update-motd.d/50-motd-news
```

Record the permission policy in configuration management and audit it after release upgrades. Package maintainer changes can add a replacement script or alter package-managed metadata. Deleting a packaged file loses useful provenance and can cause an upgrade to restore it in a less obvious way.

Identify the package responsible for a fragment before changing it:

```bash
dpkg-query -S /etc/update-motd.d/50-motd-news
dpkg-query -S '/etc/update-motd.d/*'
```

#### Default Ubuntu entries

The exact set depends on the image and installed packages. Ubuntu 26.04 commonly supplies the following entries; most print nothing unless they have relevant state.

| Entry or function | Operational purpose | Production decision |
| --- | --- | --- |
| `50-motd-news` | Displays cached Ubuntu news obtained by the `motd-news` service or timer. | Retain where Canonical notices are part of the operational information policy. Disable where external news is not actionable, the environment is isolated, or login output must contain only locally governed data. |
| `50-landscape-sysinfo` | Summarizes load, filesystem and memory use, process count, logged-in users, and addresses through `landscape-sysinfo`. | Useful on lightly monitored standalone servers. It is often redundant on monitored fleets, and login-time collection should be measured if sessions are latency-sensitive. |
| `85-fwupd` | Reports firmware updates discovered by `fwupd`. | Useful on supported physical hardware. It usually has little value on a VPS where the provider owns host firmware or the guest exposes no updatable device. |
| Ubuntu Pro entries, including `91-contract-ua-esm-status` | Surface actionable Ubuntu Pro or ESM subscription conditions and update coverage. | Retain on attached systems where contract or ESM state affects patching. Suppression can be reasonable on unattached systems or where the same state is enforced centrally, provided security coverage remains monitored elsewhere. |
| `91-release-upgrade` | Announces an available Ubuntu release upgrade. | Useful for manually maintained long-lived hosts. It may be noise on immutable fleets or where release transitions occur only through a controlled rebuild program. |
| `90-updates-available` | Reports cached counts of available and security updates. | Usually valuable when administrators perform interactive maintenance. It may be redundant when patch compliance is centrally enforced and alerted, but removing it also removes an immediate local warning. |
| `92-unattended-upgrades` | Reports failures or conditions that prevented automatic upgrades. | Generally high-value on hosts that rely on unattended upgrades. It is less relevant only when the package is deliberately unused and another patch workflow owns the control. |
| `98-reboot-required` | Reports that installed updates require a reboot. | Normally retain on mutable servers because running and installed software may differ until reboot. It can be redundant on automatically recycled immutable instances if replacement compliance is independently enforced. |
| `97-overlayroot` | Warns that one or more filesystems use an overlay root. | Important when overlayroot is intentional because writes may not persist. On ordinary VPS instances it normally remains silent; disabling it merely to hide a real warning is unsafe. |

Other common package entries include `00-header`, `10-help-text`, `95-hwe-eol`, and `98-fsck-at-reboot`. Evaluate each message against an explicit owner and response. A useful entry either communicates an actionable exception or confirms identity needed to avoid operating on the wrong host. No entry is universally appropriate or universally noise.

Before suppressing a message, execute it directly and establish whether it is expensive, redundant, or merely conditional:

```bash
sudo /etc/update-motd.d/50-landscape-sysinfo
sudo /etc/update-motd.d/90-updates-available
sudo /etc/update-motd.d/98-reboot-required
```

#### Overlayroot

`overlayroot` is an initramfs feature that mounts OverlayFS over a read-only root filesystem. The original root becomes the lower layer; writes go to an upper layer backed by memory, another block device, or encrypted storage. It exists to protect a known base image while permitting a writable runtime view.

Typical uses include kiosks, appliances, teaching or test systems that reset after reboot, forensic or recovery environments, and image-based systems that deliberately discard local mutation. A conventional production VPS normally requires durable package, configuration, log, and application state and therefore rarely enables overlayroot. The package may nevertheless be present in an image; package installation or a configuration file alone does not prove that the running root is overlaid.

Verify both configuration and the live mount topology:

```bash
dpkg-query -W -f='${Status} ${Version}\n' overlayroot 2>/dev/null || true
sudo grep -RhsE '^[[:space:]]*overlayroot=' \
  /etc/overlayroot.conf /etc/overlayroot.local.conf 2>/dev/null || true
findmnt -no TARGET,SOURCE,FSTYPE,OPTIONS /
findmnt -t overlay
grep -w overlay /proc/mounts
```

Interpret the results as follows:

- `dpkg-query` confirms only that the feature is installed.
- A non-empty `overlayroot=` setting indicates configured intent, but it takes effect through initramfs at boot.
- `findmnt` reporting `overlay` for `/`, with `lowerdir=`, `upperdir=`, and `workdir=` options, proves that the running root uses OverlayFS.
- A normal root type such as `ext4` or `xfs`, no overlay mount for `/`, and an empty or disabled `overlayroot=` setting mean overlayroot is not active for the root filesystem.
- Overlay mounts below another path may belong to containers or applications; they do not by themselves indicate an overlay root.

If overlayroot is unexpectedly active, investigate the image and initramfs configuration before changing packages or persistent configuration. Writes made only to a temporary upper layer may disappear at reboot.

#### Create a local MOTD entry

Add a new locally owned fragment; do not modify a vendor script. Package upgrades can replace vendor content, while a distinct file gives configuration management a stable ownership boundary. Use a fixed-width prefix and a descriptive local suffix, avoid package-owned names, and select the prefix according to the message's desired position rather than choosing the highest number by default.

The following `60-local-context` example prints stable operational context without querying the network or the Docker daemon. Store only non-secret values in the referenced files.

```bash
sudoedit /etc/update-motd.d/60-local-context
```

```sh
#!/bin/sh
set -u

printf '\n'

host=$(hostname -f 2>/dev/null || hostname)
environment=UNCLASSIFIED

if [ -r /etc/server-environment ]; then
    IFS= read -r environment < /etc/server-environment
fi

printf 'Host:        %s\n' "$host"
printf 'Environment: %s\n' "$environment"

if command -v docker >/dev/null 2>&1; then
    docker_version=$(docker --version 2>/dev/null || true)
    [ -z "$docker_version" ] || printf 'Docker:      %s\n' "$docker_version"
fi

if [ -s /etc/deployment-note ]; then
    deployment_note=$(sed -n '1p' /etc/deployment-note)
    printf 'Deployment:  %s\n' "$deployment_note"
fi
```

Set explicit ownership and permissions, then create the policy data separately:

```bash
sudo chown root:root /etc/update-motd.d/60-local-context
sudo chmod 0755 /etc/update-motd.d/60-local-context
printf '%s\n' 'production' | sudo tee /etc/server-environment >/dev/null
sudo chown root:root /etc/server-environment
sudo chmod 0644 /etc/server-environment
```

Keep login-path scripts deterministic, non-interactive, and fast. Do not make network requests, perform package refreshes, contact the Docker daemon, or run unbounded filesystem searches during login. When a message requires expensive collection, refresh a root-owned cache asynchronously with a systemd timer and make the MOTD fragment print only that cache. Bound failures so an unavailable optional component does not delay or pollute the login session.

#### MOTD validation

Validate syntax, metadata, eligibility, ordering, individual output, and the assembled result before opening another administrative session:

```bash
sudo sh -n /etc/update-motd.d/60-local-context
sudo stat -c '%A %a %U:%G %n' /etc/update-motd.d/*
run-parts --lsbsysinit --test /etc/update-motd.d
sudo /etc/update-motd.d/60-local-context
sudo run-parts --lsbsysinit /etc/update-motd.d
sudo update-motd
update-motd --show-only
```

`run-parts --lsbsysinit --test` shows eligibility and execution order without executing scripts. Direct execution isolates one fragment. `run-parts` exposes the concatenated script output and any standard-error diagnostics. `update-motd` exercises Ubuntu's assembly path; `--show-only` displays the existing dynamic result without regenerating privileged runtime state. Finally, make a second SSH connection and compare the actual login output. Keep the original session open until authentication and banner behavior are confirmed.

#### MOTD troubleshooting

##### Custom script is not executed

Check the filename and `run-parts` eligibility before debugging the script body. Names containing unsupported punctuation or suffixes can be ignored even when the file is executable.

```bash
basename /etc/update-motd.d/60-local-context
run-parts --lsbsysinit --test /etc/update-motd.d
sudo run-parts --lsbsysinit --report /etc/update-motd.d
```

Use conservative names containing letters, digits, underscores, and hyphens. Do not give executable fragments editor backup suffixes such as `.bak` or `~`.

##### Permissions or ownership are incorrect

```bash
namei -l /etc/update-motd.d/60-local-context
sudo stat -c '%A %a %U:%G %n' /etc/update-motd.d/60-local-context
sudo chown root:root /etc/update-motd.d/60-local-context
sudo chmod 0755 /etc/update-motd.d/60-local-context
```

The file must be executable, and every directory in the path must be searchable. Root ownership prevents an unprivileged account from injecting content or commands into a system-wide login hook.

##### The shebang is invalid

The first two bytes must be `#!`, the interpreter must exist, and the file must use Unix line endings. Prefer `/bin/sh` unless the script intentionally requires Bash.

```bash
head -n 1 /etc/update-motd.d/60-local-context
file /etc/update-motd.d/60-local-context
test -x /bin/sh
```

##### The script has a syntax or runtime error

```bash
sudo sh -n /etc/update-motd.d/60-local-context
sudo env -i PATH=/usr/sbin:/usr/bin:/sbin:/bin \
  /etc/update-motd.d/60-local-context
sudo run-parts --lsbsysinit --verbose /etc/update-motd.d
```

MOTD scripts inherit a restricted login context and must not depend on aliases, interactive shell initialization, a caller's working directory, or user-specific environment variables. Send only intended banner content to standard output; reserve standard error for actionable diagnostics.

##### Scripts execute in an unexpected order

Compare bytewise lexical sorting with `run-parts` output. Use fixed-width prefixes (`05`, `50`, `95`) and avoid ambiguous forms such as mixing `5-*` with `05-*`.

```bash
LC_ALL=C find /etc/update-motd.d -maxdepth 1 -type f -printf '%f\n' | sort
run-parts --lsbsysinit --test /etc/update-motd.d
```

If directory order differs from the displayed login, inspect the active PAM configuration and verify that no additional static MOTD or `motd_dir` is appended.

#### MOTD engineering notes

- Keep login output concise and reserve it for identity, actionable maintenance state, and exceptional conditions.
- Remove noise only after identifying the message owner and the monitoring control that replaces its signal.
- Preserve vendor files; express suppression through executable permissions and record that policy in configuration management.
- Favor composition through locally owned fragments over modifying package-managed scripts.
- Document every custom prefix, data source, owner, latency expectation, and disablement decision so upgrades and incident responders can reconstruct intent.

## Validation

```bash
grep -E '^(PRETTY_NAME|VERSION_CODENAME)=' /etc/os-release
uname -r
dpkg-query -W linux-image-generic
sudo apt update
apt list --upgradable
test ! -e /run/reboot-required
systemctl is-enabled apt-daily.timer apt-daily-upgrade.timer
hostnamectl status
timedatectl status
chronyc tracking
systemctl --failed
```

Expected state:

- Ubuntu 26.04 LTS (`resolute`) is installed.
- The current kernel corresponds to the installed generic kernel meta-package.
- Package indexes refresh without error and no unexpected updates remain.
- No reboot is pending.
- Automatic update timers are enabled and no unresolved unattended-upgrade error exists.
- The hostname and UTC timezone are correct.
- The clock is synchronized.
- Network, DNS, and HTTPS egress work.
- No system unit is unexpectedly failed.

## Troubleshooting

### Package index refresh fails

Confirm DNS, system time, routes, and source suites. TLS failures commonly follow a wrong clock; `404` responses commonly indicate a wrong suite or stale mirror. Disable an untrusted third-party source only after recording it.

```bash
timedatectl status
resolvectl query archive.ubuntu.com
ip route
sudo apt update
```

### Server does not return after reboot

Use the provider console. Inspect the boot journal and failed units before changing files from rescue mode.

```bash
systemctl --failed
journalctl -b -p warning..alert --no-pager
journalctl -b -u systemd-networkd --no-pager
```

### Cloud-init is still running

Do not kill it during initial provisioning. Inspect its status and logs; a provider datasource or package lock may still be active.

```bash
cloud-init status --long
sudo journalctl -u cloud-init -u cloud-final --no-pager
sudo tail -n 200 /var/log/cloud-init-output.log
```

## Lessons learned

- A new VPS is not necessarily current.
- Reboot early, before the server carries data or workloads.
- Record the original network and repository state before changing it.
- Treat unexpected package removal as a diagnostic signal, not routine cleanup.
- Use multiple network tests; ICMP is not a substitute for DNS and application-layer checks.

## References

- [Ubuntu package management](https://documentation.ubuntu.com/server/how-to/software/package-management/)
- [Ubuntu automatic updates](https://documentation.ubuntu.com/server/how-to/software/automatic-updates/)
- [Ubuntu time synchronization](https://documentation.ubuntu.com/server/explanation/networking/about-time-synchronisation/)
- [Ubuntu `pam_motd` reference](https://documentation.ubuntu.com/server/reference/other-tools/pam-motd/)
- [Ubuntu `update-motd` manual page](https://manpages.ubuntu.com/manpages/resolute/en/man5/update-motd.5.html)
- [Ubuntu `overlayroot` package](https://packages.ubuntu.com/resolute/overlayroot)
- [Ubuntu 26.04 LTS release notes](https://documentation.ubuntu.com/release-notes/26.04/)
- [cloud-init status command](https://docs.cloud-init.io/en/latest/reference/cli.html#status)
