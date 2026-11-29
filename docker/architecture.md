# Docker Architecture: As Built Reference

## Host

| Property | Value |
|---|---|
| Hostname | cli-docker.lab.local |
| IP | 10.0.0.11 |
| Proxmox | VM 110 on Cupcake |
| OS | Ubuntu Server |

## Overview

cli-docker is the main Docker host. Compose stacks live under `~/docker/`. Since November 2026, Puppet renders every compose and config file there from templates, so a rebuilt host comes back with the same services. See `openvox-compose.md`. Watchtower handles image updates on a weekly schedule (see below).

## Container inventory

| Container | Purpose | Profile |
|---|---|---|
| npm | Reverse proxy and TLS termination | `profile::npm` |
| pihole | Local DNS and ad blocking | `profile::pihole_env` |
| portainer | Docker management UI | `profile::portainer` |
| watchtower | Weekly image updates (maintained fork) | `profile::watchtower` |
| prometheus | Metrics collection | `profile::prometheus_env` |
| alertmanager | Alert routing | `profile::alertmanager` |
| pve-exporter | Proxmox metrics | `profile::prometheus_env` |
| gitea | Self hosted git | `profile::gitea` |
| vaultwarden | Password manager | `profile::vaultwarden` |
| seerr | Media requests | `profile::seerr` |
| tautulli | Plex analytics | `profile::tautulli` |
| radarr, sonarr, bazarr | Media library management | `profile::arr_stack` |
| audiobookshelf | Audiobook server | `profile::arr_stack` |
| cloudflare-ddns | Dynamic DNS for external hostnames | `profile::cloudflare_ddns` |

Grafana, Loki, Promtail, InfluxDB and UniFi Poller were retired in November 2026, after a month stopped. See `openvox-compose.md`.

## Puppet on cli-docker

cli-docker runs the agent with `role::standard_server` plus a service profile for every stack (table above), along with `profile::docker`, `profile::container_check` and `profile::nfs_media`. Secrets for these profiles live in the node's eyaml file and reach the classes as `Sensitive`.

## Watchtower

The original Watchtower project was archived in December 2025. It kept working here only because its compose file pinned Docker API 1.45, and the host's Docker Engine was already on API 1.57. In November 2026 it was replaced with the maintained fork, `nickfedor/watchtower`, which negotiates the API version itself, so the pin was removed.

| Setting | Value |
|---|---|
| Schedule | Sundays 04:00 |
| Cleanup of old images | On |
| Stopped containers | Skipped |
| Label filter | None, so every container updates unless labeled `com.centurylinklabs.watchtower.enable=false` |
| Compose file | Rendered by Puppet (`profile::watchtower`), with the notification URL from eyaml |

The swap was done after a monitor only dry run with the fork (`--run-once --monitor-only`), which scanned every container, found the pending updates, and changed nothing. Only the Watchtower container itself restarted.

Watchtower sends its notifications to a Home Assistant webhook through a shoutrrr generic URL with `template=json`. A custom notification template always sends a one line summary, `Scanned N, updated N, failed N`, followed by the names of anything updated or failed, so a quiet week still checks in. Home Assistant raises a separate alert if no report arrives within two hours of the scheduled run.

The fork logs `Update session completed` where the original logged `Session done`.

## Pi-hole and NPM port note

Pi-hole uses host networking: DNS on 53 and the web UI on 8080 (`FTLCONF_webserver_port`), because NPM owns port 80 on this host.
