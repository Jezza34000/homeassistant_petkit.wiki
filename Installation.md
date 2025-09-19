# Installation

![Minimal HA version required](https://img.shields.io/badge/Minimal%20HA%20required-2025.1.0-blue?style=for-the-badge&color=41BDF5)

## Installation via HACS (Recommended)

The easiest way is to use HACS (Home Assistant Community Store).

### Automatic Installation

Click this button to open the repository directly in HACS:

[![Open your Home Assistant instance and open the repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg?style=flat-square)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Jezza34000&repository=homeassistant_petkit&category=integration)

### Manual Installation via HACS

If the automatic button doesn't work, follow these steps:

1. Open HACS (Home Assistant Community Store)
2. Search for `Petkit` in the integrations list
3. Install the integration
4. Restart Home Assistant
5. After restart, you should see the Petkit integration available in: `Settings` → `Devices & Services` → `Add Integration` → search for `Petkit`

## Manual Installation (without HACS)

If you don't want to use HACS, you can install the integration manually:

1. Download the latest version from [GitHub releases](https://github.com/Jezza34000/homeassistant_petkit/releases)
2. Extract the archive
3. Copy the `custom_components/petkit` folder to your Home Assistant `custom_components` folder
4. Restart Home Assistant
5. After restart, you should see the Petkit integration available in: `Settings` → `Devices & Services` → `Add Integration` → search for `Petkit`

## Next Steps

Once installation is complete, check the [Configuration](Configuration) page to configure your Petkit devices.

## Installation Issues

If you encounter problems, check the [Troubleshooting](Troubleshooting) page or join our [Discord](https://discord.gg/Va8DrmtweP) for help.