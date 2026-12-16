# Runbook: container image updates and clean-up

How every container image on ikhaya is updated, checked, rolled back and cleaned up. Applies to the resume site, cloudflared and Vaultwarden.

## Rules
- Images are pinned to an exact tag. Never `latest`.
- Every version change is a pull request in this repo. The server only runs what `main` says.
- Keep the running image **plus one rollback** per service. Remove the rest.
- Confirm the file says the new version **before** `up -d`.

## Update: third-party image (Dependabot PR)
1. Open the Dependabot PR. Read the release notes. **Files changed** must show only the image line.
2. Wait for all required checks to pass, then comment what you checked and squash and merge.
3. Vaultwarden only: take the manual backup in `vaultwarden.md` first.
4. On ikhaya:
   ```bash
   cd ~/ikhaya-platform && git switch main && git pull
   grep image compose/<service>/compose.yaml      # must show the new tag
   cd compose/<service>
   sudo docker compose pull
   sudo docker compose up -d
   sudo docker compose logs --since 2m
   ```
5. Verify for that service (table below), then run `ansible-playbook check.yml -K` from `ansible/`.

| Service | Healthy when |
|---|---|
| resume-site | `curl -s http://127.0.0.1:8081/healthz` returns `ok`; the public site returns `200` |
| cloudflared | logs show the new version and the tunnel connections registered; the public site returns `200` |
| vaultwarden | `docker ps` shows `(healthy)`; a client syncs and opens an item |

## Update: resume site (own image)
1. In `resume-site`: branch, change, test locally, pull request, wait for green, squash and merge.
2. CI publishes `ghcr.io/anelehina/resume-site:sha-<first 7 characters of the merge commit>`. That is the tag, not the image digest (`sha256:...`).
3. In this repo: a branch `chore/resume-site-sha-xxxxxxx`, change the tag in `compose/resume-site/compose.yaml`, then step 4 and 5 above.
4. Check the live site with a hard refresh. Bump `?v=` on changed CSS, JS and PDF links so the CDN serves the new files.
5. Pull request with What / Why / Checked on the host / Rollback, wait for green, squash and merge.

## Rollback
1. Revert the pull request on GitHub (or change the tag back on a branch).
2. On ikhaya: `git pull`, `grep image`, then `sudo docker compose up -d`. The previous image is still on disk, so no download is needed.
3. Vaultwarden: if the new version migrated the database, restore the backup (`vaultwarden.md`).

## Clean-up
After the new version has run without problems for a few days:
```bash
sudo docker ps --format 'table {{.Names}}\t{{.Image}}'          # what is running
sudo docker image ls --format 'table {{.Repository}}:{{.Tag}}\t{{.Size}}\t{{.CreatedSince}}'
sudo docker image rm <image:tag> [<image:tag> ...]               # all but running + one rollback
sudo docker image prune -f                                        # unnamed leftovers only
```
Docker refuses to remove an image that a container uses, so a running service can't be removed by mistake. Never use `docker system prune -a`: it also removes the rollback images.

## Registry login (private resume-site image)
ikhaya pulls with a read-only registry token that expires. Before it expires: create a new token with read access to packages only, run `sudo docker login ghcr.io` and paste it at the hidden prompt (never on the command line), confirm a pull works, then revoke the old token.
