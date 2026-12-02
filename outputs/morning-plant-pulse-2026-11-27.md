# Morning Plant Pulse — DEMO-DE-01

**Produktionsbericht für Freitag, 27.11.2026**  
Vergleichstag: 20.11.2026 · Datenstand: 28.11.2026, 06:00 CET · Währung: EUR

> **Demo-Hinweis:** Ausschließlich synthetische Daten. Nicht für reale Produktions-, Wartungs- oder Produktsicherheitsentscheidungen verwenden.

## Kurzfazit

- **491 von 550 geplanten Gutteilen** (89,27 %; −59 Stück) und 11 Ausschuss. Gegenüber dem 20.11. sank die Gutmenge um 5 Stück und die Planerfüllung um 0,91 Prozentpunkte.
- **Standort-OEE 80,19 %** gegenüber 80,93 % am 20.11. Die Verfügbarkeit fiel um 3,84 Prozentpunkte; Leistung und Qualität verbesserten sich.
- **149 Minuten Stillstand**, davon 105 Minuten F217 an EOL-B. Das offene Instandhaltungs-Ticket meldet einen kontrollierten Wiederanlauf, aber keine verifizierte dauerhafte Reparatur.
- Geschätzte Ausschuss- und Stillstandskosten: **769,93 €**, gegenüber 643,80 € am Vergleichstag (+126,13 €).
- Drei Arbeitsaufträge vom 27.11. sind im ERP noch offen (zusammen 59 Stück bis zur WO-Menge). Darüber hinaus weist der Auftragsabgleich **802 Stück auf bereits vergangenen Kundenwunschterminen** aus; die 178 Stück mit Termin 28.11. sind heute fällig.

## Quellenlage und Konsolidierung

Die Produktionszeilen wurden auf Produktionsdatum, Schicht, Anlage und Arbeitsauftrag mit Planung, MES-Ausstoß und Stillstandsereignissen verbunden. Standardkosten und Auftragstatus stammen aus den ERP-Dateien; der Datenstand der Quellexporte ist durchgängig **28.11.2026 06:00 CET**. Die beiden ausgewerteten Tage haben jeweils zwei vollständige Schichten für beide Endprüflinien.

| Quelle | Verwendung |
|---|---|
| `04_Planning/plan_2026-11-16_27.csv` | Sollmenge und geplante Produktionszeit |
| `03_MES/production_output_2026-11-16_27.csv` | Gutmenge, Ausschuss, idealer Zyklus |
| `03_MES/downtime_events_2026-11-16_27.csv` | Ereigniszahl, Stillstandsminuten und Ursachen |
| `02_ERP/item_master_parts.csv` | Standardkosten pro Stück |
| `02_ERP/production_work_orders.csv` | WO-Status, Menge, interner Fälligkeitstermin und SO-Verknüpfung |
| `02_ERP/sales_orders.csv`, `02_ERP/shipments.csv` | Kundenwunschtermine und offener Versandrest |
| `04_Planning/future_capacity_2026-11-30_12-11.csv` | Reservierte und verfügbare Minuten |
| `01_Plant_Context/commercial_rates_INTERNAL.json` | Interne Stillstandskostensätze |

Die optionale Datei `11_Optional_Data_Quality_Test/mes_extra_rows_DO_NOT_MERGE_BY_DEFAULT.csv` wurde **nicht eingelesen**. Die konsolidierten Vergleichszeilen stehen in [consolidated-production-2026-11-20_27.csv](./consolidated-production-2026-11-20_27.csv).

## Ausstoß und OEE

Bezugszeit: zwei Schichten à 450 geplante Produktionsminuten je Anlage (Pausen ausgeschlossen); ungeplante Stillstände liegen innerhalb dieser Zeit. Verfügbarkeit = Laufzeit / geplante Zeit; Leistung = ideale Zykluszeit × Gesamtmenge / Laufzeit; Qualität = Gut / (Gut + Ausschuss). Standortwerte: zeitgewichtete Verfügbarkeit, ideale Minuten / Laufzeit für Leistung und gepoolte Qualität. OEE = A × P × Q.

