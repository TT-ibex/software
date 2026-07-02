# IBEX G3 – Regelung, Kompensation, Lenkkurve

Quelle: Funktionsbeschreibung IBEX G3 (20.12.2023). Alle Faktoren/Ströme sind
Parameter, einstellbar über den IBEX-Tester (bei Danfoss: Service Tool /
Servicemodus Display).

## 1. Signalkette Fahrpumpen (PWM01–PWM04)

```
Daumenrad (0–100 %)
  └─ Fenster/Bereichsverschiebung nach oben (z. B. 200 mV) –
     Maschine fährt nicht sofort los, wenn das Daumenrad von Null bewegt wird
        ↓
Steuergerät
  ├─ Begrenzung durch Poti „max. Geschwindigkeit Fahrantriebe"
  │  (Daumenrad wirkt relativ auf den voreingestellten Bereich)
  ├─ Lenkkurve (Drehgriff) → Sollwert je Seite links/rechts
  ├─ Temperaturkompensation (±, abhängig ob unter/über 50 °C)
  ├─ Druckkompensation (+)
  └─ Parameter: Reaktionszeit (Default 500 ms), Startstrom, Endstrom
        ↓
Ausgabewert in mA (0–100 %), lineare Kennlinie zwischen Start- und Endstrom
```

Gleiche Kette (ohne Lenkkurve) für die Arbeitsgerätepumpe (PWM05), Sollwert vom
Poti „max. Geschwindigkeit Arbeitsgerät"; Endstrom je Betriebsart reduziert
(Betriebsart 1&2: 0–30 l/min, Betriebsart 3: 0–max l/min).

## 2. Druckkompensation

Ziel: Drehzahl der Fahrantriebe bleibt bei jedem Lastdruck möglichst konstant.
Das Ergebnis wird zum Sollwert **addiert**.

```
Druckkompensation = (Endstrom − Startstrom)
   · ( (Sollstrom − Startstrom) · Faktor_Druckk_Geschw / 100000
       + P_Sensor · Faktor_Druckk_Start / 10000 )³
```

| Größe | Bedeutung |
|---|---|
| Endstrom / Startstrom | Ströme der Axialkolbenpumpe (IBEX-Tester) |
| Sollstrom | Vorgabe über Daumenrad |
| Faktor_Druckk_Geschw | Faktor Geschwindigkeit (IBEX-Tester) |
| Faktor_Druckk_Start | Faktor Startstrom (IBEX-Tester) |
| P_Sensor | Druckwert vom Drucksensor des jeweiligen Rades |

## 3. Temperaturkompensation

Referenzpunkt 50 °C (dort ist der Startstrom eingestellt). Unter 50 °C wird das
Ergebnis vom Sollwert **subtrahiert**, über 50 °C **addiert**.
Temperaturquelle: Sensor Fahrantrieb bzw. Arbeitsgerät.

```
T < 50 °C:
Temperaturkompensation_k50 = Startstrom − ( Faktor_T_kleiner_50 / 5 · −(50 − T_Sensor) + Startstrom )

T > 50 °C:
Temperaturkompensation_g50 = ( Faktor_T_größer_50 / 5 · (T_Sensor − 50) + Startstrom ) − Startstrom
```

## 4. Lenkkurve

- Mittelstellung Drehgriff = geradeaus.
- Bei Kurvenfahrt wird **nicht nur das kurveninnere, sondern je nach Radius auch
  das kurvenäußere Rad reduziert**, damit die Geschwindigkeit des Bedieners
  konstant bleibt (der Bediener läuft neben der Maschine).
- Ab einem bestimmten Drehgriffwinkel gehen die Antriebe in **Gegenlauf**
  (ein Rad vorwärts, eines rückwärts → Drehen auf der Stelle).
- Mathematische Basis: Radien um den Momentanpol, Bediener-Radius über
  Pythagoras (Holmlänge/Spurbreite) – vollständig dokumentiert in
  **`51_lenkkurve.md`** (Quelle: Excel „Berechnung Lenkkurve 5").

## 5. Rückwärtsfahrt-Logik

1. Taster gedrückt halten → Maschine fährt rückwärts
   (Geschwindigkeit = aktuelle Daumenrad-Einstellung, max. ½ von max. vorwärts).
2. Taster 2× hintereinander → Maschine fährt vorwärts
   (übernimmt die eingestellte Rückwärtsgeschwindigkeit).
3. Taster losgelassen → Maschine bleibt stehen.
4. Wieder vorwärtsfahren erst, nachdem das Daumenrad einmal auf Null geschoben wurde.

## 6. Bremsenlogik

- Bremse aktiv (Ventil unbestromt): Totmann nicht betätigt **oder** 3 s lang
  keine Fahrfunktion.
- Bremse gelöst (Ventil bestromt): Daumenrad betätigt und Totmann gedrückt.

## 7. Parameterliste (über IBEX-Tester / Service einstellbar)

| Parameter | Gilt für |
|---|---|
| Startstrom, Endstrom, Reaktionszeit (Default 500 ms) | jede Pumpe, je Betriebsart |
| Fenster/Bereichsverschiebung Daumenrad (z. B. 200 mV) | Fahrantrieb |
| Faktor_Druckk_Geschw, Faktor_Druckk_Start | Druckkompensation |
| Faktor_T_kleiner_50, Faktor_T_größer_50 | Temperaturkompensation |
| Druckgrenze Druckspitze (Default 250 bar, je Betriebsart beim Arbeitsgerät) | Überwachung |
| Betriebsart: Name, Endstrom, SMR/SML-Funktionswahl | Betriebsarten |
| Serviceintervalle (50 h, 200 h) | Wartung |
