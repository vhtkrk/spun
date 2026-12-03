# ![Spu∩](assets/spun-wordmark.png)

Spun is a lightweight client for [Sendspin](https://sendspin-audio.com/) that
wires [Music Assistant](https://www.music-assistant.io/) to your Linux desktop's
[native multimedia controls](https://specifications.freedesktop.org/mpris/latest/)
and keyboard's media keys. It lives in your system tray, and is designed to
require minimal setup and never to bother you unless something is wrong. Add it
to your login items if you wish. When you (or your automations) want to play
music or announce something, it dutifully does just that and then gets out of
your way again.

https://github.com/vhtkrk/spun/blob/main/assets/preview.mp4

Spun started as a Home Assistant automation that SSH'd to my desktop and fired
up a terminal running the
[sendspin python cli](https://github.com/Sendspin/sendspin-python-cli) when I
wanted to play something. As it evolved into a real application, the design
philosophy stayed. The best automations are those that you barely even remember
are there (until they stop working of course; and often the problem is
elsewhere): Spun aims for the same.

## Features

- Works with controls you already know:
  - Music Assistant
  - Your desktop's multimedia controls and widgets
  - Your keyboard's multimedia keys
  - Your automations
  - Scriptable with [playerctl](https://github.com/altdesktop/playerctl)
- Sane defaults, zero setup:
  - Automatically discovers your HA & MA on startup
  - If multiple instances are found, asks you to choose before connecting
- Delightful tray icon:
  - Adapts to the colors of the current track, or your DE's theme if unavailable
  - Spins at 33rpm when playing, like an LP
  - Quick volume control by scrolling on the icon
  - Configurable actions for wheel and left/middle/double click (GNOME: only
    double & middle click; left and right both open the menu)
- Knows when to shut up:
  - Automatically mute or pause when other media starts playing, and resume when
    it stops
  - Optional delay before mute/unmute
  - Optional delay after which to pause a muted stream
- Doesn't get tired:
  - TV Mode keeps your screen awake while media is playing
- Lightweight:
  - Stable 60-70 MB RSS even after weeks in the tray
- Boring
- Wayland native
- Written in Rust

## Requirements

- Wayland desktop on Linux
- A session D-Bus and a panel that implements StatusNotifierWatcher:
  - GNOME requires AppIndicator extension, pretty much everything else works out
    of the box
- Flatpak

## Get Spun

Install with Flatpak:

```sh
flatpak install --user https://ö.foo/spun.flatpakref
# 'https://xn--nda.foo/spun.flatpakref' also works if umlauts scare you
```

Or download from releases.

## Disclaimers

- License: MIT, see [LICENSE](LICENSE).
- Spun is an independent project not related to or endorsed by the
  [Open Home Foundation](https://www.openhomefoundation.org/).
- Sendspin, Home Assistant and Music Assistant are trademarks of the Open Home
  Foundation.
