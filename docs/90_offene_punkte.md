# IBEX G3 – Offene Punkte / benötigte Unterlagen

## 1. Steuergerät: exakte Typnummer (wichtig!)

„PLUS+1 XL-Controller (klein)" bitte anhand Typenschild präzisieren
(z. B. MC024-1xx vs. MC050-1xx). **Pin-Budget-Check:** Der Bestand nutzt
ca. 40 I/O (13 DI + 11 AI + 11 DO + 5 PWM) – ein 24er-Controller reicht nur,
wenn Funktionen entfallen (Silomax?) oder auf CAN verlagert werden (Funk).

## 2. E-Schema: fehlende Detailblätter

Das hochgeladene PDF enthält 11 von 19 Seiten. Es fehlen insbesondere die
Detailblätter **66, 70–77** (WAVE-Funk, Eingänge/Ausgänge im Detail) – benötigt
für exakte Sensor-/Ventiltypen und Klemmenbelegung.

## 3. Funkfernbedienung

- Hersteller/Typ des WAVE-Empfängers und Sender-Layout?
- Wird die Funke im G3 übernommen? Gibt es eine CAN-Variante des Empfängers?
- Belegung der Empfängerausgänge (im Bestand: FB, TOT, A/B, Startfreigabe, Stop-Kette).

## 4. Kohler ECV936 E15

- CAN-Protokollbeschreibung der EFI-ECU (Botschaftsliste; J1939-PGNs?).
- Bleibt die diskrete Verdrahtung (Öldruck, MIL, Drehzahl, Motorstörung) parallel?

## 5. Pumpen Fahrantrieb / Arbeitsgerät

- Hersteller/Typ der Axialkolbenpumpen und Datenblatt der Proportionalmagnete
  (Nennstrom, Startstrom, Dither-Empfehlung) für die Stromregler-Parameter.

## 6. PLUS+1 GUIDE

- Installierte GUIDE-Version? C-Code-Lizenz vorhanden oder nur grafisch?
- Vorhandener CAN-Service-Adapter (CG150 o. ä.)?

## 7. Funktionsumfang G3 vs. G2-V

- Entfällt/ändert sich etwas gegenüber der TTC60-Belegung
  (z. B. Silomax-Förderband, Beleuchtung über Steuerung statt Relais)?
- Neue Funktionen für G3 (z. B. Tempomat, Neigungssensor)?

## 8. Sicherheit

- Gibt es eine Risikobeurteilung / geforderte Performance Level (EN ISO 25119)?
- Vorgabe: hart verdrahtete Stop-Kette (Stop über Funk) beibehalten? (Empfehlung: ja)
