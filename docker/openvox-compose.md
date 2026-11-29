# Docker Host Configs Under OpenVox: As Built Reference

Since November 2026, every config and compose file under `~/docker` on cli-docker is managed
by OpenVox. App data folders and Docker volumes are not managed. The old hand kept compose
repo was deleted once a file by file compare showed nothing in it was left uncovered.

## Rules of thumb

* Change a config in the OpenVox repo, never on the host. Hand edits are reverted on the next
  agent run.
* Every stack follows the same pattern. A file resource renders the compose file from a
  template, and a `refreshonly` exec runs `docker compose up -d` only when that file changes.
  Watchtower image updates don't touch the files, so the execs stay quiet in normal operation.
* Images stay on `:latest` (Cloudflare DDNS on its stable major tag), and Watchtower updates
  them weekly.
* Each template was proven byte for byte against the hand made file before it went live,
  using the live owner, group and mode. Every first run changed nothing: no exec fired and no
  container was recreated. The proof was a sha256 match of the rendered template, and for
  files with a secret, a sha256 match of a masked copy hashed on the host itself.

## Stacks and profiles

| Stack | Profile | Files OpenVox writes | Exec |
|---|---|---|---|
| Portainer | `profile::portainer` | compose | `portainer_compose_up` |
| Prometheus and pve-exporter | `profile::prometheus_env` | compose, .env, staged `prometheus.yml` and `proxmox_alerts.yml` | `prometheus_compose_up`, `prometheus_config_sync` |
| Alertmanager | `profile::alertmanager` | compose, staged `alertmanager.yml` | `alertmanager_compose_up`, `alertmanager_config_sync` |
| Watchtower | `profile::watchtower` | compose (Sensitive, notification URL from eyaml) | `watchtower_compose_up` |
| Vaultwarden | `profile::vaultwarden` | compose, .env (admin token from eyaml) | `vaultwarden_compose_up` |
| Pi-hole | `profile::pihole_env` | compose, .env | `pihole_compose_up` (compose file only) |
| Gitea | `profile::gitea` | compose | `gitea_compose_up` |
| NPM | `profile::npm` | compose | `npm_compose_up` |
| Media stack | `profile::arr_stack` | compose, .env, config folders | `arr_stack_compose_up` |
| Tautulli | `profile::tautulli` | compose, config folder | `tautulli_compose_up` |
| Seerr | `profile::seerr` | compose, config folder | `seerr_compose_up` |
| Cloudflare DDNS | `profile::cloudflare_ddns` | compose, .env | `cloudflare_ddns_compose_up` |

Every .env is mode 0600 or 0640 with `show_diff` off, and its content is wrapped in
`Sensitive`, so no secret reaches agent output, reports or diffs.

Left alone on purpose: the named volumes (NPM config and certificates, Gitea data, Pi-hole
data, Portainer data), the Vaultwarden data folder, the anonymous Alertmanager volume, the
contents of the app config folders, and Gitea's read only timezone and localtime binds.

One known gap: the Pi-hole .env doesn't notify its compose up yet, so a new web password
reaches the container only after it's recreated by hand.

## Staged copy pattern for bind mounted configs

`prometheus.yml`, `proxmox_alerts.yml` and `alertmanager.yml` are single file bind mounts
into their containers. A Puppet file resource writes a temp file and renames it over the
target, which gives the file a new inode. The container keeps the old inode open and never
sees the change, the same problem as `sed -i`. So OpenVox never declares the live files.

Instead:

1. OpenVox writes a staged copy next to each live file (`prometheus.yml.puppet`,
   `proxmox_alerts.yml.puppet`, `alertmanager.yml.puppet`).
2. A sync exec runs only when a live file differs from its staged copy (`unless` is a `cmp`).
3. The exec saves the live file as `.prev` (`cp -p`), then copies the staged file in with
   `cat >`, which keeps the inode.
4. It checks the config inside the container (`promtool check config`, which also checks the
   rule file, or `amtool check-config`) and reloads with `docker exec <container> kill -HUP 1`
   only if the check passes.
5. If the check fails, the live files are restored from `.prev`, there's no reload, and the
   agent run reports the exec as failed. amtool's output is thrown away and replaced by a
   fixed message, since its errors can quote the webhook URL.

Never use `docker kill -s HUP`. It sets HasBeenManuallyStopped, so `unless-stopped` won't
restart the container after a reboot.

## eyaml keys (names only)

Values live in the node's eyaml file. `lookup_options` in the plain node data converts each
one to `Sensitive` before the class sees it.

| Key | Feeds |
|---|---|
| `profile::prometheus_env::pve_password` | pve-exporter .env |
| `profile::pihole_env::webpassword` | Pi-hole .env |
| `profile::tautulli::plex_token` | Tautulli compose |
| `profile::alertmanager::webhook_url` | Home Assistant webhook in alertmanager.yml |
| `profile::watchtower::notification_url` | Home Assistant webhook in the Watchtower compose |
| `profile::vaultwarden::admin_token` | Vaultwarden .env |
| `profile::cloudflare_ddns::api_token` | Cloudflare DDNS .env |
| `profile::container_check::ha_webhook_url` | the post boot container check |

The Alertmanager, Watchtower and Vaultwarden keys have no default on purpose. A missing key
fails the catalog compile instead of writing an empty value.

## How to change a config

1. Edit the template or file in the OpenVox repo. A secret goes into eyaml, never into a
   template.
2. Run `puppet parser validate` on any manifest you touched.
3. Commit and push to Gitea, then run the r10k deploy by hand.
4. Run a noop on the Docker host. The changed file and its compose up (or config sync) should
   be the only things listed.
5. Do the real run. A compose change recreates that stack's containers. A Prometheus or
   Alertmanager config change is a HUP, with no restart.
6. Check the service itself: the container list, the web UI, DNS, or the proxy hosts.

Changes stay out of the weekly patch window, the weekly backup window and the Watchtower run.

**Rollback:** revert the commit, push, deploy and run the agent. The previous template comes
back and the exec runs compose up with the old file. If the broken stack is Gitea itself,
disable the agent on the host first, restore the compose file by hand, run compose up, then
fix the repo and re-enable the agent. Gitea's SSH port doesn't go through the reverse proxy,
so a revert can still be pushed with NPM down.

## Retired stacks (November 2026)

Grafana, Loki with Promtail, InfluxDB and UniFi Poller had been stopped for a month and were
retired. The UniFi Poller scrape job came out of `prometheus.yml`, and the container check's
ignore list was emptied. Each stack was taken down without removing volumes. Its folder and
volumes were backed up to root only tarballs on the host, and then the volumes, folders and
images were removed. Grafana's database is in that backup in case the dashboards are wanted
again.
