# 06 — Docker Engine

## Purpose

Install and validate a vendor-supported Docker Engine, Buildx, and Compose baseline from Docker's official Ubuntu repository.

## Background

Ubuntu provides a `docker.io` package maintained on Ubuntu's release cadence. Docker publishes `docker-ce` and related packages from its own repository, with its own tested dependency set and current installation documentation. Mixing these package families creates conflicts around the daemon, CLI, containerd, and runc.

Docker is part of operating-system preparation because it changes host-level services, privileged groups, storage, network namespaces, packet-filter rules, update sources, and the attack surface. Containers and Compose definitions deployed on top of it are application concerns and remain outside this playbook.

## Engineering rationale

This standard uses only Docker's stable official APT repository. It does not install `docker.io`, the convenience installation script, manually downloaded packages, Docker Desktop, or mixed container runtimes.

The official repository provides a repeatable signing key, deb822 source definition, explicit package set, and normal APT upgrades. The convenience script is designed for development and fast setup, not a long-lived production baseline.

The administrator may join the `docker` group for operational convenience, but that membership is explicitly treated as root-equivalent: a Docker user can mount the host filesystem or start privileged containers. Only trusted administrators belong to it.

### Package trust and privilege boundaries

```mermaid
flowchart LR
    K["Docker signing key"] --> A["APT signature verification"]
    R["Official deb822 repository"] --> A
    A --> P["Docker package set"]
    P --> C["containerd service"]
    P --> D["Docker daemon"]
    C --> D
    G["Trusted docker-group member"] --> API["Root-equivalent Docker API"]
    API --> D
    D --> H["Host storage and network namespaces"]
    D --> N["Docker-managed packet-filter rules"]
    N --> E["Published container exposure"]
```

Repository trust controls which privileged binaries enter the host. Docker API
access controls who can direct those binaries after installation; both are
security boundaries and require separate validation.

## Requirements

- Ubuntu 26.04 LTS 64-bit on a Docker-supported architecture.
- The OS baseline is fully updated and not awaiting reboot.
- HTTPS egress to Docker's repository and registry.
- UFW policy has been reviewed with the Docker bypass warning understood.
- No application data exists under an earlier Docker installation unless a migration plan has been approved.

## Procedure

### 1. Inspect and remove conflicting packages

Record any existing runtime before removal. On a new Golden Server, no containers or images should exist yet.

```bash
dpkg-query -W -f='${binary:Package}\t${Version}\n' 'docker*' 'containerd*' 'runc' 2>/dev/null
command -v docker || true
sudo systemctl status docker containerd --no-pager || true
```

Remove packages that conflict with Docker's supported bundle. A report that a package is not installed is harmless.

```bash
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do
    sudo apt remove "$pkg"
done
```

Do not delete `/var/lib/docker` or `/var/lib/containerd` as routine cleanup. Those paths may contain data from a previous installation and require an explicit retention decision.

### 2. Install repository prerequisites and the signing key

```bash
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

The key is downloaded over HTTPS from Docker's documented origin and scoped to this repository through `Signed-By`; it is not added to a global APT trust store.

### 3. Add the official deb822 repository

This source definition derives the architecture and Ubuntu codename from the running system. On Ubuntu 26.04, the suite must resolve to `resolute`.

```bash
. /etc/os-release
ARCHITECTURE="$(dpkg --print-architecture)"
CODENAME="${UBUNTU_CODENAME:-$VERSION_CODENAME}"
printf '%s\n' \
    'Types: deb' \
    'URIs: https://download.docker.com/linux/ubuntu' \
    "Suites: ${CODENAME}" \
    'Components: stable' \
    "Architectures: ${ARCHITECTURE}" \
    'Signed-By: /etc/apt/keyrings/docker.asc' \
    | sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null
```

The resulting configuration is:

```deb822
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: resolute
Components: stable
Architectures: amd64
Signed-By: /etc/apt/keyrings/docker.asc
```

The architecture line varies legitimately on ARM and other supported platforms.

Refresh indexes and confirm APT sees Docker's origin.

```bash
sudo apt update
apt-cache policy docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Stop if the candidate does not come from `download.docker.com` or if APT reports a signing error.

