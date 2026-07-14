# AGENTS.md

## Repository mission

Maintain a production-grade, provider-aware playbook for preparing a fresh
Ubuntu 26.04 LTS server as a secure, reproducible, Docker-ready baseline.

This repository is an operational engineering standard for experienced
administrators. It is not a beginner tutorial, a collection of disconnected
commands, or an application deployment guide.

Application configuration, databases, reverse proxies, observability stacks,
business data, and project secrets remain outside scope unless the repository
scope is explicitly changed.

These instructions apply to the entire repository.

## Working language and audience

- Write all repository content in English, even when the user communicates in
  another language.
- Write for engineers already familiar with Linux administration, networking,
  systemd, package management, and SSH.
- Explain architecture, operational consequences, ordering constraints, and
  failure modes. Do not spend space explaining elementary shell concepts.
- Prefer precise, direct language. Avoid marketing language, filler, generic
  advice, and unsupported claims such as "best", "secure", or "production
  ready" without stating the control that provides the property.
- Use Ubuntu terminology and current command names exactly.

## Start every task with context

Before changing documentation:

1. Read `README.md`.
2. Read the complete target document, not only the requested insertion point.
3. Inspect any chapter coupled to the proposed change.
4. Inspect `docs/09-validation.md` and `docs/10-troubleshooting.md` when the
   change affects the build result, remote access, exposure, or recovery.
5. Check `appendix/useful-commands.md` and `appendix/references.md` before
   duplicating reusable material.
6. Preserve unrelated user changes and the existing document structure.

Place new material in the existing chapter whenever it belongs to an existing
workflow. Create a new document only when the subject has an independent
purpose, lifecycle, procedure, validation model, and troubleshooting surface.
Do not create a new file merely because a section is long.

## Chapter ownership

Use this map when deciding where a change belongs and which other documents
may require a synchronized update.

<!-- markdownlint-disable MD013 -->

| Subject | Primary document | Commonly coupled documents |
| --- | --- | --- |
| OS baseline, packages, kernel, time, identity, MOTD | `docs/01-server-preparation.md` | `docs/09-validation.md`, `docs/10-troubleshooting.md` |
| Provider console, network controls, snapshots, recovery | `docs/02-provider-notes.md` | `docs/05-ufw-firewall.md`, `docs/09-validation.md`, `docs/10-troubleshooting.md` |
| Accounts, sudo, keys, root access | `docs/03-user-management.md` | `docs/04-ssh-hardening.md`, `docs/09-validation.md` |
| OpenSSH policy, ports, socket activation | `docs/04-ssh-hardening.md` | `docs/05-ufw-firewall.md`, `docs/07-fail2ban.md`, `docs/09-validation.md`, `docs/10-troubleshooting.md` |
| Host ingress policy and exposure | `docs/05-ufw-firewall.md` | `docs/02-provider-notes.md`, `docs/06-docker.md`, `docs/09-validation.md`, `docs/10-troubleshooting.md` |
| Docker repository, engine, privileges, networking | `docs/06-docker.md` | `docs/05-ufw-firewall.md`, `docs/09-validation.md`, `docs/10-troubleshooting.md` |
| Fail2Ban policy and enforcement | `docs/07-fail2ban.md` | `docs/04-ssh-hardening.md`, `docs/05-ufw-firewall.md`, `docs/09-validation.md` |
| Forward DNS, reverse DNS, propagation | `docs/08-dns.md` | `docs/02-provider-notes.md`, `docs/09-validation.md`, `docs/10-troubleshooting.md` |
| Acceptance criteria and evidence | `docs/09-validation.md` | Every operational chapter |
| Diagnosis and recovery | `docs/10-troubleshooting.md` | Every operational chapter |

<!-- markdownlint-enable MD013 -->

Do not duplicate an entire procedure across chapters. Keep the authoritative
procedure in its owner document and use a concise cross-reference elsewhere.

## Required document structure

Operational chapters follow this structure unless there is a strong reason to
deviate:

1. `Purpose`
2. `Background`
3. `Engineering rationale`
4. `Requirements`
5. `Procedure`
6. `Validation`
7. `Troubleshooting`
8. `Lessons learned`
9. `References`

