# Sonos (`mc.sonos`)

![Sonos panel: selecting a grouped room, the room volumes following the group volume, and the Playlists drawer](docs/demo.gif)

Control Sonos speakers on your local network from the Omarchy bar.

The bar shows the playing track. Click it to open a now-playing panel with
transport, seek and group volume. When rooms are grouped, setting the group
volume also shows each room's volume. Speakers, Playlists and Queue open as
drawers below it; click a tab again to close it.

A small bridge (`sonos-mpris.py`) talks to the speakers over the LAN and
exposes them over MPRIS, so media keys and the bar work while the panel is
closed. The panel only polls while it is open.

## Install

```bash
omarchy plugin add https://github.com/mcarvalho21/omarchy-sonos.git --enable
```

Needs Sonos speakers on the same local network. Update later with:

```bash
omarchy plugin update mc.sonos
```

## Remove

```bash
omarchy plugin remove mc.sonos
```

To also remove the cached speaker IP/RTT hints file (if present), delete `~/.cache/mc-sonos-seeds.json`.

## Dependencies

- **Runtime (included on stock Omarchy):** `python3`, `python-dbus`, `python-gobject`, and `quickshell` (Omarchy shell). `sonos-mpris.py` uses only the Python standard library plus system D-Bus/GLib bindings—no third-party PyPI packages.
- **Optional:** `avahi` (`avahi-browse`) for fast mDNS speaker discovery (automatically falls back to pure-Python SSDP if absent), `node` for running the `Model.js` unit tests, and `wtype` + `wf-recorder` + `ffmpeg` only if regenerating `docs/demo.gif`.

## Bar

- Left-click: open the panel
- Right-click: play / pause
- Scroll: group volume

## Keys

`j`/`k` move, `h`/`l` adjust volume or seek, `Space`/`Enter` activate,
`m` mute, `n`/`p` next / previous, `a` play next, `1`/`2`/`3` toggle the
Speakers / Playlists / Queue drawer, `/` search, `r` refresh, `Esc` close.

## Options

Set these on the `mc.sonos` entry in `~/.config/omarchy/shell.json`:

| Key | Default | |
|---|---|---|
| `showTrackInBar` | `true` | Show the track title in the bar |
| `showArtistInBar` | `true` | Add the artist after the title |
| `preferredRoom` | `""` | Room to pick first (blank = whichever is playing) |
| `volumeStep` | `4` | Volume change per scroll or key step, 1–15 |

## Demo GIF

`scripts/record-demo.sh [room]` regenerates `docs/demo.gif`. It switches to an
empty workspace, drives the panel with simulated keys, nudges the room's group
volume up and back, and restores everything afterwards. Needs `wtype` and
`wf-recorder` (`omarchy pkg add wtype wf-recorder`).

## Real-time push (optional)

`sonos-mpris.py` automatically detects whether UPnP GENA push notifications from
your Sonos speakers can reach the host on port `14001/tcp`. If blocked by a
firewall, it closes the listener cleanly and falls back to fast SOAP polling.

To enable instant real-time push updates with UFW (adjust the subnet if your LAN
uses `10.0.0.0/8` or `172.16.0.0/12`):

```bash
sudo ufw allow from 192.168.0.0/16 to any port 14001 proto tcp comment 'Sonos GENA push'
omarchy restart shell
```

Set `MC_SONOS_GENA_PORT` to override the listener port (default `14001`, or `0`
for an ephemeral port).

## Diagnostics & Testing

```bash
~/.config/omarchy/plugins/mc.sonos/sonos-mpris.py --status
python3 -m unittest discover -s ~/.config/omarchy/plugins/mc.sonos/test -v
omarchy plugin validate ~/.config/omarchy/plugins/mc.sonos
```

Set `MC_SONOS_DEBUG=1` in the daemon environment to log SOAP/GENA/recovery
diagnostics to stderr.

## License

[MIT](LICENSE)
