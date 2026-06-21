# alsa-or-jack-pulse-bridge

Two small, self-contained **PulseAudio compatibility shims** for systems that do
**not** run PulseAudio or PipeWire. They let applications that hard-depend on a
PulseAudio socket (Steam, many games, Firefox, Discord, mpv, …) work on a
**pure-ALSA** or **JACK** sound stack.

Each one is a minimal PulseAudio *native-protocol server*: it creates the
PulseAudio socket those apps look for, speaks just enough of the protocol to
accept their audio, and forwards the PCM to your real backend.

| File | Backend | Use it if… |
|------|---------|------------|
| `pulse_alsa_bridge.c` | **ALSA** (libasound) | your system is plain ALSA (e.g. you just use `alsamixer`) |
| `pulse_jack_bridge.c` | **JACK** (libjack) | your system runs a JACK audio stack |

There is **no PulseAudio daemon, no PipeWire, and no `pulseaudio` package**
involved — these are the entire "PulseAudio server" as far as the apps can tell.

---

## How it works

A PulseAudio client (the app) connects to a UNIX socket, normally at
`$XDG_RUNTIME_DIR/pulse/native`. libpulse checks that path automatically, so as
long as the bridge has created the socket there, **the app connects with no
configuration**. The bridge mixes all incoming streams in software and writes
the result to your backend (one ALSA device, or two JACK output ports).

```
 game / app ──libpulse──▶  $XDG_RUNTIME_DIR/pulse/native  ──▶  bridge  ──▶  ALSA  or  JACK
```

Run **only one** bridge at a time — they both create the same socket.

---

## Build

You only need a C compiler, `pkg-config`, and the dev headers for the backend
you want.

### ALSA bridge
```sh
gcc -O2 -Wall -o pa-alsa-bridge pulse_alsa_bridge.c $(pkg-config --cflags --libs alsa) -lpthread -lm
```
Requires: `build-essential pkg-config libasound2-dev`

### JACK bridge
```sh
gcc -O2 -Wall -o pulse-jack-bridge pulse_jack_bridge.c $(pkg-config --cflags --libs jack)
```
Requires: `build-essential pkg-config libjack-jackd2-dev` (or `libjack-dev`)

On Debian/Devuan/Ubuntu, install everything for both with:
```sh
sudo apt install build-essential pkg-config libasound2-dev libjack-jackd2-dev
```

---

## Usage — ALSA bridge

Start the bridge, then launch your app:

```sh
# foreground, in its own terminal (shows logs; Ctrl+C to stop)
./pa-alsa-bridge
```

In another terminal just run the app normally — it finds the socket on its own:

```sh
steam
paplay /usr/share/sounds/alsa/Front_Center.wav
mpv --ao=pulse music.flac
```

To keep it running after you close the terminal (e.g. so it survives while a game
runs), start it **detached** and stop it when done:

```sh
setsid ./pa-alsa-bridge >/tmp/pa-alsa-bridge.log 2>&1 &
# ... play your games / apps ...
pkill -f pa-alsa-bridge
```

### Notes
- It opens the ALSA **`default`** device. Volume is still controlled by
  `alsamixer` exactly as before — the bridge just feeds your normal ALSA card.
- Point it at a different device without recompiling:
  ```sh
  PULSE_BRIDGE_ALSA_DEV=plughw:0,0 ./pa-alsa-bridge
  ```
- Verbose logging for troubleshooting:
  ```sh
  PULSE_BRIDGE_DEBUG=1 ./pa-alsa-bridge
  ```

---

## Usage — JACK bridge

**jackd must already be running** — the bridge will not start a JACK server.

```sh
# example: start jackd if you haven't already
jackd -d alsa -d hw:0 &

./pulse-jack-bridge
```

The bridge appears as a JACK client named **`steam-pulse-bridge`** with two
output ports, `playback_1` and `playback_2`. It does **not** auto-connect them,
so wire them to your hardware outputs once (or do it in `qjackctl` / Carla):

```sh
jack_connect steam-pulse-bridge:playback_1 system:playback_1
jack_connect steam-pulse-bridge:playback_2 system:playback_2
```

Then launch your PulseAudio app as above. Stop with Ctrl+C, or
`pkill -f pulse-jack-bridge` if you ran it detached.

---

## Troubleshooting

**App says it can't connect to PulseAudio / no sound.**
Make sure the bridge is running and the socket exists:
```sh
ls -l "${XDG_RUNTIME_DIR:-/run/user/$(id -u)}/pulse/native"
```

**`XDG_RUNTIME_DIR` is not set** (common on sysvinit / no-elogind systems).
The bridge falls back to another path and prints a line like:
```
export PULSE_RUNTIME_PATH=/home/you/.config/pulse/<machine-id>-runtime
```
`export` that variable in the same shell **before** launching Steam, so
pressure-vessel (the Steam Runtime container) forwards the right socket inside.

**ALSA bridge fails with "cannot open ALSA device 'default'".**
Your ALSA `default` isn't usable (busy, or a broken `.asoundrc`). Try another
device, e.g. `PULSE_BRIDGE_ALSA_DEV=plughw:0,0 ./pa-alsa-bridge`, and check the
card with `aplay -l`.

**JACK bridge exits immediately.**
jackd isn't running, or you don't have permission to connect. Start jackd first
and confirm with `jack_lsp`.

**Pitch sounds wrong / chipmunk or slow.**
The bridge fixates the stream's sample rate to the backend's rate and does no
resampling of its own; conformant libpulse clients resample to match. If an app
ignores that, force a rate — for ALSA, run the bridge against a `plug` device
(the default already does) so ALSA handles the conversion.

---

## Scope / limitations

These implement just enough of the PulseAudio native protocol for **playback** to
work reliably:

- Playback streams, software mixing of up to 8 concurrent streams, cork/uncork,
  flush, latency queries, sink/server info, and the stream-restore /
  device-manager extension stubs Steam expects.
- **No recording/capture** (record streams return "not implemented").
- No per-app volume control via the PA protocol (use `alsamixer` / JACK).
- Targets PulseAudio protocol version up to 35 (PA 17.x); clients negotiate down.

If you need full PulseAudio features, run real PulseAudio/PipeWire instead — the
point of these shims is to *avoid* doing that on a lean ALSA or JACK system.
