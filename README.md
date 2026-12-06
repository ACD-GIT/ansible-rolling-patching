# Ansible Rolling Patching

Patch a fleet of Linux servers in small batches without taking a whole site down, and back up network switch configs before the change window.

This is the pattern I use for keeping 150+ devices patched across many sites: patch a slice at a time, prove each host is healthy before moving on, and stop automatically if too many hosts fail.

## What it does

- **Rolling batches.** `serial: 20%` with `max_fail_percentage: 10`. If more than 10% of a batch fails, the run stops before it touches the next batch.
- **Maintenance window guard.** The run refuses to start outside the configured window (including windows that cross midnight) unless you pass `-e patch_ignore_window=true` for an approved emergency change.
- **Pre-checks.** Skips hosts with too little free space on `/` and records the running kernel.
- **RHEL and Debian families.** `dnf` (optionally security-only, with excludes) or `apt dist-upgrade`.
- **Reboots only when needed.** Uses `needs-restarting -r` on RHEL and `/var/run/reboot-required` on Debian/Ubuntu.
- **Post-checks.** Required services must be running and required ports must answer before a host counts as done.
- **Optional drain/undrain hooks** to pull a host out of a load balancer while it patches.
- **Markdown report** in `reports/` with the packages changed, reboot status and kernel per host.
- **Switch config backups.** `backup-network-configs.yml` saves each Cisco IOS running-config with a timestamp.

## Usage

```bash
ansible-galaxy collection install -r requirements.yml
cp inventory/hosts.example.yml inventory/hosts.yml   # git-ignored

# Dry run one site
ansible-playbook playbooks/patch-linux.yml --limit site_north --check

# Security updates only, kernel held back
ansible-playbook playbooks/patch-linux.yml -e patch_security_only=true -e '{"patch_exclude":["kernel*"]}'

# Switch backups (credentials from Ansible Vault)
ansible-playbook playbooks/backup-network-configs.yml --ask-vault-pass
```

Override `patch_required_services` and `patch_required_ports` per group in `inventory/group_vars/` so web servers check `nginx` on 443, database servers check `postgresql` on 5432, and so on.

## Layout

```
playbooks/patch-linux.yml             rolling patch play + report
playbooks/backup-network-configs.yml  Cisco IOS config backups
roles/patch/                          pre-checks, dnf/apt, reboot, verification
inventory/group_vars/all.yml          window, batch size, checks
playbooks/templates/report.md.j2      per-run report
```

CI runs `ansible-playbook --syntax-check` and `ansible-lint` on every push.
