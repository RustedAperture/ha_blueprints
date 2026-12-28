# Home Assistant Blueprints

Reusable Home Assistant automations for IKEA remotes, a door/window sensor, and lighting based on ambient brightness and presence.

| Blueprint | Requires | What it does | Import |
| --- | --- | --- | --- |
| [IKEA BILRESA Dual Button](blueprints/controllers/ikea_bilresa_dual_button/ikea_bilresa_dual_button.yaml) | Matter | Single press, double press, hold, and release for one or more dual-button remotes. | [Import](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FRustedAperture%2Fha_blueprints%2Fblob%2Fmain%2Fblueprints%2Fcontrollers%2Fikea_bilresa_dual_button%2Fikea_bilresa_dual_button.yaml) |
| [IKEA RODRET E2201 Dimmer](blueprints/controllers/ikea_e2201/ikea_e2201.yaml) | Matter, Zigbee2MQTT, ZHA, deCONZ | Button actions for one or more RODRET remotes, with optional virtual double presses and repeating hold actions. | [Import](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FRustedAperture%2Fha_blueprints%2Fblob%2Fmain%2Fblueprints%2Fcontrollers%2Fikea_e2201%2Fikea_e2201.yaml) |
| [IKEA MYGGBETT E2492 Door/Window Sensor](blueprints/automation/ikea_myggbett_e2492/ikea_myggbett_e2492_matter_door_sensor.yaml) | Matter | Immediate and delayed open/close actions, an optional timed action on open, and optional low-battery alerts. | [Import](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FRustedAperture%2Fha_blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fikea_myggbett_e2492%2Fikea_myggbett_e2492_matter_door_sensor.yaml) |
| [Ambient Light & Presence Lighting](blueprints/automation/ambient_light_presence/ambient_light_presence.yaml) | Numeric sensor, person, and light entities | Turns lights on when it's dark, someone is home, and the awake window is active. Sustained brightness can turn them off. | [Import](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FRustedAperture%2Fha_blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fambient_light_presence%2Fambient_light_presence.yaml) |

## Import and update

1. Select **Import** next to a blueprint. You can also copy its GitHub file URL and paste it under **Settings → Automations & scenes → Blueprints → Import blueprint**.
2. Preview and import the blueprint, then select it from the Blueprints list to create an automation.
3. Choose your entities and actions, then save the automation.

To update a blueprint, open its menu in the Blueprints list and choose **Re-import blueprint**. Home Assistant applies the updated blueprint when automations reload. [Home Assistant blueprint guide](https://www.home-assistant.io/docs/automation/using_blueprints/)

## Setup notes

- **BILRESA** · Add the first button entity from each remote to **Up buttons**, and the second to **Down buttons**. All remotes selected in one automation share its actions.
- **RODRET** · Select the primary **Controller Device**. For Matter, add each remote's up and down button entities under **Matter options**. For Zigbee, use **Additional Zigbee remotes** for extra ZHA or deCONZ devices or add a Zigbee2MQTT MQTT trigger per extra remote using its exact `…/action` topic.
- **MYGGBETT** · Select the door or window binary sensor and configure the open and close actions you need. Enable **Timed Open Action** for use cases like turning a light on when a door opens and off after a delay.
- **Ambient lighting** · Select a numeric light sensor, the people to check for presence, and the light to monitor. Set the sensor direction and dark/bright thresholds, then configure the turn-on and turn-off actions. No helper entities are required.

## Credits

The RODRET blueprint builds on EPMatt's [Awesome HA Blueprints](https://github.com/EPMatt/awesome-ha-blueprints). The MYGGBETT blueprint builds on [aledziko's Home Assistant blueprints](https://github.com/aledziko/HA-blueprints).
