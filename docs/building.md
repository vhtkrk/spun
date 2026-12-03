# Build

The primary intended way to build, distribute and run Spun is via Flatpak. This
is to get an easy way to offer autostart, updates and app menu items on many
distros and desktops.

## Flatpak

`packaging/` holds the Flatpak build assets. The app ID is `foo.xn__nda.spun`.

To build and install the Flatpak from the repository root, you need also `uv`
and `flatpak-builder`.

On fresh clone (or after changes to Cargo.lock):

```sh
uv run -s \
  https://raw.githubusercontent.com/flatpak/flatpak-builder-tools/refs/heads/master/cargo/flatpak-cargo-generator.py \
  Cargo.lock -o packaging/cargo-sources.json
```

To (re)build and launch:

```sh
flatpak-builder --user --install --force-clean build-dir packaging/foo.xn__nda.spun.yml
flatpak run foo.xn__nda.spun
```

The Flatpak manifest asks for these permissions:

| Permission                                                               | Use                                                          |
| ------------------------------------------------------------------------ | ------------------------------------------------------------ |
| `--share=network`                                                        | The WebSocket connection and mDNS                            |
| `--socket=pulseaudio`                                                    | Audio, also on PipeWire                                      |
| `--env=PULSE_COOKIE=/app/share/spun/pulse-cookie`                        | A cookie for the PulseAudio client of cpal                   |
| `--talk-name=org.kde.StatusNotifierWatcher`                              | The tray                                                     |
| `--talk-name=org.freedesktop.Notifications`                              | The desktop notifications                                    |
| `--own-name=org.mpris.MediaPlayer2.spun`                                 | The desktop media controls                                   |
| `--talk-name=org.mpris.MediaPlayer2.*`                                   | `other_media_action`, which follows the state of each player |
| `--talk-name=org.freedesktop.ScreenSaver` and `org.gnome.SessionManager` | `tv_mode`                                                    |

## Native

If needed, Spun can also be built straight into a binary, skipping Flatpak. This
is considered an unsupported configuration, but here are some pointers.

1. Clone the repo
2. Install the latest stable rust toolchain (e.g. via `rustup`)
3. Install the following extra packages. These exact names are from Void Linux
   but should be mostly similar on others:
   `pkgconf openssl-devel alsa-lib-devel librsvg-utils`
4. `cargo run`
