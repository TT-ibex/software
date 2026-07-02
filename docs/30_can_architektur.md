# IBEX G3 – CAN-Architektur

## Busse (Vorschlag, angelehnt an Bestand TTC60)

| Bus | Teilnehmer | Protokoll | Baudrate |
|---|---|---|---|
| CAN 1 | XL-Controller ↔ DM430 Display | PLUS+1 proprietär / CANopen | 250 kBit/s (TBD) |
| CAN 2 | XL-Controller ↔ Kohler ECV936 EFI-ECU | TBD (Kohler-Spezifikation, vermutlich J1939-basiert) | 250 kBit/s (TBD) |
| Service | PLUS+1 Service Tool über CG150 | PLUS+1 | – |

Im Bestand (TTC60): CAN0 = CANopen Programmierung, CAN1 = CANopen HMI,
separater Motor-CAN (CANM_H/CANM_L auf Bl. 10). Beim XL-Controller ist zu prüfen,
wie viele CAN-Schnittstellen verfügbar sind (klein = i. d. R. 2) – dann teilen sich
Display und Service Tool ggf. einen Bus.

## Controller ↔ Display DM430

Das DM430 bekommt eine **eigene PLUS+1-Applikation** (Screens) und tauscht mit dem
Hauptcontroller zyklische Telegramme:

**Controller → Display (Anzeige):**
- Motordrehzahl, Öldruck-Status, MIL/Motorstörung
- Hydrauliköltemperatur, Öltanktemperatur
- Drücke Fahrantrieb links/rechts, Druck Arbeitsgerät
- Betriebsstunden
- Aktive Betriebsart (Pult/Funk), Totmann-Status
- Fehler-/Warnliste

**Display → Controller (Bedienung/Parameter):**
- Parameteränderungen (Rampen, Endstromwerte, Maximalwerte)
- Quittierung von Meldungen
- Servicemenü-Funktionen

## Controller ↔ Kohler EFI

Zu klären mit Kohler-Unterlagen (siehe offene Punkte): verfügbare Botschaften
(Drehzahl, Kühlmittel-/Öltemperatur, MIL, Fehlercodes, ggf. Drehzahlvorgabe).
Fallback: diskrete Signale wie im Bestand (Drehzahl, Öldruck, MIL, Motorstörung).

## Funkfernbedienung

Bestand: WAVE-Empfänger diskret verdrahtet (FB, TOT, Startfreigabe, Stop-Kette).
Falls der Empfänger eine CAN-Schnittstelle bietet, sollten Fahr-/Arbeitsbefehle
über CAN übertragen werden – das entlastet das Pin-Budget erheblich und erlaubt
Plausibilisierung (Timeout = Funkabriss → Neutral + Bremse).
