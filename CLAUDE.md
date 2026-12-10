# IoTSound (fork of iotsound/iotsound)

Multi-room audio streamer for Raspberry Pi (Bluetooth, AirPlay, Spotify Connect), formerly balenaSound.
This fork (`paulijosey/iotsound`) carries three changes on top of upstream `master` (`6766a50`) and is deployed
to the balenaCloud fleet `paul_joseph241/home-sound` (two Raspberry Pi 4: `living-stream`, `kitchen-stream`).

## Layout

- `docker-compose.yml`: all services of one device.
- `core/audio`: PulseAudio; routes `balena-sound.input` to the `snapcast` sink (multi-room) or straight to the output.
- `core/multiroom/server`, `core/multiroom/client`: Snapcast server and client, which keep the rooms in sync.
- `core/sound-supervisor`: decides the mode (`MULTI_ROOM`, `MULTI_ROOM_CLIENT`, `STANDALONE`) and the master device.
- `plugins/bluetooth`, `plugins/airplay`, `plugins/spotify`: audio sources.
- `docs/`: user documentation; `docs/03-customization.md` lists the `SOUND_*` variables, `docs/ARCHITECTURE.md`
  explains how the services fit together.

Most services are thin layers over prebuilt block images (`bh.cr/balenalabs/...`, `bh.cr/g_tomas_migone1/multiroom-*`)
that are no longer maintained. To change what is inside one, override the file in the service's Dockerfile.

## Commands

- Deploy: `balena push paul_joseph241/home-sound` from the branch to release. It releases to **both** Pis.
- Shell on a device's host OS: `balena device ssh <uuid>`; containers are managed there with `balena ps`, `balena logs`, `balena exec`.
- There are no tests or linters for the services touched here; changes are verified on a device.

## Changes in this fork

All are on the branch `feat/configurable-multiroom-buffer`, stacked in the order below
(`fix/snapserver-latency-creep`, then `fix/bluetooth-reconnect-last-device`).

### Multi-room latency creeping up to tens of seconds (upstream issue #477)

- Cause: snapserver 0.26.0 in the multiroom image reads one 20 ms chunk per timer tick from PulseAudio and never
  drains a backlog, so every hiccup adds permanent delay.
- Fix: `core/multiroom/server/Dockerfile.template` builds snapserver 0.27.0, which fast-forwards when it falls
  behind, and copies it over the 0.26.0 binary. Clients stay on 0.26.0.
- Status: running on both Pis since 2026-12-10; that the delay stays flat over days is not yet confirmed.
- Check: `pactl list source-outputs` in the `audio` container shows the capture backlog as buffer latency.

### Phone has to be re-paired after a reboot

- Finding: at start the stock agent called `Connect()` on every paired device. With bluez 5.72 this goes over
  Low Energy for dual-mode phones and never times out, so the Pi kept connection attempts open to all of them.
  Pairing keys themselves do survive reboots (`/var/lib/bluetooth` on the host is persistent).
- Fix: `plugins/bluetooth/bluetooth-agent` (copy of the block's agent, v0.1.8) remembers the last connected
  device in the `bluetoothagent` volume, reconnects only its A2DP profile, and cancels the attempt after 20 s.
- Status: deployed 2026-12-10. That this was what broke the Pixel's pairing is not yet confirmed; the reconnect
  of a present phone is untested.

### Tunable multi-room lag

- The ~2 s between source and speakers is: source (~0.2 s for Bluetooth), PulseAudio loopback into snapcast
  (~0.24 s), snapcast sync buffer (1.0 s), PulseAudio loopback to the sound card (~0.23 s).
- `core/multiroom/server/start.sh` passes `SOUND_MULTIROOM_BUFFER_MS` to snapserver as `--stream.buffer`.
- The fleet sets `SOUND_MULTIROOM_BUFFER_MS=400`, `SOUND_INPUT_LATENCY=60`, `SOUND_OUTPUT_LATENCY=60`
  (set 2026-12-10, not yet checked by ear). Raise them if playback drops out; `living-stream` has a weak Wi-Fi link.

## Easy to break

- Restarting the host's `bluetooth` service makes the `bluetooth` container exit with code 0; it does not come
  back on its own (`restart: on-failure`) and the adapter name resets to `balena`. Start the container again.
- `balena push` creates a release for the whole fleet, also when only one service changed.
- The fleet has three failed 3.12.0 releases from November 2025 whose cause was never looked into; releases
  from this fork are 3.11.0+revN (`balena.yml`).