Integrate steps in dependency order. A command that depends on earlier state
must appear after that state is established. Number procedure steps when they
form a sequence; use descriptive subsections when material explains a component
inside one step.

Each substantial procedure must answer:

- What state is being changed?
- Why is this design selected?
- What must be inspected before changing it?
- What is the safe execution order?
- How is syntax or configuration validated before activation?
- How is the effective live state verified afterward?
- What can fail, and how is access recovered?
- Which evidence proves completion?

## Engineering principles

- Prefer small, locally owned configuration fragments over editing
  package-managed defaults.
- Inspect package ownership before modifying or suppressing vendor files.
- Preserve vendor files where practical. Express local policy through supported
  overrides, drop-ins, executable permissions, or configuration management.
- Distinguish installed configuration, effective configuration, and live
  runtime state. None is a substitute for the others.
- Treat execution order as part of the control. Document transitions so an
  operator cannot accidentally remove the working path before proving the new
  one.
- Prefer reversible changes and state the rollback or recovery path before a
  risky activation step.
- Treat provider controls and host controls as independent layers. Confirm both
  when diagnosing reachability.
- Favor composition over monolithic files, but explain each subsystem's actual
  precedence rules rather than assuming every `.d` directory behaves alike.
- Keep login and authentication paths deterministic and fast. Cache expensive
  status collection outside the login path.
- Document intentional exceptions and their owner. An unexplained exception is
  configuration drift.

## Remote-access safety

Any change that can affect SSH, routing, firewall policy, PAM, name resolution,
or boot must include the appropriate safeguards:

- Verify provider console or recovery access first.
- Keep the current SSH session open.
- Use a second terminal for the new connection test.
- Add the new permitted path before removing the old one.
- Validate configuration syntax before restarting or reloading a component.
- Check effective configuration and live listeners after activation.
- Check both IPv4 and IPv6 when either may be enabled.
- Remove transitional access only after an independent connection succeeds.
- State the recovery commands or provider-console path for a failed change.

Never present a blind service restart as the first diagnostic action. Inspect
configuration, units, sockets, listeners, firewall state, dependencies, and
logs first.

## Command and configuration standards

- Commands must be suitable for Ubuntu 26.04 LTS unless a version difference is
  explicitly documented.
- Use `sudo` consistently for operations that require privilege. Do not assume
  an interactive root shell unless the procedure explicitly establishes one.
- Use long command options where they materially improve clarity.
- Separate operations when separate output helps isolate failures. Do not hide
  an earlier failure inside a long command chain.
- Show inspection commands before destructive or access-affecting commands.
- Include dry-run or syntax-check commands when the software provides them.
- Prefer `sudoedit` for manual edits and explicit ownership and mode checks for
  newly created privileged files.
- Use root ownership for system-wide executable hooks and configuration unless
  the package requires another owner.
- Do not use `curl | sh`, unverified downloads, deprecated key-management
  patterns, or unpinned third-party installation scripts.
- Do not add `-y` merely for convenience. Operators must be able to review
  package removals, dependency changes, and security-relevant prompts.
- Keep shell examples non-interactive where validation or automation requires
  deterministic output.
- Use POSIX `sh` for portable fragments unless Bash features are intentional;
  match the shebang to the syntax.
- Ensure multiline commands can be copied exactly as rendered.
- Send expected banner or report content to standard output and diagnostics to
  standard error where the execution framework distinguishes them.

Use safe documentation placeholders:

- IPv4: `203.0.113.0/24`, `198.51.100.0/24`, or `192.0.2.0/24`.
- IPv6: `2001:db8::/32`.
- DNS: `example.com` and its subdomains.
- Users and ports: retain the repository conventions such as `admin` and
  `2222`, and remind operators to replace them where necessary.

Never place real credentials, private keys, tokens, provider identifiers,
personal addresses, or production secrets in examples, output, fixtures, or
commits. Warn when a command can print sensitive state.

## Ubuntu-specific accuracy

