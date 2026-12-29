# Minecraft instances (dynamic, outside orches)

orches deploys the static infrastructure at the repo root. Minecraft servers are
created on demand with `mcctl`: it renders `template.container` into a rootless
Quadlet at `~/.config/containers/systemd/mc-<name>.container` and stores the
instance configuration in `/var/mnt/data/minecraft/instances/<name>.env`.

This directory is ignored by orches (it only reads top-level unit files), so
nothing here is deployed by `orches sync`. That keeps the git repo small and
static while modpacks can be added, edited, and removed freely at runtime.

## Why this design

- **One rootless Quadlet per Minecraft server** — Cockpit (`cockpit.service` on
  uCore) lists each instance under Podman containers with Start/Stop/Restart
  and logs. cockpit-podman recognises the Quadlet label and uses
  `systemctl --user` for lifecycle actions.
- **No panel overhead** — unlike Crafty there is no extra Python/Node web app;
  only the Minecraft JVM uses memory. Cockpit is the GUI.
- **Adding or switching a modpack needs no git commit** — `mcctl new` creates
  the instance; edit its env file and restart to change pack/version.
- **orches stays clean** — only static base services live at the repo root;
  Minecraft instances (and their Quadlets) are created dynamically.

## Files

| File | Purpose |
| --- | --- |
| `template.container` | Quadlet template rendered by `mcctl` |
| `mcctl` | Create/list/start/stop/console/backup/remove instances |
| `../playit.container` | Static playit.gg agent at the repo root, deployed by orches like the other services (needs `playit_secret`) |

## One-time host setup

Run as `green` (the rootless user), not root:

```bash
# data root
sudo mkdir -p /var/mnt/data/minecraft
sudo chown green:green /var/mnt/data/minecraft

# install the helper from the orches checkout
chmod +x ~/.config/orches/repo/mc/mcctl
mkdir -p ~/.local/bin
ln -sf ~/.config/orches/repo/mc/mcctl ~/.local/bin/mcctl
mcctl help
```

`mcctl` uses `systemctl --user`, `podman`, `tar`, and `od`. The checkout at
`~/.config/orches/repo` is managed by orches, so updates pushed to this repo
are picked up automatically. `mcctl` only needs `~/.local/bin` in your `PATH`.

Cockpit is built into uCore; enable it once (if not already):

```bash
sudo systemctl enable --now cockpit.service
```

Log in at `https://<host>:9090` as **`green`** to see and control the rootless
instances. See the main README for remote-access/firewall options.

## Creating an instance

Modrinth modpack (default type):

```bash
mcctl new atm --modpack all-the-mods-10 --memory 8G --whitelist "alice,bob,carol"
```

Paper or other server types:

```bash
mcctl new paper --type PAPER --version LATEST --memory 4G --whitelist "alice,bob"
```

Any `itzg/minecraft-server` variable can be passed with repeated
`--env KEY=VALUE` (for example `--env DIFFICULTY=hard --env VIEW_DISTANCE=8`).
`--autostart` adds `[Install] WantedBy=default.target` to the generated
Quadlet so that instance starts at boot. By default instances are **not**
auto-started on boot, so only the pack you choose uses RAM after a reboot.

`mcctl new` starts the instance immediately unless `--no-start` is given. The
first start downloads the modpack and/or Java; follow it with:

```bash
mcctl logs atm -f
```

## Daily use

| Task | How |
| --- | --- |
| Start / stop / restart | Cockpit -> Podman containers -> `mc-<name>`, or `mcctl start/stop/restart <name>` |
| List instances | `mcctl ls` |
| RCON console | `mcctl console <name>` (interactive) or `mcctl console <name> say hi` |
| Logs | `mcctl logs <name> -f` or Cockpit logs |
| Change whitelist / pack / memory | `mcctl edit <name>`, then `mcctl restart <name>` |
| Change port / image | Edit `~/.config/containers/systemd/mc-<name>.container`, then `systemctl --user daemon-reload && mcctl restart <name>` |
| Backup | `mcctl backup <name>` |
| Remove | `mcctl rm <name>` (add `--delete-data` to also delete world + backups) |

RCON is enabled automatically. The generated password lives only in the
chmod-600 env file; RCON is not published outside the container. `mcctl console`
and `podman exec mc-<name> rcon-cli` talk to it locally.

### Backups

`mcctl backup <name>` writes
`/var/mnt/data/minecraft/backups/<name>-<YYYYmmdd-HHMMSS>.tar.gz` and keeps the
last 7 (`MC_BACKUP_KEEP` overrides that). If the server is running, the script
sends `save-off` / `save-all flush` over RCON before tar and `save-on` after.
For a consistent backup of a live server, run it while the instance is stopped
if you can. Add a cron or systemd timer on the host if you want automatic
backups, for example a daily `mcctl backup atm`.

## Multiple modpacks

Both approaches work; pick one based on RAM and how you play.

### One active pack at a time (default, stable playit address)

Use `--port 25565` for every instance. Only one can bind that host port at a
time; stop the current pack in Cockpit and start the next one. Keep a single
playit.gg tunnel aimed at `127.0.0.1:25565` — your `*.joinmc.link` address and
your friends' saved server entry never change when you switch packs.

### Several packs online simultaneously

Give each instance a different `--port` (25565, 25566, 25567, ...) and create
one playit tunnel per host port (playit Free includes 4 TCP tunnel ports).
Watch memory: on the 16 GB M720q, stop Immich and OpenCode via Cockpit before a
session, then run one heavy modpack (8G heap) or a couple of light Paper
servers.

## playit.gg (no tailnet invites, no port forwarding)

`mcctl` does not manage playit; `playit.container` at the repo root is a
normal static orches unit (like Immich/Copyparty). Its `playit_secret` is
created by hand and never stored in git.

1. Create a free playit.gg account and a **Docker agent**; copy its secret key.
2. On the host, **before** orches starts `playit`, create the Podman secret:

   ```bash
   printf '%s' '<agent-secret>' | podman secret create playit_secret -
   ```

   The unit fails and retries until this secret exists. If orches already
   synced before the secret was created, it will recover on the next restart
   (`systemctl --user restart playit`), or trigger a sync with
   `podman exec systemd-orches orches sync`.

3. In the playit dashboard add a **Minecraft Java** tunnel:
   local address `127.0.0.1`, local port `25565` (or your instance's host port).
   Share the `*.joinmc.link` address with friends.

Free plan (as of Dec 2026): 4 TCP + 4 UDP tunnel ports, 2 agents, Minecraft
Java/Bedrock presets, permanent random `*.joinmc.link` address, no player or
bandwidth cap listed. Premium adds region choice and custom domains. Friends
install nothing and do not join your tailnet. The agent only makes outbound
connections; keep UPnP/port-forwarding for Minecraft off.

## Notes

- Generated files are intentionally not in git: `~/.config/containers/systemd/mc-*.container`,
  `/var/mnt/data/minecraft/instances/*.env`, and the data directories. `mcctl`
  and `template.container` are versioned here.
- `orches sync` only touches units that exist at the repo root, so dynamic
  `mc-*.container` Quadlets are left alone. Do not create top-level
  `mc-*.container` files in the repo.
- The volume uses `:Z` (private SELinux label) because only that container
  writes to `/var/mnt/data/minecraft/<name>`.
- Editing `template.container` affects newly created instances only; existing
  rendered Quadlets are not overwritten.
- Removing the orches-managed base infrastructure with `orches prune` does not
  remove dynamic Minecraft Quadlets; use `mcctl rm` for those.
