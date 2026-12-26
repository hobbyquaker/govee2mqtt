# Changelog

## 0.2.4

### Security

- **`ws` 8.23.4 and `ip-address` 10.7.8 in the Docker image.** The versions locked until now have
  known vulnerabilities; the one rated high is memory exhaustion in `ws` through unbounded automatic
  pong responses ([GHSA-37g9-w4hg-h9qr](https://github.com/advisories/GHSA-37g9-w4hg-h9qr)). The
  practical risk is small: both packages come in through the MQTT client, `ws` is used only
  when the broker URL is `ws://` or `wss://` and then talks to your own broker only, `ip-address` only
  behind a SOCKS proxy. A new installation from npm already resolves the fixed versions; an existing
  one gets them when it is updated to this release.

Nothing else changes: no topic, payload or option.

## 0.2.3

### Fixed

- **Home Assistant never showed whether a light was on or off.** The light's state template
  rendered `ON`/`OFF`, but Home Assistant compares the rendered state with `payload_on`/`payload_off`,
  which are `true`/`false` here (the words the `power` command takes), so no state ever matched. The
  template now renders `true`/`false`; with `--no-json-payloads` the plain payload already is that and
  the template is gone.
- **Home Assistant read the colour temperature as mireds.** The discovery carried
  `clr_temp_kelvin`, which is not a key Home Assistant knows (the abbreviation of
  `color_temp_kelvin` is `clr_temp_k`), so it was dropped: a light at 4000 K showed as 250 K, and
  colour temperature commands from Home Assistant were sent in mireds. Now `clr_temp_k`.

Both are changes of the discovery payload only; no topic or payload of the adapter changes.

## 0.2.2

### Fixed

- **Home Assistant threw `ValueError: invalid literal for int() with base 10: 'None'` on every
  colour temperature of 0.** A light in colour mode reports `color_temp` 0; the discovery's colour
  temperature template rendered that as `None`, which Home Assistant's light passes to `int()`.
  The template now renders nothing for 0 (and for a missing value), which Home Assistant skips;
  with `--no-json-payloads` the plain `0` is compared as a number. The effect template no longer
  renders `None` for an empty scene either (Home Assistant took it as an effect named "None").

## 0.2.1

### Fixed

- **Home Assistant refused every device this adapter published.** The availability entries of the
  discovery payload — the shared one from the core and the per-device online one here carried `avty_tpl`. Inside an entry of an `availability` list
  that key expands to `availability_template`, which Home Assistant's schema for such an entry does
  not allow (there the template is `val_tpl`), and the device payload is validated as a whole: HA
  logged "Invalid MQTT device discovery payload" through
  `homeassistant.components.mqtt.discovery` and created nothing of the device. Found on lgtv2mqtt
  ([#20](https://github.com/hobbyquaker/lgtv2mqtt/issues/20)), fixed in `mqtt-interfaces-core`
  0.15.2 and here.
  **After updating**, clear the retained discovery messages once so nothing of the refused payloads
  is left behind (`mosquitto_sub -t 'homeassistant/device/#' -v` shows them; an empty retained
  message on such a topic removes it).
- The core moves from 0.10 to 0.15.2 with this release.

## 0.2.0

### Added

- **`--discover`** — list every Govee device on the network and exit (`--discover-json` for JSON),
  and **`-a auto`**, which fills the unicast scan list with all of them. Built on the core's
  discovery module (B-2), so `--discover-address` (a device or a `10.0.1.0/24` range a router
  away), `--discover-timeout` and `--discover-ip` come with it. `--install -a auto` resolves the
  scan once and writes the result into the instance's env file, instead of leaving every service
  start to depend on a scan.
- The `address` option is marked `x-discover` in `--config-schema`, which is how a management UI
  (she) knows to offer the scan when an instance is added — it showed nothing before. It is an
  array, so the scan fills the whole list rather than one address: this is a bridge, one instance
  for the whole LAN.

### Notes

- Needs mqtt-interfaces-core ≥ 0.10.0, whose `bindPort` this required: a Govee device answers to
  port 4002 and ignores the port the scan came from, so the core's probe on an ephemeral port
  heard nothing at all.
- Discovery is for the unicast fallback only. Where multicast works the bridge finds its devices
  by itself and needs no addresses, which is unchanged.

## 0.1.1

### Added

- Docker images on `ghcr.io/hobbyquaker/govee2mqtt`, built for amd64, arm64 and armv7 by the
  release workflow on every tag (`x.y.z`, `x.y`, `latest`); `docker run` example (host networking,
  `/data` volume) in the README.

### Fixed

- The image creates `/data` owned by `node`: on a fresh volume docker created the mount point
  root-owned, so the scene cache could not be written.

## 0.1.0

First working release (replaces the 0.0.1 placeholder).

### Added

- Govee LAN API bridge: multicast / broadcast / unicast discovery, status polling with per-device
  `online`, on/off, brightness, colour, colour temperature.
- Scenes from Govee's public scene library per model, cached in the state directory and sent as
  `ptReal` packets (verified byte-for-byte against app captures for the H606A); music modes for
  the H606A; `set/<dev>/raw` behind `--raw-set`.
- Home Assistant discovery: bridge + one device per light (`light` with effects, `select` music
  mode, diagnostics), per-device availability.
- `--map-file` device names, `--devices` filter, `--config-schema`, systemd `--install`, Dockerfile.
