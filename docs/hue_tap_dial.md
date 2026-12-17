[← Alle blueprints](../README.md) · [YAML-bestand](../blueprints/hue_tap_dial.yaml)

# Hue Tap Dial

Met de vier knoppen van de Philips Hue Tap Dial schakel je lampen en schakelaars of start je een radiozender. De draairing regelt het volume zolang een via deze Tap gestarte speaker actief is. Anders dim je één lamp of lichtgroep tegelijk.

## Wat heb je nodig?

- Home Assistant **2026.11.0** of hoger, met de MQTT-integratie.
- Een Hue Tap Dial die via Zigbee2MQTT berichten met een JSON-veld `action` verstuurt.
- Voor radio een mediaspeler die de gekozen stream kan afspelen. De voorinstelling **BNR Nieuwsradio** gebruikt de integratie [Radio Browser](https://www.home-assistant.io/integrations/radio_browser/). **FunX** gebruikt een directe MP3-stream.

## De knoppen instellen

1. [Installeer de blueprint](../README.md#een-automatiseringsblueprint-installeren) en open **Hue Tap Dial** in Home Assistant.
2. Vul bij **MQTT-topic van de Tap** het volledige apparaattopic in, bijvoorbeeld `zigbee2mqtt/Badkamer Tap`. Neem hoofdletters en spaties precies over en laat `/action` weg.
3. Kies voor elke knop **Lamp of schakelaar**, **Radio** of **Ongebruikt**. Standaard staan alle vier de knoppen op **Ongebruikt**.
4. Kies bij **Lamp of schakelaar** één lamp of schakelaar. Kies bij **Radio** een speaker en een zender. Je kunt ook een eigen MP3-stream of `media-source://`-adres invoeren en de stream een naam geven.
5. Kies bij **Standaardlamp voor de draairing** de lamp die je normaal wilt dimmen. Laat je dit veld leeg, dan gebruikt de ring de eerste lamp op knop 1 tot en met 4. Schakelaars en speakers tellen niet mee.
6. Geef de automatisering een herkenbare naam en klik op **Opslaan**.

## Tijdelijk een andere lamp dimmen

Zet een lamp aan met een knop op deze Tap en begin **binnen 5 seconden** te draaien. Alleen die lamp dimt. Precies **10 seconden na het aanzetten** bedient de ring weer de standaardlamp, ook als je blijft draaien. Begin je pas na de eerste 5 seconden, dan bedien je meteen de standaardlamp.

Stel dat de plafondlamp je standaardlamp is. Je zet de vloerlamp aan en draait na 3 seconden. Na 8 seconden dim je nog steeds de vloerlamp. Na 10 seconden dim je de plafondlamp. Zet je tussendoor met de Tap een andere lamp aan, dan begint voor die lamp een nieuw tijdvenster.

De ring zet geen lampen aan. Staat de standaardlamp uit, dan blijven de andere lampen na het tijdvenster op hun huidige helderheid. De automatisering gebruikt per Tap twee tijdelijke scènes om de lampkeuze en de eerste draai te onthouden. Deze scènes worden nooit geactiveerd.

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

De standaardgrenzen zijn 1% en 100%, met een overgangstijd van 0,2 seconde. Kies je een lichtgroep, dan dimmen de lampen in die groep samen.

Als er meerdere speakers actief zijn, regelt de ring het volume van de laatst via deze Tap gestarte speaker die nog actief is. De automatisering gebruikt een tijdelijke scène om per speaker de laatste radioknop te onthouden. De scène wordt nooit geactiveerd.

**Gebruik je een gedeelde receiver?** Zet onder **Radio** de optie **Speaker uitschakelen als stoppen niet werkt** uit. Standaard probeert de automatisering de speaker uit te schakelen als die twee seconden na het stopcommando nog actief is.

## Als iets anders werkt dan verwacht

| Probleem | Wat kun je controleren? |
| --- | --- |
| Geen enkele knop reageert | Controleer of je op het ingevulde MQTT-topic een bericht zoals `{"action":"button_1_press"}` ontvangt en of de knop een functie heeft. |
| De ring dimt de lamp niet | Controleer of de gekozen lamp aanstaat en in Home Assistant een getal bij `brightness` heeft. Bij een ontbrekende waarde kun je in Zigbee2MQTT onder **Blootgestelde functies** de helderheid verversen. |
| De ring dimt een lamp terwijl de radio speelt | Start de zender met een radioknop op deze Tap. De speaker moet de status `playing`, `buffering` of `on` doorgeven. |
| Het volume verandert in andere stappen | Als de speaker geen volumeniveau doorgeeft, gebruikt de blueprint de volumestappen van de speaker zelf. |
| De speaker ondersteunt geen dempen | Zet onder **Radio** de optie **Tijdelijk dempen bij starten** uit. Standaard wacht de automatisering 500 ms vóór het afspelen en 2 seconden voordat het geluid terugkomt. |
