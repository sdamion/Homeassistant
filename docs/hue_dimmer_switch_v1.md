[← Alle blueprints](../README.md) · [YAML-bestand](../blueprints/hue_dimmer_switch_v1.yaml)

# Hue Dimmer Switch v1

De bovenste en onderste knop werken onafhankelijk. Druk één keer om de gekoppelde lamp of radio aan te zetten en nogmaals op **dezelfde knop** om die uit te zetten.

| Knop van boven naar beneden | Functie |
| --- | --- |
| 1 · Boven | Eerste apparaat aan of uit |
| 2 · Plus | Meer licht of harder geluid |
| 3 · Min | Minder licht of zachter geluid |
| 4 · Onder | Tweede apparaat aan of uit |

## Instellen

Je hebt Home Assistant **2026.11.0** of hoger met de MQTT-integratie nodig. De blueprint gebruikt de Zigbee2MQTT-knopcodes van de Philips Hue Dimmer Switch van de [eerste generatie](https://www.zigbee2mqtt.io/devices/324131092621.html) en de [tweede generatie](https://www.zigbee2mqtt.io/devices/929002398602.html). De versie **v1** slaat op de blueprint.

1. [Installeer de blueprint](../README.md#een-automatiseringsblueprint-installeren) en maak een automatisering met **Hue Dimmer Switch v1**.
2. Vul het MQTT-topic in, bijvoorbeeld `zigbee2mqtt/Badkamer Dimmer`. Neem hoofdletters en spaties precies over en laat `/action` weg.
3. Kies voor **knop 1** en **knop 4** apart een functie. Kies bij **Lamp of schakelaar** het apparaat voor die knop. Je kunt een knop ook op **Ongebruikt** zetten.
4. Kies voor **knoppen 2 en 3** de stand **Automatisch**, **Alleen licht** of **Alleen volume**.
5. Selecteer voor radio, volume of **Speaker aan en uit** een speaker. Kies voor radio ook een zender. Sla de automatisering op.

## Voorbeelden

| Bediening | Knop 1 · Boven | Knop 4 · Onder | Plus en min |
| --- | --- | --- | --- |
| Twee lampen | Lamp of schakelaar → `light.plafond` | Lamp of schakelaar → `light.spiegel` | Alleen licht |
| Lamp en radio | Lamp of schakelaar → `light.plafond` | Radio starten en stoppen | Automatisch |

**Twee lampen** – Als beide lampen aanstaan, dim je ze samen. Wil je alleen de spiegellamp dimmen, zet dan de plafondlamp uit met knop 1. Met knop 4 kun je de spiegellamp zelf aan- en uitzetten.

**Lamp en radio** – Kies bijvoorbeeld `media_player.badkamer` en FunX. Druk op knop 4 om FunX te starten. Plus en min regelen nu het volume. Druk opnieuw op knop 4 om de radio te stoppen. Plus en min regelen dan weer de plafondlamp als die aanstaat. Je kunt de functies van knop 1 en 4 ook omwisselen.

**Automatisch** kijkt of de gekozen speaker afspeelt of buffert (`playing` of `buffering`). Ook muziek die je via een andere app hebt gestart telt mee. Pauzeer of stop de muziek om weer te dimmen. Zonder speaker regel je in deze stand alleen het licht.

**Radio** biedt FunX, BNR Nieuwsradio en een eigen MP3-stream of `media-source://`-adres. Voor BNR heb je [Radio Browser](https://www.home-assistant.io/integrations/radio_browser/) nodig. De radioknop stopt wat de gekozen speaker op dat moment afspeelt, ook als dat andere muziek is.

## Stapgrootte en vasthouden

De standaardstap is 5 procentpunten voor helderheid en 2 voor volume. Je kunt deze waarden aanpassen onder **Licht** en **Volume**. De helderheid loopt standaard van 1% tot 100% met een overgang van 0,2 seconde. Uitgeschakelde lampen, lampen zonder helderheidswaarde en schakelaars worden overgeslagen. Geeft de speaker geen volumeniveau door, dan gebruikt hij zijn eigen volumestappen.

Een korte druk geeft één stap. Bij vasthouden geeft elk `up_hold`- of `down_hold`-bericht een extra stap. Loslaten doet niets. Reageert de Dimmer Switch niet, controleer dan of het ingestelde MQTT-topic bij een druk op **Plus** een JSON-bericht met `"action":"up_press"` ontvangt.
