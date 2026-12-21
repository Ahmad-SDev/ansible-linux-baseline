# ansible-linux-baseline

[![CI](https://github.com/Ahmad-SDev/ansible-linux-baseline/actions/workflows/ci.yml/badge.svg)](https://github.com/Ahmad-SDev/ansible-linux-baseline/actions/workflows/ci.yml)

Ansible roles that take a fresh Debian or Ubuntu server to a sane starting point: admin users with SSH keys, a hardened sshd, an nftables firewall that drops by default, automatic security updates, and Prometheus node_exporter. Every change is tested with Molecule on Debian 12 and Ubuntu 24.04, including a second run that must change nothing.

## Roles

| Role | What it does |
| --- | --- |
| `common` | base packages, timezone, unattended security upgrades, network sysctl hardening (rp_filter, no redirects, SYN cookies) |
| `users` | admin accounts in `sudo`, exclusive `authorized_keys` (unlisted keys are removed), sudoers file checked with `visudo` before it is written |
| `ssh` | drop-in sshd config: no root login, no passwords, `AllowUsers`, fewer auth tries; validated with `sshd -t` before restart |
| `firewall` | nftables `inet` table with a drop policy; SSH always stays open; extra ports globally or per source address |
| `node_exporter` | downloads a pinned release, checks it against the upstream `sha256sums.txt`, runs it as a locked-down systemd service |

Two things guard against locking yourself out. The `ssh` role refuses to turn off password login when no admin has a key, and the firewall always opens the SSH port, even if it is missing from the lists.

The firewall only replaces its own `inet baseline` table. It never flushes the whole ruleset, so it is safe on hosts where Docker or k3s write their own nftables rules.

## Use

```bash
ansible-galaxy collection install -r requirements.yml
cp -r inventory/example inventory/prod   # then edit hosts and group_vars
ansible-playbook -i inventory/prod/hosts.yml site.yml --check --diff
ansible-playbook -i inventory/prod/hosts.yml site.yml
```

The main variables, with the rest in each role's `defaults/main.yml`:

```yaml
users_admins:
  - name: deploy
    ssh_keys:
      - "ssh-ed25519 AAAA... deploy@laptop"

ssh_port: 22
firewall_allowed_tcp: [80, 443]
firewall_source_rules:
  - port: 9100          # node_exporter, only for the Prometheus server
    from: 192.0.2.20/32

node_exporter_version: "1.9.1"
```

## Tests

```bash
pip install ansible-core molecule "molecule-plugins[docker]" docker
molecule test
```

Molecule starts systemd containers for Debian 12 and Ubuntu 24.04, applies the playbook, applies it again to prove it is idempotent, then checks the result:

- `sshd -T` reports no root login, no password login and the right `AllowUsers`
- the admin key is in `authorized_keys` and `visudo -c` passes
- the nftables table has a drop policy and only the expected open ports
- node_exporter answers on `/metrics`

CI runs `yamllint`, `ansible-lint` (production profile) and the Molecule suite on every push and pull request.

## License

MIT