### 4. Install the official packages

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now containerd.service docker.service
```

The package set is explicit:

- `docker-ce`: Engine daemon;
- `docker-ce-cli`: command-line client;
- `containerd.io`: Docker-supported container runtime bundle;
- `docker-buildx-plugin`: current extended build interface;
- `docker-compose-plugin`: the Compose v2 subcommand.

### 5. Grant trusted administrator access

Inspect the group before changing it.

```bash
getent group docker
sudo usermod --append --groups docker admin
```

Log out and open a new SSH session so the supplementary group is applied. Do not loosen the Docker socket permissions.

```bash
exit
```

After reconnecting:

```bash
id
stat -c '%U:%G %a %n' /var/run/docker.sock
docker version
```

### 6. Run the vendor smoke test

```bash
docker run --rm hello-world
docker image ls hello-world
```

The test proves client-to-daemon access, registry DNS and TLS, image download, container creation, execution, and cleanup. It does not validate production storage, application networking, resource limits, or backup behavior.

## Validation

```bash
grep -E '^(URIs|Suites|Components|Signed-By):' /etc/apt/sources.list.d/docker.sources
apt-cache policy docker-ce containerd.io
dpkg-query -W -f='${binary:Package}\t${Version}\n' docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl is-enabled docker.service containerd.service
systemctl is-active docker.service containerd.service
systemctl status docker.service containerd.service --no-pager
docker version
docker info
docker buildx version
docker compose version
docker run --rm hello-world
docker ps --all
sudo ss -lntup
sudo ufw status verbose
```

Expected state:

- All Docker packages come from Docker's stable official repository.
- The daemon and containerd are enabled and active.
- The named administrator can access Docker without changing socket modes.
- Engine, Buildx, and Compose report versions.
- The smoke-test container exits successfully and is removed.
- No unexpected public listener or published container port exists.

## Troubleshooting

### APT reports no release file or no installation candidate

Confirm Ubuntu 26.04 is supported in Docker's current documentation, the codename is `resolute`, the architecture is supported, and the source file has no shell placeholders left in it.

```bash
. /etc/os-release
printf '%s\n' "$VERSION_CODENAME" "$(dpkg --print-architecture)"
sudo sed -n '1,120p' /etc/apt/sources.list.d/docker.sources
sudo apt update
```

### Repository signature verification fails

Check system time, HTTPS connectivity, file readability, and source `Signed-By`. Re-download the key only from the URL in Docker's current official Ubuntu instructions. Do not use an insecure repository flag or global trusted key as a workaround.

```bash
timedatectl status
ls -l /etc/apt/keyrings/docker.asc
curl --fail --silent --show-error --head https://download.docker.com/linux/ubuntu/dists/resolute/InRelease
```

### Docker access is denied after group addition

Confirm the new login received the group and the socket retains packaged ownership. Reconnect rather than changing the socket to world-writable.

```bash
id
getent group docker
stat -c '%U:%G %a %n' /var/run/docker.sock
```

### A published port bypasses UFW

This is a known Docker networking behavior. Inspect publications and packet-filter rules. Bind internal services to loopback or implement an externally tested `DOCKER-USER` policy as part of application deployment.

```bash
docker ps --format 'table {{.Names}}\t{{.Ports}}'
sudo iptables -S DOCKER-USER
```

## Lessons learned

- Package provenance is part of the server baseline.
- Never mix Ubuntu's Docker packages with Docker's packages.
- A successful `hello-world` run is a smoke test, not a production acceptance test.
- Membership in the Docker group is privileged access and must be reviewed like sudo.
- Docker changes host firewall behavior; every published port requires external validation.

## References

- [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Linux post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/)
- [Docker packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
- [Docker daemon attack surface](https://docs.docker.com/engine/security/#docker-daemon-attack-surface)
- [Docker Compose plugin](https://docs.docker.com/compose/install/linux/)
