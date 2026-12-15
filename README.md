# Unofficial Aton Green Storage integration

> [!WARNING]
> **This project is archived and no longer maintained.**
> It does not work with recent Home Assistant versions.
>
> Please use [wilds/hass-atonstorage](https://github.com/wilds/hass-atonstorage) instead.
> It is actively maintained and covers all the data provided by this integration.

### How to migrate

1. Remove this integration from Settings > Devices & services, then uninstall it from HACS.
2. Install [AtonStorage](https://github.com/wilds/hass-atonstorage) by following its README.
3. Update your dashboards and automations. Entity names are different and the history is not carried over.

Note: the sign of the grid power is inverted. In AtonStorage a positive value means power sent to the grid.

---

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-41BDF5.svg?style=for-the-badge)](https://github.com/hacs/integration)

This is an unofficial Home Assistant integration for the Aton Green Storage inverter.

### Data provided:
- Self sufficiency percentage
- Battery percentage
- House consumption
- Battery power
- Grid power
- Solar production
- Self consumed energy
- Bought energy
- Total consumed energy
- Solar energy
- Sold energy
- All power directions (grid to house, battery to house, solar to battery, ecc...)

## How to intall:

#### Using HACS:

Go to HACS > Integrations, open the 3 dot menu and select "Custom repositories".
Paste this repository link in the "Repository" field and select "Integration" as the 
category then click add.

At this point you should be able to just search for "Aton Green Storage" in the HACS Integrations
and install it.


#### Manual install:

Copy the custom_components/aton_storage folder in your custom_components folder and
reboot Home Assistant.
