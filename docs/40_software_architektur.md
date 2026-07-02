# IBEX G3 – Software-Architektur (PLUS+1)

Zwei PLUS+1-GUIDE-Projekte:

1. **Hauptcontroller (XL)** – Maschinenlogik
2. **DM430** – Anzeige/Bedienung

## Modulstruktur Hauptcontroller

```
Application
├── InputHandling      Entprellen, Skalierung, Sensor-Plausibilisierung
│                      (Bereichsüberwachung 0,5–4,5 V → Drahtbruch/Kurzschluss)
├── SafetyManager      Totmann, Betriebsartenwahl Pult/Funk, Funkabriss,
│                      Anlaufsperren, globale Freigaben, Bremsenlogik
├── EngineInterface    Kohler EFI: CAN-Empfang, Startfreigabe, Störungen,
│                      Betriebsstundenzähler
├── DriveControl       Fahrantrieb links/rechts: Sollwertbildung aus Daumenrad
│                      + Lenkung, Rampen, Max-Speed-Begrenzung, Rückwärts-
│                      freigabe, Drucküberwachung, Stromregelung PWM01–PWM04
├── ImplementControl   Arbeitsgerät: Ein/Aus, Drehrichtung, Hochlauframpe,
│                      Max-Begrenzung (Poti), Überlast über Druckaufnehmer,
│                      Stromregelung PWM05
├── AuxFunctions       Zusatzhydraulik 1/2 (Auf/Ab), druckloser Umlauf,
│                      Achsverstellung, Option Silomax
├── ThermalMonitor     Öltemperaturen, Warn-/Abschaltgrenzen
├── DisplayComms       CAN-Telegramme von/zum DM430
├── RemoteControl      Funkbefehle einlesen, Timeout-Überwachung
└── ParameterManager   EEPROM-Parameter (Rampen, Ströme, Grenzen), Defaults
```

## Zentrale Zustandsautomaten

### Betriebszustand Maschine

```
INIT → STANDBY → BEREIT → FAHREN/ARBEITEN → STOP/FEHLER
```

- **INIT**: Selbsttest, Parameter laden, Ausgänge aus, Bremse zu.
- **STANDBY**: Motor läuft/steht, keine Freigabe (Totmann nicht betätigt).
- **BEREIT**: Totmann betätigt, Sollwerte in Neutral → Freigabe Antriebe,
  Bremse lüften erst bei Fahrbefehl.
- **FAHREN/ARBEITEN**: Sollwerte aktiv, Überwachung (Druck, Temperatur, Funk).
- **STOP/FEHLER**: Antriebe → Neutral über Rampe bzw. sofort (je nach Fehlerklasse),
  Bremse einfallen lassen, Arbeitsgerät aus, Fehler ans Display.

### Betriebsartenwahl

- `PULT` ↔ `FUNK` über „Vorwahl Fernbedienung"; Umschaltung nur in Neutral
  und ohne aktive Fahr-/Arbeitsfreigabe.
- Aktive Quelle bestimmt, welcher Totmann und welche Sollwerte gelten.

### Totmann-/Freigabelogik (sicherheitsrelevant)

- Freigabe Fahren/Arbeiten **nur** bei gültigem Totmann der aktiven Quelle.
- Totmann-Verlust während Fahrt: Sollwert → 0 (kurze Rampe), danach Bremse zu,
  Arbeitsgerät aus.
- Funkabriss (CAN-/Signal-Timeout): wie Totmann-Verlust, zusätzlich Fehlermeldung.
- Wiederanlauf erst nach Neutralstellung aller Sollwertgeber (Anlaufsperre).

## Antriebsregelung Fahrantrieb

- Sollwert = f(Daumenrad) × Lenkkorrektur(Drehgriff) je Seite,
  begrenzt durch Max-Speed-Poti; Rückwärts nur mit Rückwärts-Taster.
- Joystick-/Geberauswertung mit Totband, Neutralfenster und Kennlinie.
- PWM-Ausgänge als stromgeregelte Proportionalausgänge (Endstromwerte,
  Startstrom, Dither als Parameter).
- Druckaufnehmer je Richtung: Anzeige + optional Druckabschneidung/Anti-Stall
  (Sollwertreduktion bei Grenzdruck).

## Fehlerklassen

| Klasse | Beispiel | Reaktion |
|---|---|---|
| Warnung | Öltemperatur hoch | Anzeige, ggf. Leistungsreduktion |
| Fehler | Sensor außerhalb 0,5–4,5 V | Funktion sperren, Anzeige |
| Kritisch | Totmann-/Funkverlust, Kurzschluss PWM | Neutral, Bremse zu, Neustart der Freigabe nötig |

## Parameter (EEPROM, über Display einstellbar)

- Rampen auf/ab je Antrieb, Neutral-Totband, Kennlinienform
- Min-/Max-Strom je Proportionalmagnet, Dither-Frequenz/-Amplitude
- Temperatur-Warn-/Abschaltgrenzen
- Skalierung/Kalibrierung Geber (Neutralpunkt-Teach)

## Hinweis Sicherheit

Totmann-, Stop- und Bremsfunktionen sind sicherheitsrelevant (Anlehnung an
EN ISO 25119 / Maschinenrichtlinie). Die hart verdrahtete Stop-Kette des
Bestands (Stop über Funk direkt in den Zündkreis) sollte beim G3 **beibehalten**
werden – Software-Stop zusätzlich, nicht ersetzend.
