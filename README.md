# IBEX G3 – Maschinensteuerung (Danfoss PLUS+1)

Softwareprojekt für die Steuerung des TerraTec **IBEX G3** Geräteträgers (Mähmaschine)
auf Basis **Danfoss PLUS+1 XL-Controller** mit **DM430** Display.

Ablöse der bisherigen Steuerung (Hydac/TTControl TTC60 + WAVE-Funk, IBEX G2-V).

## Zielhardware

| Komponente | Typ | Anmerkung |
|---|---|---|
| Steuergerät | Danfoss PLUS+1 XL-Controller (klein) | exakte Typnummer noch zu bestätigen, siehe `docs/90_offene_punkte.md` |
| Display | Danfoss DM430 (festgelegt) | eigene PLUS+1-Applikation, Anbindung über CAN; Kamerafunktion entfällt (kein Videoeingang) |
| Motor | Kohler ECV936 (E15), Benzin-EFI, 25,7 kW @ 3600 1/min | Übersetzung i = 1,38 → Pumpendrehzahl ≈ 2618 1/min |
| Fahrantrieb | 2× Axialkolben-Verstellpumpe (geschlossener Kreis, elektroprop.) + 2× Bosch Radialkolbenmotor MCR3 400 ccm | Radantrieb links/rechts getrennt (Panzerlenkung) |
| Arbeitshydraulik | 1× Axialkolben-Verstellpumpe (geschlossener Kreis) | Mähwerk / Anbaugerät |
| Ventilblock | Achsverschiebung + Zusatzhydraulik 1/2 + Bremse + druckloser Umlauf | Schaltventile |
| Funkfernbedienung | IMET | **Phase 2** – vorerst nicht umgesetzt, Schnittstellen werden vorgesehen |

## Toolchain

- **PLUS+1 GUIDE** (Lizenz vorhanden) – Applikation Steuergerät & Display
- **PLUS+1 Service Tool** + CAN-Adapter (z. B. CG150) – Flashen, Diagnose, Parametrierung

## Dokumentation

| Datei | Inhalt |
|---|---|
| [docs/10_funktionsuebersicht.md](docs/10_funktionsuebersicht.md) | Maschinenfunktionen und Bedienelemente |
| [docs/20_io_liste.md](docs/20_io_liste.md) | I/O-Liste (aus Funktionsbeschreibung + E-Schema) |
| [docs/30_can_architektur.md](docs/30_can_architektur.md) | CAN-Busse: Display, Motor (J1939), Funk, Diagnose |
| [docs/40_software_architektur.md](docs/40_software_architektur.md) | Modulstruktur, Zustandsautomaten, Sicherheitslogik |
| [docs/50_regelung_und_kompensation.md](docs/50_regelung_und_kompensation.md) | Pumpenansteuerung, Druck-/Temperaturkompensation |
| [docs/51_lenkkurve.md](docs/51_lenkkurve.md) | Lenkkurve: Geometrie, Formeln, Drehgriff-Kennlinie |
| [docs/60_fehlerliste.md](docs/60_fehlerliste.md) | Fehlercodes E0001–E0020 mit Software-Reaktionen |
| [docs/90_offene_punkte.md](docs/90_offene_punkte.md) | Offene Fragen / benötigte Unterlagen |

## Quellen

- **Funktionsbeschreibung IBEX G3 mit Display** (F. Bürkle, 20.12.2023) – führende
  Anforderungsquelle für die Software
- E-Schema **E2303.4** (AZ Elektrotechnik Zudrell, 14.03.2024): „Mähmaschinensteuerung
  IBEX G2-V Axialkolbenpumpe mit TTC60+FB+WAVE+Display" – Referenz der Bestandssteuerung
- Hydraulikschaltplan **0430 HY01** Rev. 01-01 (TerraTec, 23.05.2024): „Hydraulikschaltplan G3"
- Excel **„Berechnung Lenkkurve 5"** (13.12.2023) – [docs/quellen/](docs/quellen/)
