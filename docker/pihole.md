# Pi-hole: As Built Reference

## Host

| Property | Value |
|---|---|
| Host | cli-docker, 10.0.0.11 |
| Network mode | host |
| DNS port | 53 |
| Web UI port | 8080 (`FTLCONF_webserver_port`) |
| Version | v6 |

Pi-hole uses host networking, so it binds straight to the host's ports. NPM owns port 80 on cli-docker, so the Pi-hole web UI runs on 8080.

## API authentication (v6)

v6 replaced the API key with a session token.

1. POST the web password to `/api/auth` to get a session ID
2. Send `X-FTL-SID: <sid>` on every later call

Sessions expire. Re authenticate on a 401.

## Managing DNS records

Add:

    curl -X PUT "http://10.0.0.11:8080/api/config/dns/hosts/<IP>%20<hostname>" -H "X-FTL-SID: <sid>"

Delete:

    curl -X DELETE "http://10.0.0.11:8080/api/config/dns/hosts/<IP>%20<hostname>" -H "X-FTL-SID: <sid>"

List:

    curl "http://10.0.0.11:8080/api/config/dns/hosts" -H "X-FTL-SID: <sid>"

## Key records

| Hostname | IP |
|---|---|
| openvox-cli.lab.local | 10.0.0.10 |
| cli-docker.lab.local | 10.0.0.11 |
| gitea.lab.local | 10.0.0.11 |
| plex-cli.lab.local | 10.0.0.12 |
| ha.<DOMAIN> | 10.0.0.11 |

## Reboot window

There are no nightly reboots. Each VM reboots only on Patch Wednesday, in its own slot, and only when a reboot is pending: openvox-cli at 03:30, plex-cli at 03:45, then cli-docker at 04:15. cli-docker goes last because it carries Pi-hole, so the other VMs reboot while DNS is still up, and DNS is down for only a couple of minutes once a week at most. OpenVox agents don't need Pi-hole to reach the primary, since every node has the primary pinned in `/etc/hosts`.

## Drift risk

Local DNS records are not managed by Puppet. Records for retired hosts linger and new hosts get missed. Records are audited by hand for now.
