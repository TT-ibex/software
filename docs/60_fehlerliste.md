# IBEX G3 – Fehlerliste (E0001–E0020)

Quelle: Funktionsbeschreibung IBEX G3 (20.12.2023), Kapitel „Fehlerliste
Grundgerät". Grenzwerte sind – wo angegeben – über IBEX-Tester einstellbar.
Anzeige der Fehlercodes am Display; diverse Funktionen werden softwareseitig
verriegelt.

| Code | Störung | Software-Reaktion |
|---|---|---|
| E0001 | Hydrauliköl-Temperatur Fahrantriebe erhöht | Ab 90 °C (Sensor Fahrantrieb): Anzeige Fehlercode. |
| E0002 | Hydrauliköl-Temperatur Fahrantriebe zu hoch | Ab 100 °C: Anzeige + Arbeitsgerät abschalten. Wiederfreigabe, sobald Temperatur ≤ 85 °C. |
| E0003 | Hydrauliköl-Temperatur Arbeitsgerät erhöht | Ab 90 °C (Sensor Arbeitsgerät): Anzeige Fehlercode. |
| E0004 | Hydrauliköl-Temperatur Arbeitsgerät zu hoch | Ab 100 °C: Anzeige + Arbeitsgerät abschalten. Wiederfreigabe bei ≤ 85 °C. |
| E0005 | Druckspitze Fahrantrieb links vorwärts | ≥ 250 bar (einstellbar) länger als 1 s: Anzeige + Arbeitsgerät abschalten. Quittieren: Totmann-Taster neu betätigen. |
| E0006 | Druckspitze Fahrantrieb links rückwärts | wie E0005 |
| E0007 | Druckspitze Fahrantrieb rechts vorwärts | wie E0005 |
| E0008 | Druckspitze Fahrantrieb rechts rückwärts | wie E0005 |
| E0009 | Druckspitze Arbeitsgerät | ≥ 250 bar (einstellbar, **je Betriebsart unterschiedlich**) länger als 1 s: Anzeige + Arbeitsgerät abschalten. Quittieren: Totmann neu betätigen. |
| E0010 | Lenkung gesperrt (Plausibilität) | Lenken nur zulässig, wenn Druckwert Sensor Rad **rechts vorwärts** vorhanden. Sonst Anzeige + keine Ausgabe an die Fahrpumpe. |
| E0011 | Lenkung gesperrt (Plausibilität) | wie E0010, Sensor Rad **rechts rückwärts** |
| E0012 | Lenkung gesperrt (Plausibilität) | wie E0010, Sensor Rad **links vorwärts** |
| E0013 | Lenkung gesperrt (Plausibilität) | wie E0010, Sensor Rad **links rückwärts** |
| E0014 | Fahren gesperrt: Daumenrad-Signal fehlt/ungültig | Anzeige + keine Ausgabe an die Fahrantriebe. |
| E0015 | Lenken gesperrt: Winkelgeber-Signal fehlt/ungültig | Anzeige + keine Ausgabe an die Fahrantriebe. |
| E0016 | Sicherheitsabschaltung: Maximaldruck erreicht | Ein Sensor erreicht 270 bar: Anzeige + Arbeitsgerät abschalten. |
| E0017 | Motor-Öldruck zu gering (Drehzahl > 1000 U/min) | Anzeige. Arbeitsgerät abschalten bzw. Einschalten verriegeln, Motor auf Standgas. Quittieren: Totmann neu betätigen und Arbeitsgerät Ein/Aus neu betätigen (falls es eingeschaltet war). |
| E0018 | Öldruck Hydraulik zu gering | Hydrauliköldruck < 3 bar bei laufendem Motor (> 1000 U/min): wie E0017. |
| E0019 | Anbaugerät durch Totmann-Taster gestoppt | Totmann losgelassen bei eingeschaltetem Arbeitsgerät: Anzeige + Arbeitsgerät aus. Quittieren: Totmann neu betätigen und Arbeitsgerät neu einschalten. |
| E0020 | Service erforderlich | Bei 50 h und 200 h Betriebsstunden: Anzeige. Quittieren über Button im Servicemodus. |

## Übergreifende Quittier-Regeln

- Nach Totmann-Verlust unter Last bleiben Funktionen aus, bis:
  Wippschalter Arbeitsgerät auf Null und wieder Ein; Daumenrad auf Null.
- Druck-/Öldruckfehler: Quittierung über erneutes Betätigen des Totmann-Tasters
  (plus Arbeitsgerät neu einschalten, wo gefordert).

## Hinweis Umsetzung

E0018 setzt einen Messwert/Schaltpunkt „Öldruck Hydraulik" (Speisedruck) voraus –
Sensor/Schalter im G3 klären (E-Schema-Detailblatt fehlt noch,
→ `90_offene_punkte.md`).
