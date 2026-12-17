# Home Assistant blueprints

[Nederlands](#nederlands) · [English](#english)

## Nederlands

Kies een blueprint voor je apparaat. Klik op de naam voor de handleiding met de vereisten, instellingen en een praktijkvoorbeeld. Via **YAML** open je het bestand dat je in Home Assistant installeert.

Beide blueprints vereisen **Home Assistant 2026.11.0** of hoger, de MQTT-integratie en **Zigbee2MQTT**.

| Blueprint | Wat kun je ermee? | Bestand |
| --- | --- | --- |
| [Hue Dimmer Switch](docs/hue_dimmer_switch.md) | Schakel twee lampen of een lamp en de radio afzonderlijk aan en uit. Regel de helderheid of het volume met de middelste knoppen. | [YAML](blueprints/hue_dimmer_switch.yaml) |
| [Hue Tap Dial](docs/hue_tap_dial.md) | Bedien lampen, schakelaars en radio. De ring regelt het volume of dimt één lamp tegelijk. Kies per Tap een standaardlamp. | [YAML](blueprints/hue_tap_dial.yaml) |

### Een automatiseringsblueprint installeren

1. Open **YAML** in het overzicht en klik op **Download raw file**.
2. Open de Home Assistant-configuratiemap waarin `configuration.yaml` staat. Plaats het bestand in `blueprints/automation/sdamion/`. Maak de mappen aan als ze ontbreken.
3. Ga in Home Assistant naar **Instellingen → Automatiseringen en scènes → Blueprints**. Kies de blueprint om een automatisering te maken.
4. Vul het volledige MQTT-topic van je apparaat in, bijvoorbeeld `zigbee2mqtt/Badkamer Dimmer`, zonder `/action`. Stel de knoppen in en sla de automatisering op.

Je kunt dezelfde blueprint voor meerdere apparaten gebruiken. Maak daarvoor per apparaat een eigen automatisering.

Lees meer in de [Home Assistant-handleiding voor blueprints](https://www.home-assistant.io/docs/automation/using_blueprints/).

## English

Choose your device below. Select its name to open the setup guide or **YAML** to get the blueprint file. The detailed guides and blueprint settings are in Dutch.

Both blueprints require **Home Assistant 2026.11.0** or later, the MQTT integration and **Zigbee2MQTT**.

| Blueprint | What can you do with it? | File |
| --- | --- | --- |
| [Hue Dimmer Switch](docs/hue_dimmer_switch.md) | Use the top and bottom buttons to toggle two lights independently, or assign one to a light and the other to the radio. Adjust brightness or volume with the middle buttons. | [YAML](blueprints/hue_dimmer_switch.yaml) |
| [Hue Tap Dial](docs/hue_tap_dial.md) | Control lights, switches and radio. The ring adjusts volume or dims one light at a time. Choose a default light for each Tap. | [YAML](blueprints/hue_tap_dial.yaml) |

### Install an automation blueprint

1. Select **YAML** in the table above, then click **Download raw file**.
2. Open the Home Assistant configuration folder containing `configuration.yaml`. Save the file in `blueprints/automation/sdamion/`. Create the folders if needed.
3. In Home Assistant, go to **Settings → Automations & scenes → Blueprints**. Select the blueprint to create an automation.
4. Enter your device’s full MQTT topic, such as `zigbee2mqtt/Bathroom Dimmer`, without `/action`. Assign the buttons and save the automation.

For the Tap Dial, select your default light under **Standaardlamp voor de draairing**. If you leave it blank, the first light assigned to a button is the default. Start turning within 5 seconds of switching on another light with the Tap to dim only that light. The ring returns to the default 10 seconds after switch-on, even if you keep turning. An active radio started with the Tap takes priority.

To use the same blueprint with multiple remotes, create one automation per remote.

For more information, see the [Home Assistant guide to using blueprints](https://www.home-assistant.io/docs/automation/using_blueprints/).
