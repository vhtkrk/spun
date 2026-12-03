# Internals

## Under the hood

Spun is basically just a bit of plumbing between the excellent
[sendspin-rs](https://github.com/Sendspin/sendspin-rs) and
[mpris-server](https://github.com/SeaDve/mpris-server) crates, with a few
convenience features added in.

These are the Sendspin roles Spun uses:

- `player@v1` plays FLAC, Opus, or PCM at 48 kHz stereo through the configured
  audio device. The `SyncedPlayer` from the sendspin crate keeps the output in
  sync with the server clock. The player session from the sendspin crate applies
  server `volume`, `mute`, and `set_static_delay` commands to the output and
  reports the new state back. Spun decodes the audio chunks and feeds them to
  the output device.
- `metadata@v1` supplies the title, artist, and album for the menu and the
  tooltip. It also supplies the track position for the desktop media controls.
- `artwork@v1` supplies the album art for the desktop media controls.
- `controller@v1` supplies the play, pause, stop, next, previous, group volume,
  mute, repeat, and shuffle controls. These are enabled only when the server
  grants the role and lists the command.
- `color@v1` supplies colours for the current track, which the tray badge can
  use.

| File                 | Responsibility                                                                               |
| -------------------- | -------------------------------------------------------------------------------------------- |
| `src/main.rs`        | Options, runtime, signals, and shutdown                                                      |
| `src/config.rs`      | Config and state files, validation, and the watch for config edits                           |
| `src/discovery.rs`   | mDNS browse for Sendspin servers and Music Assistant web UIs                                 |
| `src/player.rs`      | Connection, reconnect, server switch, audio output and devices, and the state the tray shows |
| `src/mpris.rs`       | MPRIS service for the desktop media controls                                                 |
| `src/notify.rs`      | Desktop notifications for errors                                                             |
| `src/inhibit.rs`     | Keeps the display awake while something plays                                                |
| `src/other_media.rs` | Fades out while another media player on the desktop plays                                    |
| `src/tray.rs`        | StatusNotifierItem tray menu and tooltip                                                     |

## Autostart

To start Spun at login, add it in the autostart settings of the desktop, for
example in KDE System Settings > Autostart or in GNOME Tweaks > Startup
Applications.

## Single instance

One instance runs for each state file. A second start, for example a click on
the launcher, finds the lock `state.lock` next to the state file and stops at
once. Two Spuns with one `client_id` would close the connection of each other
without end.

## Server discovery

Spun browses the LAN for `_sendspin-server._tcp.local.` services over mDNS. The
More > Server submenu lists each active server that it finds. Click a server to
switch to it. The last used server is saved in the state file, so the next start
uses the same server.

Spun prefers an IPv4 address. IPv6 is only used when the server has no IPv4
address. Loopback and link-local IPv6 addresses are skipped. Discovered servers
use plain `ws://` URLs, as the Sendspin spec mandates.

## Audio device

Spun prefers PulseAudio when available. Without PulseAudio, it tries ALSA. ALSA
is best effort and considered an unsupported configuration.

The More > Output device submenu lists the system default and each output that
PulseAudio reports, such as a Bluetooth headset or an HDMI output. The list
refreshes each time the menu opens. Click an output to switch to it: Spun opens
the new output at once. The audio that the old output had queued is lost, so the
sound stops for about the server's lead time. The last used output is remembered
across restarts in the state file.

If the output cannot be opened, Spun plays nothing and shows the error in the
Server submenu and in a desktop notification. Pick another output, or wait for
the next stream start, to play again. When an output fails during playback, for
example in a restart of the sound server, Spun tries to open it again.

## TV Mode

These are the ways Spun tries to keep the desktop idle:

1. `org.freedesktop.ScreenSaver` on `/org/freedesktop/ScreenSaver`. KDE, GNOME,
   Xfce, Cinnamon, MATE, and a bare X screen saver all serve it.
2. The same interface on `/ScreenSaver`, the path that older KDE releases use.
3. `org.gnome.SessionManager.Inhibit`, the fallback that GNOME desktops offer
   when the screensaver interface is missing.

The first service that answers holds the inhibition until playback stops.
Without any of these services, a warning is logged.

## Tray icon

The tray badge's colours and motion show the player state in its `u` and `∩`
shapes:

| State      | Badge                                                                                                                                                                                  |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Playing    | The `u` is primary and the `∩` is secondary color. The badge turns.                                                                                                                    |
| Paused     | The badge stops at its angle and keeps the colours of Playing.                                                                                                                         |
| Stopped    | Upright. The `u` is grey and the `∩` is primary color when Spun has the controller role and can resume. The `∩` is secondary color when the server does not grant the controller role. |
| Offline    | All grey and upright. Spun has no server, or the connection dropped.                                                                                                                   |
| Connecting | Upright. The badge is grey, occasionally the `u` blinks, then the `∩`, in a loop.                                                                                                      |
| Error      | Upright and grey. The whole badge blinks twice in primary color every 3 seconds.                                                                                                       |

While the group is muted, Playing, Paused, and Stopped are all grey. Paused
needs a track title. Sendspin has no pause state, so a pause arrives as a stop,
and only a kept title tells the two apart. Error means that spun cannot play the
stream, for example because the audio device does not open. The Server submenu
and/or a desktop notification show the reason. The error clears when the stream
ends, or when a later stream start or device pick opens the device.

The colours and motion are set by the `[looks]` section of the
[config](configuration.md#tray-looks).

The server colours come from the Sendspin `color@v1` role. The server can take
them from the album art, so they can change with the track. If artwork is
missing, the server can send no colours, or only some of them.

The desktop settings come from the
[XDG settings portal](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.Settings.html):
`color-scheme`, `accent-color`, and `reduced-motion` in the
`org.freedesktop.appearance` namespace. The colour scheme is the preference for
app windows, and the panel can differ. For example, GNOME's normal light mode
reports no preference and keeps a dark top bar, so spun stays dark there. Set
`dark_mode` to match your panel when `"auto"` gets it wrong.

Spun reads the desktop settings at startup. It listens for the `SettingChanged`
signal of the portal, so a new colour scheme, accent colour, or motion setting
should apply at once.

## MPRIS

Spun publishes its state over
[MPRIS](https://specifications.freedesktop.org/mpris-spec/latest/), so the
desktop media controls work. KDE shows them in the Media Player entry of the
system tray; GNOME shows them in the calendar drop-down. They show the title,
artist, album art, track length, and position, and the play/pause, next, and
previous buttons.

Media keys, KDE Connect, and `playerctl` control Spun:

```sh
playerctl -p spun metadata
playerctl -p spun position
playerctl -p spun play-pause
```

## Notifications

Spun shows a desktop notification when it needs your attention:

- Spun cannot reach the server, or the connection drops. The notification shows
  after the error has lasted 5 seconds, so a short disconnect shows none. Spun
  tries again and stays quiet while the error stays the same.
- Spun cannot play the stream, for example because the audio device does not
  open.
- Discovery found several servers. In that case you must manually select the
  correct server from Spun's menu (and optionally persist it to your
  `config.toml`)
- The config file has an error. The old settings stay in effect until the
  problem is fixed.

Spun closes a notification when its problem ends, for example when the
connection is back. A click on a notification closes it too.

## Test

```sh
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```

A pre-commit hook runs the first two steps and stops a commit that fails them.
Enable it once per clone:

```sh
git config core.hooksPath .githooks
```

The tests include a loopback WebSocket server for the protocol paths. A separate
test registers the tray on an isolated D-Bus:

```sh
dbus-run-session -- cargo test tray::tests::dbus_tray_registers_updates_and_shuts_down -- --ignored --exact
```
