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

## Alerting

Every scheduled run logs one result line: `ikhaya-check: PASS rc=0` or `ikhaya-check: FAIL rc=N`. Alloy ships the journal to Grafana Cloud, and the Grafana alert rule "ikhaya health check failed" reads the latest result. Any `rc` above 0 fires an email. The next PASS resolves it.

When a scheduled run fails, `sudo systemctl start ikhaya-check.service` also reports "Job ... failed". That is expected: the service exits with the playbook's error code on purpose.

To read the latest results:

```bash
journalctl -u ikhaya-check.service --no-pager | grep 'ikhaya-check:' | tail -5
```

## Drill

To prove the whole path works, from failed check to email:

1. Lower one limit in the private file (for example, images per app to 1).
2. Run `sudo systemctl start ikhaya-check.service`. The result line shows `FAIL`.
3. Wait for the FIRING email (within about 5 minutes).
4. Put the limit back and run the service again. The result line shows `PASS`, and a Resolved email follows.

| Date | Result |
| --- | --- |
| 2026-12-16 | Check failed at 13:46, FIRING email at 13:48. Limit restored, PASS at 13:49, alert resolved. |