| Tag | Anlage / Linie | Plan (Stk.) | Gut (Stk.) | Abweichung Gut ggü. Plan | Ausschuss | Stillstand | A | P | Q | OEE |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 27.11. | Standort | 550 | 491 | −59 | 11 | 149 min | 91,72 % | 89,39 % | 97,81 % | **80,19 %** |
| 27.11. | EOL-A / LINE-A | 290 | 261 | −29 | 7 | 36 min | 96,00 % | 86,85 % | 97,39 % | **81,20 %** |
| 27.11. | EOL-B / LINE-B | 260 | 230 | −30 | 4 | 113 min | 87,44 % | 92,17 % | 98,29 % | **79,22 %** |
| 20.11. | Standort | 550 | 496 | −54 | 12 | 80 min | 95,56 % | 86,74 % | 97,64 % | **80,93 %** |
| 20.11. | EOL-A / LINE-A | 290 | 270 | −20 | 6 | 32 min | 96,44 % | 89,03 % | 97,83 % | **84,00 %** |
| 20.11. | EOL-B / LINE-B | 260 | 226 | −34 | 6 | 48 min | 94,67 % | 84,41 % | 97,41 % | **77,84 %** |

*Qualitätskonvention: Gut ÷ (Gut + Ausschuss); der MES-Export enthält keine Rework-Spalte, daher wurde First-Pass-Yield nicht angewandt. EOL-A: D-SD-410, 2,8 min ideal; EOL-B: D-SD-620, 3,1 min ideal.*

## Stillstand und Kosten

| Tag | Kostenart | Betrag |
|---|---|---:|
| 27.11. | Ausschuss, geschätzt zu Standardkosten | 396,60 € |
| 27.11. | Stillstand, interne Kostensätze | 373,33 € |
| **27.11.** | **Summe geschätzte Exposition** | **769,93 €** |
| 20.11. | Ausschuss, geschätzt zu Standardkosten | 451,80 € |
| 20.11. | Stillstand, interne Kostensätze | 192,00 € |
| **20.11.** | **Summe geschätzte Exposition** | **643,80 €** |

27.11. Ausschusskosten: EOL-A 7 × 31,80 € = 222,60 €; EOL-B 4 × 43,50 € = 174,00 €. Stillstand: EOL-A 36 min × 120 €/h = 72,00 €; EOL-B 113 min × 160 €/h = 301,33 €. Das sind **Schätzungen, keine gebuchten Verluste**; die Kostensätze sind interne synthetische Demo-Werte.

**Ursachenranking 27.11.** (jeweils Minuten und Häufigkeit; alle Ereignisse mit codierter Ursache):

| Ursache | Minuten | Ereignisse | Kostenschätzung |
|---|---:|---:|---:|
| F217 (EOL-B) | 105 | 1 | 280,00 € |
| SENSOR_RESET (EOL-A) | 20 | 1 | 40,00 € |
| CHANGEOVER (EOL-A) | 16 | 1 | 32,00 € |
| MICROSTOP (EOL-B) | 8 | 1 | 21,33 € |

F217 ist der größte Minutenverlust; bei Häufigkeit liegen alle vier Ursachen gleichauf. Am 20.11. führten SENSOR_RESET (44 min, 2 Ereignisse), CHANGEOVER (20 min, 1) und MICROSTOP (16 min, 1) zu 80 Minuten Stillstand.

## Offene Aufträge und Kapazitätsreservierung

**Arbeitsaufträge 27.11.** WO-1127-A-S1 (11 Stück bis WO-Menge offen), WO-1127-A-S2 (18) und WO-1127-B-S2 (30) stehen im ERP auf OPEN; alle drei haben den internen Termin 27.11. WO-1127-B-S1 (D-SD-620, 130 Stück) ist geschlossen. Die vier verknüpften Kundenaufträge SO-1127-* haben Wunschtermin **29.11.**; aus dem Shipment-Export sind davon 431/550 Stück versandt bzw. unterwegs und 119 Stück noch offen. Das ist eine offene Menge, keine Aussage über bestätigte Zustellung.

