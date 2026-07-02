# IBEX G3 – CAN-Architektur

## Busse (Vorschlag)

| Bus | Teilnehmer | Protokoll | Baudrate |
|---|---|---|---|
| CAN 1 | XL-Controller ↔ Display **DM430** | PLUS+1 proprietär / CANopen | 250 kBit/s (TBD) |
| CAN 2 | XL-Controller ↔ Kohler ECV936 EFI-ECU | **J1939** | 250 kBit/s |
| CAN 3 | XL-Controller ↔ IMET-Funkempfänger – **Phase 2, vorsehen** | lt. IMET (CANopen/J1939) | TBD |
| Service | PLUS+1 Service Tool über CG150 (Funktion „IBEX-Tester") | PLUS+1 | – |

Vorgabe Funktionsbeschreibung: Motor-CAN **bevorzugt direkt am Controller**
(nicht übers Display geführt), damit Motordaten auch ohne verbautes Display
auslesbar sind. Anzahl der physischen CAN-Ports des gewählten XL-Controllers
prüfen – ggf. teilen sich Display und Service Tool einen Bus, oder der
IMET-Empfänger hängt mit dem Display auf einem Bus.

## Motor Kohler ECV936 (J1939)

Zu verwendende Daten laut Funktionsbeschreibung:

| Signal | Verwendung |
|---|---|
| Motordrehzahl | Anzeige Display, Softwarefunktionen (Startverriegelung, Öldrucküberwachung ab 1000 U/min, Freigaben) |
| Motorfehler (Fehler 1–3) | Anzeige am Display, Schutzfunktionen; falls nicht über CAN auslesbar → Blinkcodes über MIL-Ausgang |
| Drosselklappenstellung | Anzeige im Servicemodus |
| Temperaturen | Servicemodus / Temperaturseite Display |
| weitere Daten | prüfen, was die ECU liefert (PGN-Liste Kohler beschaffen) |

Drehzahl-**Sollwert** an den Motor erfolgt analog (AO01: 0 V = 1500 U/min,
5 V = 3600 U/min), nicht über CAN (prüfen, ob TSC1 über J1939 alternativ möglich).

## Controller ↔ Display

**Controller → Display:**
- Motordrehzahl, Motorfehler, Drosselklappenstellung, Temperaturen (Motor)
- Hydrauliköltemperaturen (Fahrantrieb, Arbeitsgerät, Öltank)
- Drücke Fahrantrieb (4×), Druck Arbeitsgerät (Servicemodus)
- Poti-Ausgabewerte (Servicemodus)
- Zapfwellensymbol-Status (ein/blinkend/aus), Betriebsart, Vorwahl Pult/Funk
- Fehlercodes E0001–E0020, Betriebsstunden, Serviceintervall

**Display → Controller:**
- Lichtbutton (Fahrzeugbeleuchtung DO15)
- Quittierungen (z. B. Service E0020)
- Parameteränderungen (sofern Servicefunktionen aufs Display kommen)
- Fehlerseite blättern (Pfeiltasten) – rein displayintern

Hinweis: Öldruckschalter Motor geht **direkt** ans Display (Pin 10, Öldrucklampe),
nicht über CAN. Kamerafunktion entfällt (DM430 ohne Videoeingang).

## Funkfernbedienung IMET (Phase 2 – vorerst nicht umgesetzt)

Wird zunächst weggelassen; die Architektur sieht die Anbindung aber vor
(CAN-Port, DI13 Vorwahl, DO13 Startfreigabe, Timeout-Logik im SafetyManager):

- Sender mit 2 Joysticks, 3 Potis (Fahrgeschwindigkeit, Arbeitsgerät,
  Motordrehzahl), STOP-Pilz, Tasten (Arbeitsgerät Vorwahl/Start/Drehrichtung,
  ZH2/ZH3, Achsverschub, Motor-Fernstart, Verbinden); Betriebsarten Normal- und
  Schneefräsenbetrieb (Umschaltung per Tastenkombination am Sender).
- **Empfehlung:** Empfänger mit CAN-Schnittstelle → alle Funkbefehle als
  CAN-Botschaften, Timeout-Überwachung (Funkabriss → Neutral + Bremse).
- STOP-Funktion des Senders: hart verdrahtete Stop-Kette in den Zündkreis
  beibehalten (wie Bestand Bl.10), Software-Stop zusätzlich.

## Telemetrie

Bestand nutzte **TT Connect WAVE** (Motordrehzahl, Hydraulikdrücke, Temperaturen,
Poti-Ausgabewerte, Motordaten). Für die Danfoss-Plattform Ersatz klären
(z. B. PLUS+1 Connect / Telematik-Gateway am CAN).
