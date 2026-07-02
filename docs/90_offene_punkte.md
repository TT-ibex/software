# IBEX G3 – Offene Punkte / benötigte Unterlagen

## Offen

### 1. Steuergerät: exakte Typnummer (wichtig!)

„PLUS+1 XL-Controller (klein)" bitte anhand Typenschild präzisieren.
**Pin-Budget Phase 1 (ohne Funk): ca. 48 I/O** (13 DI + 13 AI + 16 DO +
5 PWM + 1 AO, siehe `20_io_liste.md`) plus 2 CAN; Phase 2 (Funk) braucht
zusätzlich DI13, DO13 und ggf. einen CAN-Port.
Ein 24er-Controller reicht nicht – 50er-Klasse nötig. Zudem prüfen:
- Anzahl CAN-Ports (Display + Motor-J1939 + Service, später Funk)
- Analogausgang 0–5 V für Drehzahl-Sollwert vorhanden? (AO01)
- Ausgang mit min. 4 A für Fahrzeugbeleuchtung (DO15)

### 2. Kohler ECV936 E15

- J1939-PGN-/Botschaftsliste der EFI-ECU (welche Daten sind verfügbar:
  Drehzahl, Fehler, Drosselklappe, Temperaturen, …).
- Drehzahl-Sollwert: bleibt es beim analogen 0–5-V-Eingang (1500–3600 U/min)
  oder ist TSC1 über J1939 möglich/gewünscht?
- MIL-Blinkcode-Tabelle (für DO14, falls Fehler nicht über CAN auslesbar).

### 3. Pumpen Fahrantrieb / Arbeitsgerät

- Hersteller/Typ der Axialkolbenpumpen, Datenblatt der Proportionalmagnete
  (Nennstrom, Startstrom-Bereich, Dither) für die Stromregler-Parameter.

### 4. E-Schema G3

- Das vorliegende E-Schema (E2303.4) ist der G2-V-Stand mit 11 von 19 Seiten;
  es fehlen die Detailblätter 66, 70–77 (Ein-/Ausgänge im Detail).
- Gibt es bereits ein E-Schema für den **G3** mit dem Danfoss-Controller,
  oder entsteht es parallel zur Software (dann liefern wir die Pinbelegung)?
- Sensor/Schalter „Öldruck Hydraulik" (E0018, < 3 bar): Typ und Anschluss klären.

### 5. Betriebsarten

- Liste der Betriebsarten 1/2/3/X mit zugehörigen Arbeitsgeräten
  (Mähwerk, Schneefräse, Stockfräse, Silomax, …) und Parametern
  (Endstrom/l/min, Druckgrenzen, SMR/SML-Funktion).

### 6. Lenkkurve: finale Kennlinie

- Berechnung liegt vor (`51_lenkkurve.md`); die Excel enthält **drei Varianten**
  der Drehgriff-Radius-Tabelle. Welche gilt als Startwert für den G3?
  (Wird als Parametersatz ausgeführt, Feinabstimmung bei Inbetriebnahme.)
- Wert für „max. Kurvenradius" (Radius beim Verlassen des Nullfensters).

### 7. IBEX-Tester / Parametrierung

- Bestand: Service-/Parametriertool lt. Fa. Hainzl. Für Danfoss klären:
  Parametrierung über PLUS+1 Service Tool, über Servicemodus im Display,
  oder eigenes Tool? (Empfehlung: Service Tool + geschützter Servicemodus
  im Display für die wichtigsten Parameter.)

### 8. Telemetrie

- Ersatz für TT Connect WAVE (Motordrehzahl, Drücke, Temperaturen, Poti-Werte):
  gewünscht? PLUS+1 Connect / Drittanbieter-Gateway?

### 9. PLUS+1 GUIDE

- Installierte GUIDE-Version? C-Code-Lizenz vorhanden oder nur grafisch?
- Vorhandener CAN-Service-Adapter (CG150 o. ä.)?

### 10. Sicherheit

- Risikobeurteilung / gefordertes Performance Level (EN ISO 25119) vorhanden?
- Fehlerliste E0001–E0020 als abgestimmter Stand bestätigt? (Dokument
  „Fehlerliste IBEX G3" wird in der Funktionsbeschreibung referenziert –
  falls es eine aktuellere Vollversion gibt, bitte bereitstellen.)
- Display-Funktionsreferenz IBEX G4: Projektdatei/Screens verfügbar?

## Entschieden / zurückgestellt

| Punkt | Status |
|---|---|
| Display | **DM430 festgelegt** (02.07.2026). Kamerafunktion aus der Funktionsbeschreibung (DM700) entfällt – DM430 hat keinen Videoeingang. |
| Funkfernbedienung IMET | **Phase 2, vorerst weggelassen** (02.07.2026). Schnittstellen (DI13, DO13, CAN-Port, Timeout-Logik) werden in Pinbelegung und Software vorgesehen. Empfängertyp/Botschaftsliste bei Wiederaufnahme klären; Stop-Kette bleibt hart verdrahtet. |
| Lenkkurve | **Excel „Berechnung Lenkkurve 5" liegt vor** (02.07.2026), dokumentiert in `51_lenkkurve.md`, Quelle in `quellen/`. Offen nur noch die finale Kennlinien-Variante (Punkt 6). |
