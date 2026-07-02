# IBEX G3 – I/O-Liste

Abgeleitet aus E-Schema **E2303.4, Blatt 60** (Übersicht TT Control / Hydac TTC60).
Die Spalte „Danfoss-Pin" wird nach Festlegung des exakten Controller-Typs belegt.

Signalpegel Bestand: Versorgung 12 VDC, Sensorik ratiometrisch 0,5–4,5 V bzw. 0–5 V,
Sensorspeisung +5 V vom Steuergerät.

## Digitale Eingänge

| Nr. | Funktion | Signal | TTC60 | Danfoss-Pin |
|---|---|---|---|---|
| DI01 | Totmanntaste gedrückt | 12 V dig. | I00 | TBD |
| DI02 | Arbeitsgerät Ein/Aus (Bedienpult) | 12 V dig. | I10 | TBD |
| DI03 | Zusatzhydraulik 2 Ab | 12 V dig. | I20 | TBD |
| DI04 | Zusatzhydraulik 2 Auf | 12 V dig. | I30 | TBD |
| DI05 | Arbeitsgerät Umschaltung Drehrichtung (Lenker) | 12 V dig. | I40 | TBD |
| DI06 | Arbeitsgerät Ein/Aus (Lenker) | 12 V dig. | I50 | TBD |
| DI07 | Achsverstellung ausfahren | 12 V dig. | I60 | TBD |
| DI08 | Achsverstellung einfahren | 12 V dig. | I70 | TBD |
| DI09 | Motorstörung | 12 V dig. | I130 | TBD |
| DI10 | Zusatzhydraulik 1 Ab | 12 V dig. | I140 | TBD |
| DI11 | Zusatzhydraulik 1 Auf | 12 V dig. | I150 | TBD |
| DI12 | Vorwahl Fernbedienung ein | 12 V dig. | I180 | TBD |
| DI13 | Drucktaster Rückwärtsfahrt | 12 V dig. | I190 | TBD |

## Analoge Eingänge

| Nr. | Funktion | Signal | TTC60 | Danfoss-Pin |
|---|---|---|---|---|
| AI01 | Druckaufnehmer Fahrantrieb Rad rechts zurück | 0,5–4,5 V | IR00 | TBD |
| AI02 | Druckaufnehmer Fahrantrieb Rad rechts vor | 0,5–4,5 V | IR10 | TBD |
| AI03 | Druckaufnehmer Fahrantrieb Rad links vor | 0,5–4,5 V | IR20 | TBD |
| AI04 | Daumenrad Fahrantrieb vorwärts/rückwärts | 0–5 V | IR30 | TBD |
| AI05 | Drehgriff Lenkung links/rechts | 0–5 V | IR40 | TBD |
| AI06 | Isttemperatur Hydrauliköl | 0,5–4,5 V | IR50 | TBD |
| AI07 | Druckaufnehmer Fahrantrieb Rad links zurück | 0,5–4,5 V | IR60 | TBD |
| AI08 | Isttemperatur Öltank | PT1000 | IR70 | TBD |
| AI09 | max. Geschwindigkeit Fahrantriebe (Poti) | 0–5 V | IR80 | TBD |
| AI10 | Druckaufnehmer Arbeitsgerät | 0,5–4,5 V | IR90 | TBD |
| AI11 | max. Geschwindigkeit Arbeitsgerät (Poti) | 0–5 V | R150 | TBD |

## Digitale Ausgänge (Schaltventile / Relais)

| Nr. | Funktion | Signal | TTC60 | Danfoss-Pin |
|---|---|---|---|---|
| DO01 | Achsverstellung ausfahren | 12 V | Q00 | TBD |
| DO02 | Achsverstellung einfahren | 12 V | Q10 | TBD |
| DO03 | Bremse Fahrantriebe (lüften) | 12 V | Q20 | TBD |
| DO04 | Zusatzhydraulik 2 Auf | 12 V | Q30 | TBD |
| DO05 | Zusatzhydraulik 2 Ab | 12 V | Q40 | TBD |
| DO06 | Silomax Förderband Rechtslauf (Option) | 12 V | Q60 | TBD |
| DO07 | Silomax Förderband Linkslauf (Option) | 12 V | Q70 | TBD |
| DO08 | Zusatzhydraulik 1 Auf | 12 V | Q80 | TBD |
| DO09 | Zusatzhydraulik 1 Ab | 12 V | Q90 | TBD |
| DO10 | Zusatzhydraulik druckloser Umlauf | 12 V | Q100 | TBD |
| DO11 | Motor Startfreigabe Funk | 12 V | Q110 | TBD |

## PWM-/Proportionalausgänge

| Nr. | Funktion | Signal | TTC60 | Danfoss-Pin |
|---|---|---|---|---|
| PWM01 | Pumpe Fahrantrieb Rad links vorwärts | PWM prop. | PWM00 | TBD |
| PWM02 | Pumpe Fahrantrieb Rad links rückwärts | PWM prop. | PWM10 | TBD |
| PWM03 | Pumpe Fahrantrieb Rad rechts vorwärts | PWM prop. | PWM20 | TBD |
| PWM04 | Pumpe Fahrantrieb Rad rechts rückwärts | PWM prop. | PWM30 | TBD |
| PWM05 | Pumpe Arbeitsgerät | PWM prop. | PWM40 | TBD |

> Strombereich/Dither der Pumpen-Proportionalmagnete noch zu erheben
> (Datenblatt Pumpe) – Ansteuerung als geregelter Strom (closed-loop current).

## Sensorversorgung

| Funktion | TTC60 |
|---|---|
| +5 V Sensorspeisung (+5V0 / +5V1) | Analog Power Supply |
| 0 V Sensormasse (0V0 / 0V1) | Analog Power Supply |

## CAN-Schnittstellen (Detail in `30_can_architektur.md`)

| Bus | Funktion Bestand |
|---|---|
| CAN 0 | CANopen, Programmierung/Diagnose |
| CAN 1 | CANopen, HMI/Display |
| CAN Motor (CANM) | Kohler EFI-Motorsteuergerät |

## Fest verdrahtete Funktionen (nicht über Steuergerät)

- Zündschalter, Starterkreis, Lichtmaschine (Bl. 10) – Start/Stop-Kette mit
  „Stop über Funk" hart verdrahtet (Relais 40K7/10K5).
- Beleuchtung über Relais 66K8 (Bl. 11).
- Kühlventilator (Bl. 12).

## Pin-Budget-Hinweis

Summe Bestand: 13 DI + 11 AI + 11 DO + 5 PWM ≈ **40 I/O** zzgl. Sensorspeisung
und min. 2× CAN. Ein „kleiner" XL-Controller (24er-Klasse) reicht dafür **nicht** –
entweder 50er-Klasse wählen oder Funktionen reduzieren/auf CAN verlagern
(z. B. Funkempfänger mit CAN-Schnittstelle, Silomax entfallen lassen).
→ siehe `90_offene_punkte.md`.
