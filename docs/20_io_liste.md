# IBEX G3 – I/O-Liste

Quellen: Funktionsbeschreibung IBEX G3 (20.12.2023, mit E-Schema-Blattverweisen),
E-Schema E2303.4 Blatt 60 (TTC60-Übersicht). Die Spalte „Danfoss-Pin" wird nach
Festlegung des exakten Controller-Typs belegt.

Signalpegel: Versorgung 12 VDC, Sensorik ratiometrisch 0,5–4,5 V bzw. 0–5 V,
Sensorspeisung +5 V vom Steuergerät.

## Digitale Eingänge

| Nr. | Funktion | Signal | Referenz | Danfoss-Pin |
|---|---|---|---|---|
| DI01 | Totmanntaste gedrückt | 12 V dig. | Bl.70.1 | TBD |
| DI02 | Arbeitsgerät Ein/Aus (Wippschalter Bedienpult) | 12 V dig. | Bl.70.2 | TBD |
| DI03 | Zusatzhydraulik 2 Ab (Wippschalter Pult) | 12 V dig. | Bl.70.3 | TBD |
| DI04 | Zusatzhydraulik 2 Auf (Wippschalter Pult) | 12 V dig. | Bl.70.4 | TBD |
| DI05 | Arbeitsgerät Umschaltung Drehrichtung (Taster Lenker, SMR/SML) | 12 V dig. | Bl.70.5 | TBD |
| DI06 | Arbeitsgerät Ein/Aus (Taster Lenker rechts, Toggle) | 12 V dig. | Bl.70.6 | TBD |
| DI07 | Achsverstellung ausfahren (Taster Lenker links) | 12 V dig. | Bl.70.7 | TBD |
| DI08 | Achsverstellung einfahren (Taster Lenker links) | 12 V dig. | Bl.70.8 | TBD |
| DI09 | Zusatzhydraulik 1 Ab (Wippschalter Pult) | 12 V dig. | Bl.73.1 | TBD |
| DI10 | Zusatzhydraulik 1 Auf (Wippschalter Pult) | 12 V dig. | Bl.73.1 | TBD |
| DI11 | Zusatzhydraulik 3 Ab (Taster Lenker links) | 12 V dig. | Bl.73.3 | TBD |
| DI12 | Zusatzhydraulik 3 Auf (Taster Lenker links) | 12 V dig. | Bl.73.3 | TBD |
| DI13 | Vorwahl Fernbedienung ein (Wahlschalter 40S6) – **Phase 2 (Funk), Pin reservieren** | 12 V dig. | Bl.72.7 | TBD |
| DI14 | Drucktaster Rückwärtsfahrt (Lenker rechts) | 12 V dig. | Bl.72.8 | TBD |

## Analoge Eingänge

| Nr. | Funktion | Signal | Referenz | Danfoss-Pin |
|---|---|---|---|---|
| AI01 | Druckaufnehmer Fahrantrieb Rad rechts zurück | 0,5–4,5 V | Bl.71.4 | TBD |
| AI02 | Druckaufnehmer Fahrantrieb Rad rechts vor | 0,5–4,5 V | Bl.71.5 | TBD |
| AI03 | Druckaufnehmer Fahrantrieb Rad links vor | 0,5–4,5 V | Bl.71.6 | TBD |
| AI04 | Druckaufnehmer Fahrantrieb Rad links zurück | 0,5–4,5 V | Bl.72.2 | TBD |
| AI05 | Daumenrad Fahrantrieb vorwärts/rückwärts | 0–5 V | Bl.71.7 | TBD |
| AI06 | Drehgriff Lenkung links/rechts (Winkelgeber) | 0–5 V | Bl.71.8 | TBD |
| AI07 | Isttemperatur Hydrauliköl Fahrantrieb | 0,5–4,5 V | Bl.72.1 | TBD |
| AI08 | Isttemperatur Öltank | PT1000 | Bl.72.3 | TBD |
| AI09 | Druckaufnehmer Arbeitsgerät | 0,5–4,5 V | Bl.72.4 | TBD |
| AI10 | Isttemperatur Arbeitsgerät | 0,5–4,5 V | Bl.72.5 | TBD |
| AI11 | Poti max. Geschwindigkeit Fahrantriebe (vor 0–9 km/h, zurück 0–4,5 km/h) | 0–5 V | Bl.72.5 | TBD |
| AI12 | Poti Drehzahlregelung Benzinmotor | 0–5 V | Bl.72.6 | TBD |
| AI13 | Poti max. Geschwindigkeit Arbeitsgerät | 0–5 V | Bl.72.9 | TBD |

## Digitale Ausgänge (Schaltventile / Lasten)

