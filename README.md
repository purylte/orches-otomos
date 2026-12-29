# orches-otomos

My homelab containers, deployed with quadlet using [orches](https://github.com/orches-team/orches).

## Services

| Service | Port | Data |
| --- | --- | --- |
| Technitium DNS | 53, 5380 (web UI) | volumes `technitium-*` |
| Immich | 2283 | library at `/var/mnt/data/immich/library`, DB in volume `immich-postgres` |
| Copyparty | 3923 | files at `/var/mnt/data/copyparty`, served as `/public`, `/shared`, `/workspaces` and private volumes |
| OpenCode | 4096 | volumes `opencode-data`, `opencode-config`; workspace at `/var/mnt/data/copyparty/workspaces` mounted at `/root/workspaces` |
| playit.gg | outbound only (no published port) | volume `playit-data` (agent state), secret `playit_secret` |

Minecraft server instances are created dynamically outside orches (one Quadlet per modpack, managed from Cockpit and the `mcctl` helper). See [mc/README.md](mc/README.md).

Four secrets are created by hand and never stored in git: `immich_db_password`, `copyparty_private` (copyparty accounts and private volumes), `opencode_password` (Web UI login password), and `playit_secret` (playit.gg Docker agent secret from the playit.gg dashboard, used by `playit.container`).

## Setup

The data disk mounted at `/var/mnt/data`.

```
# Let rootless Podman bind port 53, and start user services at boot
echo "net.ipv4.ip_unprivileged_port_start=53" | sudo tee /etc/sysctl.d/50-unprivileged-ports.conf
sudo sysctl --system
loginctl enable-linger $(whoami)

# Data directories
sudo mkdir -p /var/mnt/data/immich/library /var/mnt/data/copyparty/{public,shared,workspaces}
# (plus any private copyparty folders defined in the secret below)
sudo chown -R $USER:$USER /var/mnt/data/immich/library /var/mnt/data/copyparty

# Secrets, created before orches starts
tr -dc 'A-Za-z0-9' </dev/urandom | head -c 32 | podman secret create immich_db_password -
tr -dc 'A-Za-z0-9' </dev/urandom | head -c 32 | podman secret create opencode_password -

# playit.gg Docker agent secret from https://playit.gg (needed by playit.container)
printf '%s' '<agent-secret>' | podman secret create playit_secret -

umask 077
nano ~/copyparty-private.conf   # example in copyparty-private.example
podman secret create copyparty_private ~/copyparty-private.conf
shred -u ~/copyparty-private.conf

# Firewall: allow SSH and the services from the LAN only
LAN=192.168.1.0/24
sudo firewall-cmd --permanent --add-rich-rule="rule family=ipv4 source address=$LAN service name=ssh accept"
for p in 53/tcp 53/udp 5380/tcp 2283/tcp 3923/tcp 4096/tcp; do
  sudo firewall-cmd --permanent --add-rich-rule="rule family=ipv4 source address=$LAN port port=${p%/*} protocol=${p#*/} accept"
done
sudo firewall-cmd --permanent --remove-service=ssh --remove-service=cockpit || true
sudo firewall-cmd --reload

# Start orches
mkdir -p ~/.config/orches ~/.config/containers/systemd

podman run --rm -it --userns=keep-id --pid=host --pull=newer \
  --mount \
    type=bind,source=/run/user/$(id -u)/systemd,destination=/run/user/$(id -u)/systemd \
  -v ~/.config/orches:/var/lib/orches \
  -v ~/.config/containers/systemd:/etc/containers/systemd  \
  --env XDG_RUNTIME_DIR=/run/user/$(id -u) \
  ghcr.io/orches-team/orches init \
  https://github.com/purylte/orches-otomos.git
```

`/var/mnt/data/copyparty` is mounted with the shared SELinux label (`:z`) because both Copyparty and OpenCode access it. Do not change it to `:Z`.

## Tailscale

Enable tailscale (if already installed):

```
sudo systemctl enable --now tailscaled
sudo tailscale up
```

Expose OpenCode and Copyparty over HTTPS via MagicDNS:

```
# OpenCode on standard HTTPS port 443
sudo tailscale serve --bg 4096

# Copyparty on HTTPS port 8443
sudo tailscale serve --bg --https=8443 http://127.0.0.1:3923

# Check active serves
tailscale serve status
```

Access them from any device on the tailnet:

- OpenCode: `https://<server>.<tailnet>.ts.net`
- Copyparty: `https://<server>.<tailnet>.ts.net:8443`

Copyparty's `/workspaces` volume is the same directory OpenCode uses as `/root/workspaces`, so files uploaded or edited in either place appear in the other.
