# GeetControl

Turn your phone into a trackpad, keyboard and remote for your computer. Run it
on the machine you want to control, scan the QR code it prints, and the
browser on your phone drives the mouse and keyboard.

<img src="docs/controller.png" alt="The controller page on a phone: a scroll
rocker, four streaming-service shortcuts, a volume rocker, a keyboard field
and a large trackpad area" width="340">

No app to install on the phone, nothing to configure, and nothing leaves your
network — the computer serves the page itself over the LAN.

## Install

```powershell
pip3 install git+https://github.com/itaybachar/GeetControl.git
```

Or from a clone:

```powershell
pip3 install -r requirements.txt
python3 geetcontrol/backend/main.py
```

## Use it

1. Run `geetControl`. A QR code opens in an image viewer.
2. Scan it with a phone on the same network — it encodes
   `http://<your-lan-ip>:8000`.
3. Drive.

- **Trackpad** — drag to move, tap to left-click, two fingers to right-click.
- **Keyboard** — tap the field and type; keys are sent as you press them.
- **Rockers** — scroll up/down on the left, volume up/down on the right.
- **Shortcuts** — Netflix, Hulu, HBO Max and Crunchyroll open in the default
  browser on the computer.

**macOS** needs accessibility permission before the mouse and keyboard will
move — see [pynput's notes](https://pynput.readthedocs.io/en/latest/limitations.html#macos).

## How it works

No framework on either side.

**The server** is `http.server` with a hand-rolled router
(`backend/router/main.py`) and a handler per response type — page, static,
action, bad request. `GET` serves the controller page and its assets, with
`.py` explicitly refused; `POST` carries the actions.

**Every action is one JSON POST** of `{op: 'remote', data: {action, ...}}` to
`/mouse`, `/keyboard`, `/volume`, `/scroll` or `/quick-action`.

**Actions are queued, not executed inline.** `ControllerManager` is a
singleton holding a `Queue`; a POST drops the instruction in and returns
straight away, while one daemon worker thread drains it into `pynput` calls
and exits when the queue empties. Mouse movement arrives as a stream of small
deltas while a finger is down, so doing that work on the request thread would
make the pointer lag the finger.

**Moves are relative, with a force multiplier** — the page sends `dx`, `dy`
and a `force` from how fast the finger is travelling, so a flick crosses the
screen and a slow drag is precise. There is no absolute positioning; the
phone never needs to know the screen size.

**The QR code** is generated at startup from the LAN address, which is found
by opening a UDP socket to an unroutable address and reading back the local
end — no traffic sent, no dependency on hostname resolution.

## Known issues

- The controller layout wants about 540 px of width. On a narrower screen —
  which is most phones in portrait — the volume rocker is pushed off the right
  edge, and `overflow: hidden` on `<body>` means you can't scroll to it. The
  left scroll rocker, trackpad and keyboard are all still usable.
- Plain HTTP on the LAN, and anyone who can reach port 8000 can drive the
  machine. Fine on a home network; don't run it on one you don't trust.
