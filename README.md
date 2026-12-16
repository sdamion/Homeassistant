# Home Assistant-blueprints

Kies een blueprint voor je apparaat. Klik op de naam voor de handleiding met de vereisten, instellingen en een praktijkvoorbeeld. Via **YAML** open je het bestand dat je in Home Assistant installeert.

## Overzicht

| Blueprint | Wat kun je ermee? | Koppeling | Home Assistant vanaf | Bestand |
| --- | --- | --- | --- | --- |
| [Hue Dimmer Switch v1](docs/hue_dimmer_switch_v1.md) | Twee lampen of een lamp en radio afzonderlijk aan- en uitzetten en met de middelste knoppen licht of volume regelen | Zigbee2MQTT | 2026.11.0 | [YAML](blueprints/hue_dimmer_switch_v1.yaml) |
| [Hue Tap Dial v5](docs/hue_tap_dial_v5.md) | Lampen en schakelaars bedienen, radio starten en met de ring dimmen of het volume regelen | Zigbee2MQTT | 2026.11.0 | [YAML](blueprints/hue_tap_dial_v5.yaml) |

## Een automatiseringsblueprint installeren

Deze repository is privé. Download het YAML-bestand terwijl je bent ingelogd op GitHub.

1. Open **YAML** in het overzicht en klik op **Download raw file**.
2. Open de Home Assistant-configuratiemap waarin `configuration.yaml` staat. Plaats het bestand in `blueprints/automation/sdamion/`. Maak de mappen aan als ze ontbreken.
3. Ga in Home Assistant naar **Instellingen → Automatiseringen en scènes → Blueprints**. Kies de blueprint om een automatisering te maken.
4. Vul de instellingen in volgens de handleiding en sla de automatisering op.

Je kunt dezelfde blueprint voor meerdere apparaten gebruiken. Maak daarvoor per apparaat een eigen automatisering.

Lees meer in de [Home Assistant-handleiding voor blueprints](https://www.home-assistant.io/docs/automation/using_blueprints/).
