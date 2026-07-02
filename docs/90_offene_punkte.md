# IBEX G3 – Offene Punkte / benötigte Unterlagen

## 1. Steuergerät: exakte Typnummer (wichtig!)

„PLUS+1 XL-Controller (klein)" bitte anhand Typenschild präzisieren.
**Pin-Budget:** Die Funktionsbeschreibung ergibt ca. **50 I/O**
(14 DI + 13 AI + 17 DO + 5 PWM + 1 AO, siehe `20_io_liste.md`) plus 2–3 CAN.
Ein 24er-Controller reicht nicht – 50er-Klasse nötig, oder Entlastung über
CAN-Funkempfänger. Zudem prüfen:
- Anzahl CAN-Ports (Display + Motor-J1939 + ggf. Funk + Service)
- Analogausgang 0–5 V für Drehzahl-Sollwert vorhanden? (AO01)
- Ausgang mit min. 4 A für Fahrzeugbeleuchtung (DO15)

## 2. Display: DM430 oder DM700?

Vorgabe im Projekt: **DM430**. Die Funktionsbeschreibung nennt durchgehend
**DM700** („Funktionen wie IBEX G4, zusätzlich Kamerafunktion", Öldruckschalter
auf Display-Pin 10). Bitte klären:
- Welches Display kommt im G3 zum Einsatz?
- Kamerafunktion gefordert? (DM430 hat keinen Videoeingang)
- Referenz-Displayapplikation IBEX G4 verfügbar (Screens/Projektdatei)?

## 3. Funkfernbedienung IMET

- Genauer Sender-/Empfängertyp (IMET) und Schnittstelle des Empfängers:
  **CAN (bevorzugt)** oder diskret? Botschaftsliste/Belegung.
- Verhalten STOP-Pilz: Bestätigung, dass die hart verdrahtete Stop-Kette
  (Zündkreis) beibehalten wird.
- Belegungspläne Funk sind „in Revisione" gestempelt – finale Version anfordern.

## 4. Kohler ECV936 E15

- J1939-PGN-/Botschaftsliste der EFI-ECU (welche Daten sind verfügbar:
  Drehzahl, Fehler, Drosselklappe, Temperaturen, …).
- Drehzahl-Sollwert: bleibt es beim analogen 0–5-V-Eingang (1500–3600 U/min)
  oder ist TSC1 über J1939 möglich/gewünscht?
- MIL-Blinkcode-Tabelle (für DO14, falls Fehler nicht über CAN auslesbar).

## 5. Pumpen Fahrantrieb / Arbeitsgerät

- Hersteller/Typ der Axialkolbenpumpen, Datenblatt der Proportionalmagnete
  (Nennstrom, Startstrom-Bereich, Dither) für die Stromregler-Parameter.

## 6. Lenkkurve

- Excel-Datei **„Lenkkurve_4"** (Berechnungsgrundlage) bitte bereitstellen –
  wird für die Implementierung der Lenkfunktion benötigt (inkl. Maße
  Spurbreite/Momentanpol aus der Zeichnung).

## 7. E-Schema G3

- Das vorliegende E-Schema (E2303.4) ist der G2-V-Stand mit 11 von 19 Seiten;
  es fehlen die Detailblätter 66, 70–77 (Funk, Ein-/Ausgänge im Detail).
- Gibt es bereits ein E-Schema für den **G3** mit dem Danfoss-Controller,
  oder entsteht es parallel zur Software (dann liefern wir die Pinbelegung)?
- Sensor/Schalter „Öldruck Hydraulik" (E0018, < 3 bar): Typ und Anschluss klären.

## 8. Betriebsarten

- Liste der Betriebsarten 1/2/3/X mit zugehörigen Arbeitsgeräten
  (Mähwerk, Schneefräse, Stockfräse, Silomax, …) und Parametern
  (Endstrom/l/min, Druckgrenzen, SMR/SML-Funktion).

## 9. IBEX-Tester

- Bestand: Service-/Parametriertool lt. Fa. Hainzl. Für Danfoss klären:
  Parametrierung über PLUS+1 Service Tool, über Servicemodus im Display,
  oder eigenes Tool? (Empfehlung: Service Tool + geschützter Servicemodus
  im Display für die wichtigsten Parameter.)

## 10. Telemetrie

- Ersatz für TT Connect WAVE (Motordrehzahl, Drücke, Temperaturen, Poti-Werte):
  gewünscht? PLUS+1 Connect / Drittanbieter-Gateway?

## 11. PLUS+1 GUIDE

- Installierte GUIDE-Version? C-Code-Lizenz vorhanden oder nur grafisch?
- Vorhandener CAN-Service-Adapter (CG150 o. ä.)?

## 12. Sicherheit

- Risikobeurteilung / gefordertes Performance Level (EN ISO 25119) vorhanden?
- Fehlerliste E0001–E0020 als abgestimmter Stand bestätigt? (Dokument
  „Fehlerliste IBEX G3" wird in der Funktionsbeschreibung referenziert –
  falls es eine aktuellere Vollversion gibt, bitte bereitstellen.)
