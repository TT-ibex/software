# IBEX G3 – Funktionsübersicht

Quellen: Funktionsbeschreibung IBEX G3 mit Display (F. Bürkle, 20.12.2023),
E-Schema E2303.4, Hydraulikschaltplan 0430 HY01.

## 1. Fahrantrieb

- Zwei getrennte hydrostatische Kreisläufe (links/rechts), je eine elektroproportionale
  Axialkolben-Verstellpumpe auf einen Bosch MCR3 400 ccm Radialkolbenmotor.
- **Daumenrad** (Poti 0–5 V) regelt die Fahrgeschwindigkeit, bezogen auf die am
  Poti „max. Geschwindigkeit Fahrantriebe" voreingestellte Maximalgeschwindigkeit
  (vorwärts 0–9 km/h, rückwärts 0–4,5 km/h).
- **Drehgriff Lenkung** (Drehgeber 0–5 V): Mittelstellung = geradeaus. Ziel:
  konstante Bedienergeschwindigkeit auch bei Kurvenfahrt → inneres **und** äußeres
  Rad werden nach der **Lenkkurve** reduziert; ab einem bestimmten Lenkwinkel
  Gegenlauf der Räder (siehe `50_regelung_und_kompensation.md`).
- **Rückwärtsfahrt** über Drucktaster am rechten Handgriff: solange gedrückt →
  rückwärts; 2× hintereinander betätigt → vorwärts; Loslassen → Stillstand.
  Geschwindigkeit Rückwärtsfahrt = aktuell eingestellte, max. ½ der max.
  Vorwärtsgeschwindigkeit. Wiederanfahren vorwärts erst nach Daumenrad auf Null.
- Je Fahrkreis zwei Druckaufnehmer (vor/zurück, 0,5–4,5 V) → Druckkompensation,
  Druckspitzenüberwachung (250 bar/1 s), Lenkungs-Plausibilisierung.
- **Bremse** (Federspeicher, Ventil bestromt = gelüftet): aktiv bei nicht
  betätigtem Totmann und automatisch nach 3 s ohne Fahrfunktion; wird bei
  Betätigung des Daumenrads gelöst (Totmann vorausgesetzt).

## 2. Arbeitsgerät (Mähwerk / Anbaugerät)

- Eigene elektroproportionale Verstellpumpe.
- Freigabe über **Wippschalter Arbeitsgerät Ein/Aus** am Bedienpult; Start/Stop
  über **Drucktaster am rechten Handgriff** (Toggle). Display: Zapfwellensymbol
  durchgehend = ein, blinkend = per Taster ausgeschaltet, aus = Wippschalter aus.
- **Poti max. Geschwindigkeit Arbeitsgerät** (0–5 V) regelt die Pumpenstellung:
  Betriebsart 1 & 2: 0–30 l/min, Betriebsart 3: 0–max l/min (Endstrom je
  Betriebsart parametrierbar, inkl. Reaktionszeit).
- Druckaufnehmer Arbeitsgerät → Druckabschneidung, Druckspitzenüberwachung.
- Temperatursensor Arbeitsgerät (0,5–4,5 V).

## 3. Zusatzhydraulik (ZH 1–3)

- **ZH1**: Wippschalter Bedienpult (Auf/Ab).
- **ZH2**: Wippschalter Bedienpult (Auf/Ab).
- **ZH3**: zwei Drucktaster am linken Handgriff (Auf/Ab).
- Bei Betätigung einer ZH wird automatisch der **drucklose Umlauf** geschaltet.

## 4. Achsverstellung / Achsverschiebung

- Drucktaster am linken Handgriff: ausfahren / einfahren.
- Achsverschiebung hat **immer Vorrang** vor den Zusatzhydrauliken:
  ZH aktiv + Achsverschiebung angefordert → Achsverschiebung übernimmt,
  ZH wird verdrängt; Achsverschiebung aktiv → keine ZH möglich.

## 5. Motor (Kohler ECV936 E15, Benzin-EFI)

- **CAN J1939**, bevorzugt direkt am XL-Controller angeschlossen (Daten auch ohne
  verbautes Display auslesbar): Motordrehzahl, Motorfehler (1–3),
  Drosselklappenstellung, Temperaturen, weitere Daten prüfen.
- **Drehzahlregelung** über analogen Sollwert 0–5 V: 0 V = 1500 U/min,
  5 V = 3600 U/min. Sollwertquelle: Poti Motordrehzahl (0–5 V).
- Bei nicht betätigtem Totmann → Motor auf **Standgas**.
- **Öldruckschalter** (masseschaltend) direkt ins Display (Pin 10) → Öldrucklampe.
- **MIL/Motorfehler**: Pin wird in Zeitintervallen be-/entstromt → Blinkcodes
  (falls Fehler nicht über CAN auslesbar).
- Startfreigabe (Phase 2, Funk): Start nur möglich, wenn keine Motordrehzahl
  anliegt und alle Potis + Schalter „Arbeitsgerät Ein/Aus" der Funkfernbedienung
  auf Null stehen.

## 6. Fahrzeugbeleuchtung

- Ein/Aus über **Button am Display**; muss ab Zündung EIN funktionieren, auch
  ohne betätigten Totmann.
- Ausgang direkt vom Steuergerät (min. **4 A**), idealerweise ohne Relais.