**Weitere offene Kundenmengen (Snapshot 28.11. 06:00):** 802 Stück aus 32 Auftragszeilen haben einen Wunschtermin vor dem 28.11.; weitere 178 Stück aus vier Zeilen sind am 28.11. fällig. Zusammen mit den 119 Stück zum 29.11. sind im betrachteten Order-Export **1.099 Stück** offen. Berechnung: SO-Menge minus alle Shipment-Mengen, einschließlich IN_TRANSIT. Diese offene Versandmenge ist nicht gleich der offenen WO-Menge.

| EOL-B / WC-B | Kapazität | Gebucht | Frei | Buchungsstatus |
|---|---:|---:|---:|---|
| 30.11. | 900 min | 780 min | 120 min | nicht verschiebbar |
| 01.12. | 900 min | 780 min | 120 min | nicht verschiebbar |
| 02.12. | 900 min | 780 min | 120 min | nicht verschiebbar |
| 03.12. | 900 min | 490 min | 410 min | Verschiebung prüfen |

Der EOL-B-Engpass ist unmittelbar: die ersten drei reservierten Tage lassen nur 120 Minuten je Tag frei und die Buchungen sind als nicht verschiebbar markiert. Im gesamten Kapazitätsfenster (30.11.–11.12.) liegt die geringste ausgewiesene freie Tageskapazität bei WC-B bei 120 min; die minimale freie Kapazität der anderen Work Center beträgt WC-ASSY-B 251, WC-ASSY-A 258, WC-PREP 263, WC-PACK 266 und WC-A 255 min. Das sind freie Reserveminuten, keine bestätigte Zusage für die offenen Aufträge. Wegen fehlender arbeitsganggenauer Lastzuordnung wird hier keine Umplanung behauptet.

## Separate offene Qualität-/Instandhaltungshinweise

- **EOL-B / F217:** Stillstand 27.11. 19:10–20:55 (105 min). MWO-2711 steht am Datenstand auf OPEN; kontrollierter Wiederanlauf um 20:55 nach qualifizierten Prüfungen, jedoch keine dauerhafte Reparatur dokumentiert. Das ist kein offener Stillstand im MES-Zeitfenster, sondern eine offene Ursachen-/Abstellmaßnahme.
- **LOT-1126-A-S1 / D-SD-410:** QMS-Notiz meldet bei einer erweiterten Nachprüfung 3 von 6 Rückstellteilen oberhalb der Ölverlustgrenze; die Ursache ist nicht festgestellt. Der Kunden-Trace nennt 40 ausgelieferte Teile (8 installiert, 32 beim Wareneingang) sowie weitere 10 im Transit. Die Notiz fordert Disposition; laut Trace ist noch keine Kundennachricht versandt. Diese Ausnahme betrifft den 26.11.-Auftrag und ändert die historische MES-Gutmenge/OEE vom 27.11. nicht.

## Rechen- und Datenhinweise

- Berichtsdatum und Tagesgrenze gemäß Plant-Profil: Europe/Berlin, Produktionstag beginnt 06:00; beide Schichten am selben Kalendertag.
- Alle Quelldateien sind statische Demo-Exports mit Stand 28.11.2026 06:00, nicht Live-Systemdaten.
- Der mitgelieferte `pulse_compute.py`-Rechenkern konnte nicht ausgeführt werden, da in der Umgebung keine Python-Laufzeit verfügbar war. Die hier gezeigten Tages-/Vergleichskennzahlen wurden aus den genannten CSV-Zeilen mit den oben dokumentierten Formeln unabhängig berechnet. Ein vollständiger Acht-Klassen-Mismatchlauf des Plugins ist daher nicht behauptet.
- Quelldaten wurden nicht verändert; es erfolgte keine Veröffentlichung und kein Schreiben in ein Fachsystem.