| Nr. | Funktion | Signal | Referenz | Danfoss-Pin |
|---|---|---|---|---|
| DO01 | Achsverstellung ausfahren (Vorrang vor ZH) | 12 V | Bl.75.1 | TBD |
| DO02 | Achsverstellung einfahren (Vorrang vor ZH) | 12 V | Bl.75.2 | TBD |
| DO03 | Bremse Fahrantriebe (bestromt = gelüftet) | 12 V | Bl.75.3 | TBD |
| DO04 | Zusatzhydraulik 2 Auf | 12 V | Bl.75.4 | TBD |
| DO05 | Zusatzhydraulik 2 Ab | 12 V | Bl.75.4 | TBD |
| DO06 | Silomax Förderband Rechtslauf SMR (Stecker Pin 3) | 12 V | Bl.75.7 | TBD |
| DO07 | Silomax Förderband Linkslauf SML (Stecker Pin 4) | 12 V | Bl.75.8 | TBD |
| DO08 | Zusatzhydraulik 1 Auf | 12 V | Bl.77.1 | TBD |
| DO09 | Zusatzhydraulik 1 Ab | 12 V | Bl.77.1 | TBD |
| DO10 | Zusatzhydraulik 3 Auf | 12 V | Bl.77.5 | TBD |
| DO11 | Zusatzhydraulik 3 Ab | 12 V | Bl.77.5 | TBD |
| DO12 | Druckloser Umlauf (autom. bei ZH-Betätigung) | 12 V | Bl.77.3 | TBD |
| DO13 | Motor Startfreigabe Funk – **Phase 2 (Funk), Pin reservieren** | 12 V | Bl.77.4 | TBD |
| DO14 | Motorfehler MIL (Blinkcode, be-/entstromt in Intervallen) | 12 V | Bl.76.6 | TBD |
| DO15 | Fahrzeugbeleuchtung (ab Zündung EIN, ohne Totmann; direkt, ohne Relais) | 12 V, **min. 4 A** | Bl.11 | TBD |
| DO16 | Anbaugerätestecker Pin 5 (Reserve) | 12 V | Stecker | TBD |
| DO17 | Anbaugerätestecker Pin 6 (Reserve) | 12 V | Stecker | TBD |

## Proportional-/Analogausgänge

| Nr. | Funktion | Signal | Referenz | Danfoss-Pin |
|---|---|---|---|---|
| PWM01 | Pumpe Fahrantrieb Rad links vorwärts | PWM stromgeregelt | Bl.76.1 | TBD |
| PWM02 | Pumpe Fahrantrieb Rad links rückwärts | PWM stromgeregelt | Bl.76.2 | TBD |
| PWM03 | Pumpe Fahrantrieb Rad rechts vorwärts | PWM stromgeregelt | Bl.76.3 | TBD |
| PWM04 | Pumpe Fahrantrieb Rad rechts rückwärts | PWM stromgeregelt | Bl.76.4 | TBD |
| PWM05 | Pumpe Arbeitsgerät | PWM stromgeregelt | Bl.76.5 | TBD |
| AO01 | Drehzahl-Sollwert Motor (0 V = 1500 U/min, 5 V = 3600 U/min) | 0–5 V analog | Bl.76.7 | TBD |

> Start-/Endstrom und Reaktionszeit (Default 500 ms) je PWM-Kanal parametrierbar.
> Strombereich/Dither der Proportionalmagnete noch zu erheben (Datenblatt Pumpe).
> AO01: prüfen, ob der XL-Controller einen echten Analogausgang bietet, sonst
> PWM + Tiefpass oder DAC-Baustein.

## Nicht über den Controller geführt

| Funktion | Anbindung |
|---|---|
| Öldruckschalter Motor (masseschaltend) | direkt Display Pin 10 → Öldrucklampe |
| Kühlventilator | externes Steuergerät, nur 12-V-Versorgung |
| Zündschalter / Starterkreis / Lichtmaschine | hart verdrahtet (Bl.10), Stop-Kette über Funk |
| Anbaugerätestecker Pin 1 (Zündungsplus), PE | Verdrahtung |

## Sensorversorgung

- +5 V Sensorspeisung / 0 V Sensormasse für Potis, Druck-, Temperatur- und Winkelgeber.

## CAN-Schnittstellen (Detail in `30_can_architektur.md`)

| Bus | Funktion |
|---|---|
| CAN 1 | Display DM430 |
| CAN 2 | Motor Kohler EFI, **J1939**, bevorzugt direkt am Controller |
| CAN 3 | Funkfernbedienung IMET – Phase 2, vorsehen |
| Service | PLUS+1 Service Tool / „IBEX-Tester" |

## Pin-Budget

Phase 1 (ohne Funk): **13 DI + 13 AI + 16 DO + 5 PWM + 1 AO = 48 I/O** zzgl.
Sensorspeisung und 2 CAN. Für Phase 2 (Funk) kommen DI13, DO13 und ggf. ein
CAN-Port dazu → bei der Pinbelegung von Anfang an mit einplanen.
Damit ist die 24er-Klasse ausgeschlossen; benötigt wird die 50er-Klasse
(Reserve-Pins DO16/DO17 notfalls streichbar).
→ exakte Typnummer klären, siehe `90_offene_punkte.md`.
