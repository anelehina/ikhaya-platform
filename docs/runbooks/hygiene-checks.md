# Runbook: hygiene checks

`ansible/check.yml` checks that ikhaya matches its intended state (firewall, SSH, services). The hygiene checks at the end of it catch the slow problems that build up between changes.

## What is checked, and why

| Check | Why it matters |
| --- | --- |
| Root disk has headroom | Images, logs and backups fill the disk slowly. A full disk stops Docker and the database. |
| Memory has headroom | A host short of memory kills containers without warning. |
| Every container is running, none unhealthy | A stopped or unhealthy container means a service is down, even if the host looks fine. |
| Each app keeps only the running image plus one rollback | Old images waste disk. One rollback is all the image runbook needs. |
| A recent Vaultwarden backup exists | A backup that is too old is not a backup. |
| No reboot pending for too long | Security updates for the kernel and core libraries only apply after a reboot. |

## Where the limits live

The numbers (how full, how old, how many) are kept out of this public repo (decision 29). They live in `ansible/group_vars/homelab/limits.yml` on the server, which Git ignores. A copy is kept in the private notes repo.

The file defines one `hygiene` map with these keys:

- `disk_max_used_pct`
- `mem_min_available_pct`
- `images_per_app_max`
- `backup_dir`
- `backup_max_age_days`
- `reboot_pending_max_days`

If the file is missing, the first hygiene check fails and says so.

## Run it

From the `ansible/` folder:

```bash
ansible-playbook check.yml -K --check
ansible-playbook check.yml -K
```

The playbook is read-only, so both runs change nothing. The scheduled timer runs it as well.

## When a check fails

Ansible stops at the first failed check, so fix it and run again to see the rest.

| Failure | Fix |
| --- | --- |
| Disk or too many images | Clean up images: see [images.md](images.md). |
| Memory | Find the heavy container with `sudo docker stats --no-stream`. |
| Container not running or unhealthy | Read its logs with `sudo docker logs`, then restart it with compose. |
| No recent backup | Take a Vaultwarden backup as in [images.md](images.md). |
| Reboot pending | Plan a reboot, then confirm every container came back. |

## Drill

To prove a check really fails, lower one limit in the private file (for example, images per app to 1), run the playbook, and see it fail. Then put the limit back and run it again to see it pass.
