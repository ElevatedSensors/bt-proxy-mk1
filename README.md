# BT Proxy Mk1

[![CI](https://github.com/ElevatedSensors/bt-proxy-mk1/actions/workflows/ci.yml/badge.svg)](https://github.com/ElevatedSensors/bt-proxy-mk1/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

ESPHome firmware for the Elevated Sensors BT Proxy Mk1. It is an ESP32-C3 Bluetooth proxy for Home Assistant, with a status LED, ambient light sensor, and USB-C device power.

- Documentation: [docs.elevatedsensors.com](https://docs.elevatedsensors.com)
- Web installer: [docs.elevatedsensors.com/firmware/esp-web-tools](https://docs.elevatedsensors.com/firmware/esp-web-tools/)
- Hardware: [elevatedsensors.com](https://elevatedsensors.com)

## Repository

| File | Purpose |
| --- | --- |
| [`bt-proxy-mk1.yaml`](bt-proxy-mk1.yaml) | DIY and ESPHome dashboard-import config |
| [`bt-proxy-mk1.factory.yaml`](bt-proxy-mk1.factory.yaml) | Factory firmware with Improv provisioning and managed updates |
| [`bt-proxy-mk1.nightly.yaml`](bt-proxy-mk1.nightly.yaml) | Nightly builds based on the factory config |

Shared device packages come from [ElevatedSensors/esphome-common](https://github.com/ElevatedSensors/esphome-common).

## Getting started

Shipped devices come with factory firmware.

1. Power the device over USB-C.
2. Provision WiFi via the access point (bt-proxy-mk1-xxxxxx), open the captive portal, and provide WiFi credentials.
3. In Home Assistant, add the discovered ESPHome device.

Factory firmware checks for updates from Elevated Sensors. Use **Check for Updates** in Home Assistant, or wait for the periodic check.

## Dashboard adoption

ESPHome can adopt a factory device and import [`bt-proxy-mk1.yaml`](bt-proxy-mk1.yaml) from `main`. After adoption, the device compiles that DIY config. Managed factory updates no longer apply; updates come from the ESPHome dashboard instead.

The imported config leaves the Home Assistant API unencrypted. To enable encryption after adoption, generate a key in the ESPHome dashboard and add it under `api:`.

## Support

Report bugs or feature requests on [GitHub Issues](https://github.com/ElevatedSensors/bt-proxy-mk1/issues).

## License

MIT. See [LICENSE](LICENSE).
