# Configuration

Spun uses a `config.toml` for persistent config overrides applied at launch. In the
Flatpak, the config file is in `~/.var/app/foo.xn__nda.spun/config/spun/config.toml`.

The file is optional, and so is each key in it. Put in only what you want to change.
These are the defaults:

```toml
server_url = "auto"   # or a ws:// or wss:// URL; see Server discovery
name = "spun"         # the player name on the server
# client_id = "…"     # without it, spun makes one up on the first run
# static_delay_ms = 0 # 0–5000; without it, spun keeps the delay that the server sets
# audio_device = "alsa_output.usb-Generic_USB_Audio-00.analog-stereo"  # without it, spun keeps the last menu pick
# tv_mode = false     # true keeps the display awake while something plays; without it, spun keeps the last menu pick
# other_media_action = "mute"  # or ignore, pause; see Other media; without it, spun keeps the last menu pick
other_media_delay_ms = 500   # how long other media must play before spun reacts
mute_snooze = 30      # minutes; after this long muted, spun pauses. 0 never pauses

[tray]
left_click = "play_pause"    # or next, previous, stop, volume_up, volume_down, toggle_mute, open_web_ui, none
double_click = "open_web_ui" # opens the Music Assistant web UI in the browser
middle_click = "none"
scroll_up = "volume_up"
scroll_down = "volume_down"

[looks]
dark_mode = "auto"  # or true, false
primary = "auto"    # or a hex colour such as "#2fb0ac"
secondary = "auto"
inactive = "auto"
animations = "auto" # or true, false
```

Spun watches the file with inotify and reads it again when you save it.
Changes to most settings apply at once. A new `server_url` makes Spun switch
servers. A new `name`, `client_id`, or `static_delay_ms` causes a reconnect.

Spun logs a warning for each unknown key and ignores it. If the file is not
valid TOML, or a key has a bad value, Spun keeps its current settings and
shows a desktop notification with the error.

## State

The following settings are saved between runs in Spun's `state.toml`,
in the same folder as the `config.toml`:

- `client_id`, which is made up on the first run.
- `server_url`: the server that was used last.
- `volume`: the player volume that was used last.
- `static_delay_ms`: the delay that the server set last.
- `audio_device`: the last pick in the Output device menu.
- `tv_mode`: the last TV Mode pick in the menu.
- `other_media_action`: the last pick in the Other media menu.

A key in the config overrides the saved state at startup, and when you edit
that key. Until then, a menu pick or a server command changes the value, and
the new value is saved in the state. For example, with `audio_device` in
the config file, a menu pick plays through the new device until the next
start or the next edit of `audio_device` in the config file.

## Server discovery

With `server_url = "auto"`, the default, Spun connects to the server that it
used last. On first run, it instead waits for discovery. When discovery finds
exactly one server, and no more turn up after a short delay, it is
automatically chosen. If two or more servers turn up, Spun shows a desktop
notification asking you to manually choose the correct server through the
tray menu.

A URL in `server_url` pins the server, and spun connects to it at each
start. A click in the menu still switches servers until the next start.

With `--headless`, there is no menu. If the LAN has more than one server, set
`server_url` in the config file. Set it also if the LAN has no mDNS.

## Audio device

`audio_device` in the config file pins an output by its name, which the menu
shows in brackets and `pactl list short sinks` lists, for example
`alsa_output.usb-Generic_USB_Audio-00.analog-stereo`. Without the key, the
last menu pick, or the system default is used.

## TV Mode

Some displays stop passing the sound on, or sleep a device that does, when
the screen turns off. With `tv_mode = true`, Spun tells the desktop to
stay idle while something plays, and lets it sleep again when playback stops.
The default is `false`, but you can switch it from the menu easily and
your choice is remembered.

## Other media

When `other_media_action` is anything except `ignore`, Spun follows the [MPRIS](https://specifications.freedesktop.org/mpris-spec/latest/)
players on the session bus and gets out of the way while one of them plays.
The valid choices are:

- `"mute"`, the default, fades to silence in about half a second and keeps
  playing. When the other player stops or pauses, Spun fades back up.
- `"pause"` fades to silence and then pauses. When the other player stops,
  Spun plays again and fades back up. Without a server that offers `play` and
  `pause`, this is a mute.
- `"ignore"` plays as usual.

`other_media_delay_ms` is how long the other player must play before Spun
gets out of the way, in milliseconds. The default is 500. A player that
stops or pauses within that time leaves spun alone, so a short sound, such
as a notification in a browser tab, does not interrupt the music. Set it to
`0` to react at once.

`mute_snooze` is how long spun keeps playing while it is silent, in minutes.
After that, it pauses, so that a call or a film does not leave a stream
running for hours on the server. The default is 30. Set it to `0` to keep
playing until the other player stops. The server needs to offer `pause`
and `play`, for this to work.

## Tray mouse bindings

The `[tray]` config section rebinds every mouse event on the tray icon:
`left_click`, `double_click`, `middle_click`, `scroll_up`, and `scroll_down`.
Each takes one of `play_pause`, `next`, `previous`, `stop`, `volume_up`,
`volume_down`, `toggle_mute`, `open_web_ui`, or `none`. The defaults are
shown above.

`open_web_ui` opens the discovered Music Assistant web UI in the desktop
browser.

Right click always opens the menu: panels that implement StatusNotifierItem
decide that themselves, so it is not rebindable. Playback actions follow the
same rules as in the menu: the server must grant the controller role and list
the command, and a bound action that the server does not allow does nothing.
The double click is a second left click within 400 ms; panels do not report
double clicks separately, so the first click still runs `left_click`.

On GNOME with an AppIndicator extension, the panel itself behaves
differently: both left and right clicks open the menu, so `left_click`
does nothing, and the scroll direction is opposite from what every other
panel reports. Spun adjusts for this automatically by reading
`$XDG_CURRENT_DESKTOP` at startup.

## Tray looks

The `[looks]` config section picks the colours and the motion. Each setting
takes `"auto"`, which is also the default:

- `dark_mode` is `true`, `false`, or `"auto"`. `"auto"` is light only when the
  desktop prefers light, and dark otherwise. It is dark also when the desktop
  does not respond to the query.
- `primary` is the main colour of the badge. `"auto"` prefers the primary colour
  that the server picks for the track; or if unavailable the desktop accent colour.
  The teal `#2fb0ac` from Spun logo is used as a fallback if neither of the above
  can be determined.
- `secondary` is the second colour of the badge. `"auto"` takes the server's
  secondary colour for the track. Without one, it takes a shade of the primary
  colour: darker in dark mode, lighter in light mode.
- `inactive` is the grey in the [tray icon table](internals.md#tray-icon).
  `"auto"` is `#8f8f8f` in dark mode and the darker `#5d5d5d` in light mode.
- `animations` is `true`, `false`, or `"auto"`. When it is on, the badge turns
  while something plays, steps while spun connects, and blinks on an error.
  A panel that ignores icon updates shows the badge still. When animations are
  off, Playing and Paused look the same, Connecting is all grey, and Error is all
  primary. `"auto"` means the animations are enabled unless the desktop asks for
  reduced motion.
