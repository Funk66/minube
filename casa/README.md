# Casa

Configuration for the Raspberry Pi (`casa.guirao.net`, LAN `192.168.100.100`),
mirroring `home/` for the main host: `casa/config/` maps onto `~/.config/`
and `casa/local/` onto `~/.local/` on the Pi. Quadlets live under
`casa/config/containers/systemd/<service>/`, timers under
`casa/config/systemd/user/`.

Services:

- **caddy** — reverse proxy (host network, 80/443) for `vault.guirao.net`
  and `docs.guirao.net`, forwarding to `100.100.200.200:8222` and
  `100.100.200.200:8000` (the main host's Tailscale IP). Access is
  restricted to the LAN `192.168.100.0/24` and Tailscale `100.64.0.0/10`.
- **certbot** — DNS-01 via Route53, one cert for both domains, lineage
  `casa-guirao.net`, renewed weekly by `certbot.timer`.
- **ddns** — updates the `casa.guirao.net` A record to the Pi's public IP
  every 10 minutes (`ghcr.io/crazy-max/ddns-route53`).

AWS access uses the single `casa` IAM user from `aws/iam.tf` (a bare Pi has
no instance metadata service, so no IAM role can be assumed). Its policy is
scoped to the two `_acme-challenge` TXT records plus the `casa.guirao.net`
record only. Copy `config/certbot/env.example` and `config/ddns/env.example`
to `~/.config/certbot/env` and `~/.config/ddns/env` on the Pi (mode `0600`,
same `aws_iam_access_key.casa_key` for both).

First run, with Tailscale up and `linger` enabled:

```sh
# copy casa/config/... onto ~/.config/... (see Syncing below)
systemctl --user daemon-reload
systemctl --user start certbot.service   # once, before caddy
systemctl --user enable --now caddy.service certbot.timer ddns.service
```

Caddy cannot start until the certificate files exist (the `tls` directives
point at `/data/letsencrypt/live/casa-guirao.net/`), hence certbot first.
The DDNS tool creates the `casa.guirao.net` A record on its first run; there
is no corresponding record in `aws/dns.tf`.

## Syncing

Not yet wired up. The intended approach is to extend `scripts/sync.py` to
detect the hostname (`thinkcentre` → `home/`, `casa` → `casa/`) rather than
adding Ansible: the script already handles drift prompts, `daemon-reload`,
restarts, and volume checks, and this stays a two-host setup. Until then,
copy the tree manually (or with `rsync`) and run `daemon-reload` + restart
the affected units by hand.
