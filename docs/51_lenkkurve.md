# IBEX G3 – Lenkkurve

Quelle: Excel **„Berechnung Lenkkurve 5"** (13.12.2023, Kopie in
[`quellen/2023_12_13_Berechnung_Lenkkurve_5.xlsx`](quellen/2023_12_13_Berechnung_Lenkkurve_5.xlsx)).
Grundregel: **Die Schrittgeschwindigkeit des Bedieners (am Holmgriff) bleibt
konstant** – auch in der Kurve. Über einen Faktor kann der Bediener die
Kurvengeschwindigkeit zusätzlich verändern.

## 1. Geometrie / Begriffe

```
                Momentanpol ────────────┐
                                        │ WR_Innen
        ┌────────[Innenrad]─────────────┤
   SP   │                               │ WR_Mitte = WR_Außen − SP/2
        └────────[Außenrad]─────────────┤
                                        │ WR_Außen
             Holm (HL) ↘
                        [Bediener] ← läuft am Handgriff mit
```

| Größe | Kürzel | Bereich | aktueller Wert |
|---|---|---|---|
| Spurbreite | SP | 600–2500 mm | **1800 mm** |
| Holmlänge (Wendepunkt → Handgriff) | HL | 100–3000 mm | **1200 mm** |
| Rad-Laufflächendurchmesser | Rad LFØ | 200–1300 mm | **560 mm** |
| Sollwert Daumenrad | – | 500–4500 mV | 0–9 km/h |
| Sollwert Drehgriff | – | 400–2500–4600 mV | 0 % – 50 % (Mitte) – 100 % |
| Faktor Kurvengeschwindigkeit | – | 50–150 % | Bediener-Einstellung |
| max. Kurvenradius | – | mm | wird gefahren, sobald der Drehgriff das Nullfenster verlässt |

## 2. Formeln (Hauptformel: Pythagoras, „oranges Dreieck")

Alle Radien beziehen sich auf den Momentanpol:

```
WR_Innen    = WR_Außen − SP
WR_Mitte    = WR_Außen − SP/2
WR_Bediener = √( HL² + WR_Mitte² )
```

Geschwindigkeiten bei Bediener-Sollgeschwindigkeit `v_B` (Daumenrad):

```
v_Außenrad = v_B · WR_Außen / WR_Bediener
v_Innenrad = v_B · WR_Innen / WR_Bediener
```

- `WR_Außen < SP` → `WR_Innen < 0` → **Gegenlauf** des Innenrads
  (Momentanpol liegt zwischen den Rädern).
- Bei `WR_Außen = SP` (= 1800 mm) steht das Innenrad
  (WR_Innen = 0, WR_Bediener = 1500 mm, Außenrad +20 %).
- Für große Radien gehen beide Faktoren gegen 1 (Geradeausfahrt).
- In der Excel als prozentuale Änderung geführt:
  `Änderung_% = (WR_Rad / WR_Bediener) · 100 − 100`.

## 3. Drehgriff → Kurvenradius (Kennlinie)

Der Drehgriff (0–100 % je Richtung ab Nullfenster Mitte) wird über eine
**Stützstellentabelle mit linearer Interpolation** (Stützstellen alle 20 %)
auf den Außenradius WR_Außen abgebildet. Die Excel enthält drei Varianten
(Radius in mm):

| Drehgriff | Variante A | Variante B | Variante C |
|---|---|---|---|
| 0 % (ab Nullfenster) | 18 000 | 13 000 | 18 000 |
| 20 % | 14 000 | 7 500 | 13 000 |
| 40 % | 4 000 | 2 600 | 8 000 |
| 60 % | 1 600 | 1 500 | 4 000 |
| 80 % | 1 000 | 1 150 | 1 600 |
| 100 % | 300 | 800 | 300 |

> Welche Variante (bzw. finale Abstimmwerte) im G3 gilt, wird bei der
> Inbetriebnahme festgelegt → Tabelle als **Parametersatz** (6 Stützstellen)
> ausführen, über Servicemodus änderbar.

## 4. Umsetzung im Steuergerät

1. Drehgriff einlesen (AI06), Nullfenster um Mitte (2500 mV) anwenden,
   Richtung (links/rechts) und Auslenkung 0–100 % bestimmen.
2. WR_Außen aus Stützstellentabelle interpolieren
   (bei Verlassen des Nullfensters startet die Kennlinie beim Parameter
   „max. Kurvenradius").
3. WR_Innen, WR_Mitte, WR_Bediener nach Formeln oben.
4. v_B aus Daumenrad × Poti max. Geschwindigkeit × Faktor Kurvengeschwindigkeit
   (50–150 %).
5. Radgeschwindigkeiten berechnen; kurvenäußeres Rad = schnelleres, Zuordnung
   links/rechts nach Lenkrichtung; negative Werte → Gegenlauf (PWM-Kanal der
   Gegenrichtung ansteuern).
6. Danach Temperatur-/Druckkompensation und Stromkennlinie je Kanal
   (siehe `50_regelung_und_kompensation.md`).

Plausibilisierung: Referenzfall SP = 1800, HL = 1200, WR_Außen = 1800
→ WR_Bediener = 1500, Außenrad-Faktor 1,20, Innenrad 0 (Excel Zeile 3 ✓).
