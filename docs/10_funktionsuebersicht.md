# IBEX G3 – Funktionsübersicht

Quelle: E-Schema E2303.4 (TTC60-Bestandssteuerung G2-V) und Hydraulikschaltplan 0430 HY01 (G3).

## 1. Fahrantrieb

- Zwei getrennte hydrostatische Kreisläufe (links/rechts), je eine elektroproportionale
  Axialkolben-Verstellpumpe auf einen Bosch MCR3 400 ccm Radialkolbenmotor.
- Lenkung durch Differenzansteuerung links/rechts (Drehgriff am Lenker, 0–5 V).
- Fahrbefehl über Daumenrad vorwärts/rückwärts (0–5 V) am Lenker.
- Maximalgeschwindigkeit Fahrantrieb über Potentiometer einstellbar (0–5 V).
- Drucktaster Rückwärtsfahrt.
- Je Fahrkreis zwei Druckaufnehmer (vor/zurück, 0,5–4,5 V) → Lastüberwachung,
  Antriebsregelung (z. B. Anti-Stall / Traktionslogik).
- Federspeicherbremse, hydraulisch gelüftet (Schaltausgang „Bremse Fahrantriebe").

## 2. Arbeitshydraulik (Mähwerk / Anbaugerät)

- Eigene elektroproportionale Verstellpumpe (geschlossener Kreis).
- Arbeitsgerät Ein/Aus am Bedienpult **und** am Lenker.
- Umschaltung Drehrichtung Arbeitsgerät (Lenker).
- Maximaldrehzahl Arbeitsgerät über Potentiometer (0–5 V).
- Druckaufnehmer Arbeitsgerät (0,5–4,5 V) → Überlasterkennung.

## 3. Zusatzhydraulik

- Zusatzhydraulik 1: Auf/Ab (Taster + Schaltventile).
- Zusatzhydraulik 2: Auf/Ab (Taster + Schaltventile).
- Druckloser Umlauf Zusatzhydraulik (Schaltventil).

## 4. Achsverstellung / Achsverschiebung

- Hydraulikzylinder über Schaltventile: ausfahren / einfahren (Taster am Bedienpult).

## 5. Motor (Kohler ECV936 E15, Benzin-EFI)

- Start/Stop über Zündschalter und Funk (Startfreigabe-Relais durch Steuerung).
- Signale Bestand: Zündung ein, Starter ein, Drehzahl, Öldruck, MIL, Motorstörung,
  Motor-CAN (CANM_H/CANM_L – EFI-Steuergerät).
- Betriebsstundenzähler, Lichtmaschine 360 W/30 A.

## 6. Bedienung / HMI

- **Bedienpult Lenker**: Totmanntaste, Arbeitsgerät Ein/Aus, Zusatzhydraulik-Taster,
  Achsverstellung, Vorwahl Pult/Fernbedienung, Potentiometer.
- **Totmanntaster Lenker rechts** (separater Kontakt).
- **Funkfernbedienung WAVE**: Vorwahl Fernbedienung, Stop über Funk,
  Motor-Startfreigabe Funk, Totmann über Funk.
- **Display DM430**: Anzeige Betriebsdaten (Öltemperatur, Drücke, Drehzahl,
  Betriebsstunden, Störungen), Einstellungen/Parameter.

## 7. Überwachung / Sensorik

- Isttemperatur Hydrauliköl (0,5–4,5 V) und Öltank (PT1000).
- Öldruck Motor, Drehzahl Motor.
- Kühlventilator (Silomax) – im Bestand fest verdrahtet über Relais.

## 8. Nebenfunktionen (Bestand, teilweise fest verdrahtet)

- Beleuchtung: Fahrzeugbeleuchtung, Fußraumbeleuchtung, LED-Armaturenbeleuchtung
  (über Relais 66K8, nicht über SPS-Logik).
- Option Silomax-Förderband: Rechtslauf/Linkslauf (2 Schaltventile).

## 9. Sicherheitsfunktionen

- **Totmann-Logik**: Fahr- und Arbeitsfreigabe nur bei betätigtem Totmanntaster
  (Pult, Lenker rechts bzw. Funk – abhängig von Vorwahl).
- **Stop über Funk** (Motorabschaltung, im Bestand hart verdrahtet in Start/Stop-Kreis).
- Anlaufsperre: kein Start bei aktivem Fahr-/Arbeitsbefehl (neutrale Stellung).
- Verhalten bei Funkabriss: alle Antriebe → Neutral, Bremse schließen.
- Bremse fällt stromlos ein (federkraftbetätigt).
