# Monitoring Stack: As Built Reference

## Overview

The monitoring stack runs on cli-docker in `~/docker/prometheus/` (Prometheus and pve-exporter) and `~/docker/alertmanager/`, and covers Proxmox nodes, VMs, and lab services. Every compose and config file is managed by OpenVox, with a staged copy pattern for the bind mounted configs. See `openvox-compose.md`.

| Service | Purpose | Port |
|---|---|---|
| Prometheus | Metrics collection | 9090 |
| Alertmanager | Alert routing | 9093 |
| pve-exporter | Proxmox metrics | 9221 |

Grafana, Loki with Promtail, InfluxDB and UniFi Poller were retired in November 2026, after a month stopped. The UniFi Poller scrape job was removed.

## Node Exporter

Every Puppet managed VM runs Node Exporter on port 9100 through `profile::base`, so a new VM is scraped as soon as its first agent run finishes and Prometheus is told about it.

| Host | IP |
|---|---|
| openvox-cli.lab.local | 10.0.0.10 |
| cli-docker.lab.local | 10.0.0.11 |
| plex-cli.lab.local | 10.0.0.12 |

## pve-exporter

Scrapes the Proxmox API for node and VM metrics across all four nodes. Credentials are in eyaml.

## Alerting

Alertmanager sends ProxmoxVMDown and NodeDown alerts to a Home Assistant webhook, which pushes notifications to an iPhone and iPad.

## Grafana (retired)

Grafana used Prometheus, InfluxDB, and Loki as data sources, with dashboards for Proxmox resources, per VM host metrics, and UniFi devices. Its database was kept in a backup when it was retired.