Ubuntu behavior is release- and package-version-sensitive. Verify, rather than
infer, details involving:

- systemd units, generators, socket activation, and drop-in precedence;
- OpenSSH effective settings and the relationship between `ssh.socket` and
  `ssh.service`;
- deb822 APT sources, signing keys, suites, and repository support;
- UFW behavior across IPv4, IPv6, forwarding, and Docker-managed rules;
- cloud-init completion and provider image customization;
- kernel, reboot-required, unattended-upgrade, and update-notifier state;
- PAM, `update-motd`, and login-time hooks;
- current default packages and services in Ubuntu 26.04 images.

When official documentation and a live server differ, do not silently choose
one. Record the release and package version, inspect the effective local state,
and document the conditional behavior.

## Source policy

Technical facts that may change must be revalidated before publication. Use
sources in this order:

1. Ubuntu 26.04 documentation, man pages, package metadata, and release notes.
2. Upstream vendor documentation for the installed component.
3. Official provider documentation for provider-specific controls.
4. Standards documents or primary project repositories when necessary.

Use blogs, forum posts, issue comments, and search summaries only to locate
primary evidence or to document a known unresolved defect. Do not base the
normal production procedure on an unverified secondary source.

Prefer links that target the exact release or a maintained canonical page. Add
references to the affected chapter. Add them to `appendix/references.md` when
they are useful across multiple chapters. Do not add a reference that was not
used to support or verify the text.

Avoid claiming that a package, script, unit, port, or policy is always present.
State whether it is a release default, image-dependent, package-provided,
conditional, or locally selected.

## Validation requirements for documentation changes

Validate in proportion to the change. At minimum:

- Read the rendered logical flow around the edit.
- Confirm heading hierarchy, fenced-code closure, lists, tables, and relative
  links.
- Run a Markdown linter or equivalent structural check. Preserve the
  repository's existing prose line-length convention and do not reflow
  unrelated paragraphs solely to satisfy a default linter rule.
- Syntax-check every new shell script with its declared interpreter.
- Check configuration examples with the component's native validator when an
  appropriate environment is available.
- Verify internal links and anchors after renaming headings.
- Verify external references and prefer their canonical redirect targets.
- Confirm that commands do not contain local workstation paths or accidental
  secrets.
- Confirm that validation tests live state, not only file contents.
- Confirm that troubleshooting covers the main failure modes introduced by the
  procedure.

Do not claim that Linux-specific commands were executed successfully when the
available environment is not the documented Ubuntu target. In that case,
report which checks were static and which require validation on an Ubuntu 26.04
server.

When a change alters the Golden Server acceptance state, update
`docs/09-validation.md`. When it introduces a meaningful recovery scenario,
update `docs/10-troubleshooting.md`. When it adds a reusable diagnostic command,
consider `appendix/useful-commands.md`.

## Editing discipline

- Make the smallest coherent change that fully handles the requested subject.
- Preserve existing terminology, examples, heading style, and chapter scope.
- Do not renumber chapters or rename files without updating every incoming link.
- Do not rewrite unrelated content while adding a section.
- Do not introduce tooling, automation, CI, or new dependencies unless the user
  requests them or they are necessary to validate the requested deliverable.
- Do not convert the manual playbook into Ansible, cloud-init, or image-building
  automation unless explicitly requested. Automation may follow only after the
  documented behavior is stable.
- If a requested approach would create a lockout risk, insecure default, false
  operational claim, or conflict with current Ubuntu behavior, explain the
  evidence and implement the safe equivalent within scope.

## Definition of done

A documentation change is complete only when:

- It belongs in the selected document and fits the workflow order.
- The rationale and production trade-offs are explicit.
- Commands use safe placeholders and correct privilege context.
- Risky changes have preflight checks, staged activation, validation, and a
  recovery path.
- Effective and live state are validated separately where relevant.
- Coupled chapters and checklists are updated or intentionally left unchanged
  for a stated reason.
- New technical claims are supported by current primary sources.
- Shell, Markdown structure, links, and examples have been checked.
- No secret, personal value, unrelated edit, or unnecessary new file was added.