## 7. Anbaugeräte-Schnittstelle: 7-polige Flanschdose

| Pin | Funktion |
|---|---|
| 1 | Zündungsplus |
| 2 | Licht Ein/Aus (Lichtbutton Display) |
| 3 | Silomax Rechtslauf **SMR** (digitaler Controller-Ausgang) |
| 4 | Silomax Linkslauf **SML** (digitaler Controller-Ausgang) |
| 5 | Reserve (digitaler Controller-Ausgang vorsehen) |
| 6 | Reserve (digitaler Controller-Ausgang vorsehen) |
| PE | Fahrzeugmasse |

### SMR/SML-Logik (abhängig von Betriebsart)

Bedienung über Drucktaster „Arbeitsgerät Umschaltung Drehrichtung" (rechter Handgriff):

- **Betriebsart 1 (Ein/Aus-Funktion):** Taster toggelt Pin 3 ein/aus.
- **Betriebsart 2 & 3 (Silomax-Funktion):** Tastenfolge zyklisch:
  Pin 3 ein → Pin 3 aus → Pin 4 ein → Pin 4 aus → wieder Pin 3 ein → …
- **Betriebsart X:** Auswahl Ein/Aus- oder Silomax-Funktion über IBEX-Tester.

## 8. Betriebsarten

- Betriebsarten (1, 2, 3, X) definieren Arbeitsgeräte-Verhalten (SMR/SML-Funktion,
  Endstrom/Mengenbereich Arbeitsgerätepumpe, Druckgrenzen, Reaktionszeiten).
- Parametrierung je Betriebsart über **IBEX-Tester** (Startstrom, Endstrom,
  Reaktionszeit, Name der Betriebsart).
- Funkfernbedienung (Phase 2): **Normalbetrieb** und
  **Schneefräsen-/Stockfräsenbetrieb**, Umschaltung über Tastenkombination
  am Sender (S10+S11 halten, S12 ziehen).

## 9. Bedienung / HMI

- **Bedienpult**: Totmannschalter, Wippschalter Arbeitsgerät, ZH1, ZH2,
  Potis (max. Geschwindigkeit Fahrantrieb, Arbeitsgerät, Motordrehzahl),
  Wahlschalter Handbetrieb/Funkbetrieb.
- **Handgriffe**: Daumenrad, Drehgriff Lenkung, Rückwärtsfahrt-Taster,
  Arbeitsgerät Ein/Aus + Drehrichtung (rechts), ZH3 + Achsverstellung (links).
- **Funkfernbedienung IMET** (**Phase 2** – vorerst nicht umgesetzt; Wahlschalter,
  Startfreigabe-Ausgang und CAN-Anbindung werden in der Architektur vorgesehen):
  2 Joysticks (J1: Achse vor/zurück + ZH1; J2: Fahren + Lenken), Potis
  (Fahrgeschwindigkeit, Arbeitsgerät, Motordrehzahl), STOP-Pilztaster,
  Arbeitsgerät Vorwahl/Start/Drehrichtung, ZH2/ZH3, Achsverschub,
  Motor-Fernstart, Verbinden-Taste.
- **Display DM430** (festgelegt): Funktionen wie IBEX G4; Fehlerseite mit
  Pfeiltasten umschaltbar; Lichtbutton; Zapfwellensymbol; Servicemodus (Drücke,
  Temperaturen, Poti-Ausgabewerte, Drosselklappe); Betriebsstunden; Fehlercodes.
  Die in der Funktionsbeschreibung (DM700) genannte **Kamerafunktion entfällt**
  (DM430 ohne Videoeingang).

## 10. Sicherheits-/Schutzfunktionen (Detail: `60_fehlerliste.md`)

- **Totmannschalter**: nicht betätigt → Fahrantriebe, Arbeitsgerät, ZH aus,
  Motor auf Standgas, Bremse aktiv. Nach Loslassen unter Last: Funktionen bleiben
  aus, bis quittiert (Wippschalter auf Null und wieder Ein, Daumenrad auf Null).
- Druckspitzenüberwachung 250 bar/1 s je Kreis, Abschaltgrenze 270 bar.
- Temperaturüberwachung 90 °C Warnung / 100 °C Abschaltung Arbeitsgerät /
  Wiederfreigabe bei 85 °C.
- Motoröldruck- und Hydrauliköldruck-Überwachung (< 3 bar) bei Drehzahl > 1000 U/min.
- Geber-Plausibilisierung: Daumenrad, Winkelgeber (Drehgriff), Drucksensoren –
  bei ungültigem Signal keine Ausgabe an die Fahrpumpen.
- Lenken nur bei plausiblem Druckwert des jeweiligen Rades (E0010–E0013).
- Serviceintervalle 50 h / 200 h (E0020).
- Funkbetrieb (Phase 2): Motorstartknopf softwareseitig verriegelt, wenn Motor läuft.

## 11. Nebenfunktionen

- Kühlventilator: externes Steuergerät, nur 12-V-Versorgung.
- Schnittstelle **IBEX-Tester** & Programmierung (Bestand lt. Fa. Hainzl) –
  bei Danfoss: PLUS+1 Service Tool / Servicemodus Display.
- Telemetrie (Bestand: TT Connect WAVE): Motordrehzahl, Hydraulikdrücke,
  Temperaturen, Poti-Ausgabewerte, Motordaten – Ersatzlösung für G3 offen.
