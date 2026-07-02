# IBEX G3 – Software-Architektur (PLUS+1)

Zwei PLUS+1-GUIDE-Projekte:

1. **Hauptcontroller (XL)** – Maschinenlogik
2. **Display DM430** – Anzeige/Bedienung, Servicemodus

## Modulstruktur Hauptcontroller

```
Application
├── InputHandling      Entprellen, Skalierung, Geber-Plausibilisierung
│                      (0,5–4,5-V-Bereichsüberwachung → E0010–E0015)
├── SafetyManager      Totmann, Quittierlogik, Betriebsartenwahl Pult/Funk,
│                      Funkabriss, Startverriegelung, Bremsenlogik,
│                      Fehlerverwaltung E0001–E0020
├── EngineInterface    Kohler J1939-Empfang (Drehzahl, Fehler, Drosselklappe,
│                      Temperaturen), Drehzahl-Sollwert AO01 (1500–3600 U/min),
│                      Standgas-Anforderung, MIL-Blinkcode, Startfreigabe Funk,
│                      Betriebsstundenzähler
├── DriveControl       Fahrantrieb links/rechts: Daumenrad + Lenkkurve,
│                      Max-Speed-Poti, Rückwärtsfahrt-Automat, Daumenrad-Fenster,
│                      Temperatur-/Druckkompensation, Stromregelung PWM01–PWM04,
│                      Druckspitzen- und Plausibilitätsüberwachung
├── ImplementControl   Arbeitsgerät: Wippschalter-Freigabe + Taster-Toggle,
│                      Zapfwellensymbol-Status, Poti-Sollwert, Endstrom je
│                      Betriebsart, Druckabschneidung, Stromregelung PWM05
├── AttachmentSocket   7-poliger Anbaugerätestecker: SMR/SML-Ablauflogik je
│                      Betriebsart, Reserve-Ausgänge Pin 5/6
├── AuxFunctions       ZH1/ZH2/ZH3 (Auf/Ab), druckloser Umlauf (autom.),
│                      Achsverstellung mit Vorrang vor ZH
├── LightControl       Fahrzeugbeleuchtung über Display-Button (DO15, 4 A),
│                      aktiv ab Zündung EIN, unabhängig vom Totmann
├── ThermalMonitor     Öltemperaturen (90/100/85 °C-Logik), Öldrücke (E0017/E0018)
├── OperatingModes     Betriebsarten 1/2/3/X: Parametersätze (Endstrom,
│                      Druckgrenzen, SMR/SML-Funktion, Name)
├── RemoteControl      Phase 2 (Stub): IMET-Funk – Joysticks, Potis, Tasten,
│                      Normal-/Schneefräsenbetrieb, Timeout, Motor-Fernstart
├── DisplayComms       CAN-Telegramme von/zum Display
└── ParameterManager   EEPROM-Parameter (siehe 50_regelung_und_kompensation.md),
                       Defaults, Servicezugang („IBEX-Tester"-Ersatz)
```

## Zentrale Abläufe

### Totmann-Logik (führend, sicherheitsrelevant)

Totmann **nicht** betätigt:
- Ausgänge Fahrantriebe, Arbeitsgerät Ein/Aus und Zusatzhydrauliken weggeschaltet.
- Verbrennungsmotor auf **Standgas**.
- **Bremse aktiv**.

Totmann betätigt:
- Bremse bleibt aktiv, bis das Daumenrad betätigt wird (dann lösen).
- Bremse fällt automatisch wieder ein, wenn 3 s keine Fahrfunktion betätigt wurde.

Totmann **losgelassen während Funktionen aktiv** (Fahren/Arbeitsgerät/ZH):
- Alle Funktionen stoppen sofort – auch wenn Wippschalter noch EIN steht oder
  das Daumenrad auf Maximum steht.
- Nach erneutem Drücken des Totmanns bleiben die Funktionen **aus**, bis quittiert:
  Wippschalter Arbeitsgerät auf Null und wieder Ein; Daumenrad auf Null (E0019).

### Betriebszustand Maschine

```
INIT → STANDBY → BEREIT → FAHREN/ARBEITEN → STOP/FEHLER
```

- **INIT**: Selbsttest, Parameter laden, Ausgänge aus, Bremse zu.
- **STANDBY**: keine Freigabe (Totmann offen), Licht bedienbar, Anzeige aktiv.
- **BEREIT**: Totmann gedrückt, Geber in Neutral/plausibel.
- **FAHREN/ARBEITEN**: Sollwerte aktiv, Überwachungen laufen.
- **STOP/FEHLER**: Reaktion gemäß Fehlerklasse (`60_fehlerliste.md`),
  Quittierung über Totmann/Wippschalter/Daumenrad-Null.

### Betriebsartenwahl Pult/Funk (Funk = Phase 2)

In Phase 1 ist nur Pultbetrieb aktiv; die Umschaltlogik wird als Schnittstelle
bereits angelegt (Quellenauswahl der Sollwerte), damit Funk später ohne Umbau
ergänzt werden kann:

- Wahlschalter „Vorwahl Fernbedienung ein" (DI13): bestromt = Funkbetrieb,
  **alle** Funktionen nur noch über Funk.
- Im Funkbetrieb: Motorstartknopf softwareseitig verriegelt, sobald der Motor
  läuft. Start nur, wenn keine Motordrehzahl anliegt und alle Potis + Schalter
  Arbeitsgerät der Funke auf Null stehen (→ DO13 Startfreigabe).
- Funkabriss/Timeout: Neutral, Arbeitsgerät aus, Bremse zu, Fehler anzeigen.

### Arbeitsgerät-Toggle (Lenker-Taster, DI06)

Voraussetzung: Wippschalter Arbeitsgerät EIN (DI02).

| Aktion | Zustand | Display |
|---|---|---|
| Taster 1× | Arbeitsgerät EIN | Zapfwellensymbol durchgehend |
| Taster erneut | Arbeitsgerät AUS | Zapfwellensymbol blinkt |
| Wippschalter AUS | Arbeitsgerät AUS, Taster ohne Funktion | Symbol aus |

### Achsverstellung / Zusatzhydraulik (Vorrang)

- Achsverschiebung aktiv → keine ZH möglich.
- ZH aktiv + Achsverschiebung angefordert → Achsverschiebung übernimmt.
- Jede ZH-Betätigung schaltet zusätzlich den drucklosen Umlauf (DO12).

### Rückwärtsfahrt

Siehe `50_regelung_und_kompensation.md` (Halten = rückwärts, 2× = vorwärts,
Loslassen = Stopp, Wiederanfahren nur nach Daumenrad-Null).

## Fehlerklassen

| Klasse | Beispiel | Reaktion |
|---|---|---|
| Hinweis | E0001/E0003 (90 °C), E0020 Service | Anzeige |
| Fehler | E0002/E0004 (100 °C), E0005–E0009, E0016–E0018 | Arbeitsgerät abschalten/verriegeln, Anzeige, Quittierung nötig |
| Kritisch | Totmann-Verlust (E0019), Geber ungültig (E0014/E0015), Funkabriss | keine Ausgabe an Fahrpumpen, Bremse, Quittierung nötig |

## Hinweis Sicherheit

Totmann-, Stop- und Bremsfunktionen sind sicherheitsrelevant (EN ISO 25119 /
Maschinenrichtlinie). Die hart verdrahtete Stop-Kette (STOP-Pilz der Funke in
den Zündkreis) beim G3 **beibehalten** – Software-Stop zusätzlich, nicht ersetzend.
