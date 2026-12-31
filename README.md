# Sentio integration for Home Assistant
[![Sentio](https://img.shields.io/github/v/release/astrandb/sentio)](https://github.com/astrandb/sentio/releases/latest) [![hacs_badge](https://img.shields.io/badge/HACS-Default-blue.svg)](https://github.com/custom-components/hacs)  [![Downloads for latest release](https://img.shields.io/github/downloads-pre/astrandb/sentio/latest/total.svg)](https://github.com/astrandb/sentio/releases/latest)

Custom component for Sentiotec sauna controller for integration in  Home Assistant

## Preparation
In order to connect the Sentio Pro sauna controller you need a serial port with RS-485 interface on the server running Home Assistant. The integration uses the serial support that is built-in to Home Assistant. Thus most serial interfaces including TCP proxies should work.

## Installation
### Install with Marketplace (Recommended)
Search for Sentio integration and install it directly from Marketplace. Select your serial interface when prompted. HA will keep track of updates and you can easily upgrade to latest version.

### Install manually
If you want to install manually, you probably already know how to proceed.

### Configuration
Goto Settings->Integrations and press (+ Add integration)

Search for Sentio

Enter the port to use. On Linux typically /dev/ttyUSB0 .

Relevant entities will be created in HA depending on what the connected controller model supports

## Known limitations

The representation is varying for different Sentio Pro models. The support is fairly complete for models C2, C3, D2 & D3. If you miss any features, please create an issue here.

## Links
[Documentation](https://github.com/astrandb/sentio/wiki)

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=astrandb&repository=sentio&category=integration)

## Disclaimer
The package and its author are not affiliated with Sentiotec or Harvia. Use at your own risk.

## License
The package is released under the MIT license.
