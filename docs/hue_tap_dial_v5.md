[← Alle blueprints](../README.md) · [YAML-bestand](../blueprints/hue_tap_dial_v5.yaml)

# Hue Tap Dial v5

Met de vier knoppen van de Philips Hue Tap Dial schakel je lampen en schakelaars of start je een radiozender. De draairing regelt het volume zolang een via deze Tap gestarte speaker actief is. Anders dim je met de ring de lampen die aanstaan.

## Wat heb je nodig?

- Home Assistant **2026.11.0** of hoger, met de MQTT-integratie.
- Een Hue Tap Dial die via Zigbee2MQTT berichten met een JSON-veld `action` verstuurt.
- Voor radio een mediaspeler die de gekozen stream kan afspelen. De voorinstelling **BNR Nieuwsradio** gebruikt de integratie [Radio Browser](https://www.home-assistant.io/integrations/radio_browser/). **FunX** gebruikt een directe MP3-stream.

## De knoppen instellen

1. [Installeer de blueprint](../README.md#een-automatiseringsblueprint-installeren) en open **Hue Tap Dial v5** in Home Assistant.
2. Vul bij **MQTT-topic van de Tap** het volledige apparaattopic in, bijvoorbeeld `zigbee2mqtt/Badkamer Tap`. Neem hoofdletters en spaties precies over en laat `/action` weg.
3. Kies voor elke knop **Lamp of schakelaar**, **Radio** of **Ongebruikt**. Standaard staan alle vier de knoppen op **Ongebruikt**.
4. Kies bij **Lamp of schakelaar** één lamp of schakelaar. Kies bij **Radio** een speaker en een zender. Je kunt ook een eigen MP3-stream of `media-source://`-adres invoeren en de stream een naam geven.
5. Geef de automatisering een herkenbare naam en klik op **Opslaan**.

## Voorbeeld voor de badkamer

| Knop | Functie | Apparaat | Zender |
| --- | --- | --- | --- |
| 1 | Lamp of schakelaar | `light.badkamer` | — |
| 2 | Lamp of schakelaar | `switch.spiegel` | — |
| 3 | Radio | `media_player.badkamer` | FunX |
| 4 | Radio | `media_player.badkamer` | BNR Nieuwsradio |

Vervang de voorbeeldapparaten door je eigen entiteiten. Druk op **1** en draai aan de ring om de lamp te dimmen. Druk op **3** om FunX te starten. De ring regelt nu het volume. Met **4** wissel je naar BNR. Druk nogmaals op **4** om de radio te stoppen. De ring regelt dan weer de helderheid van de lamp.

## De draairing afstellen

Draai naar rechts voor meer licht of harder geluid en naar links voor minder licht of zachter geluid. Je kunt de stapgrootte per draaibericht aanpassen onder **Draairing – radiovolume** en **Draairing – licht**.

| Beweging | Helderheid | Volume |
| --- | ---: | ---: |
| Eén stap | 2 procentpunten | 1 procentpunt |
| Langzaam draaien | 5 procentpunten | 3 procentpunten |
| Snel draaien | 15 procentpunten | 5 procentpunten |

De ring dimt alle ingeschakelde, dimbare lampen die je aan de knoppen hebt gekoppeld. De standaardgrenzen zijn 1% en 100%, met een overgangstijd van 0,2 seconde. Schakelaars en uitgeschakelde lampen blijven ongemoeid.

Als er meerdere speakers actief zijn, regelt de ring het volume van de laatst via deze Tap gestarte speaker die nog actief is. De automatisering gebruikt een tijdelijke scène om per speaker de laatste radioknop te onthouden. De scène wordt nooit geactiveerd.

**Gebruik je een gedeelde receiver?** Zet onder **Radio** de optie **Speaker uitschakelen als stoppen niet werkt** uit. Standaard probeert de automatisering de speaker uit te schakelen als die twee seconden na het stopcommando nog actief is.

## Als iets anders werkt dan verwacht

| Probleem | Wat kun je controleren? |
| --- | --- |
| Geen enkele knop reageert | Controleer of je op het ingevulde MQTT-topic een bericht zoals `{"action":"button_1_press"}` ontvangt en of de knop een functie heeft. |
| De ring dimt de lampen terwijl de radio speelt | Start de zender met een radioknop op deze Tap. De speaker moet de status `playing`, `buffering` of `on` doorgeven. |
| Het volume verandert in andere stappen | Als de speaker geen volumeniveau doorgeeft, gebruikt de blueprint de volumestappen van de speaker zelf. |
| De speaker ondersteunt geen dempen | Zet onder **Radio** de optie **Tijdelijk dempen bij starten** uit. Standaard wacht de automatisering 500 ms vóór het afspelen en 2 seconden voordat het geluid terugkomt. |
