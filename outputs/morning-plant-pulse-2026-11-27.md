# Morning Plant Pulse — DEMO-DE-01

**Produktionsbericht für Freitag, 27.11.2026**  
Vergleichstag: 20.11.2026 · Datenstand: 28.11.2026, 06:00 CET · Währung: EUR

> **Demo-Hinweis:** Ausschließlich synthetische Daten. Nicht für reale Produktions-, Wartungs- oder Produktsicherheitsentscheidungen verwenden.

> **Sicherheit zuerst – EOL-B / MWO-2711:** F217 ist ein elektrischer Antriebs-Trip; die Anlage enthält gespeicherte elektrische und hydraulische Energie. Arbeiten daran nur durch autorisierte Instandhaltung nach betrieblichem Lockout/Tagout, Druckentlastung und verifizierter Energiefreiheit. Keine Arbeiten unter Spannung und keine Überbrückung von Schutzfunktionen. Dies ist keine Sicherheitsfreigabe. Das synthetische DT-300-Demomanual ist keine reale Serviceanweisung.

## Kurzfazit

- **491 von 550 geplanten Gutteilen** (89,27 %; −59 Stück) und 11 Ausschuss. Gegenüber dem 20.11. sank die Gutmenge um 5 Stück und die Planerfüllung um 0,91 Prozentpunkte.
- **Standort-OEE 80,19 %** gegenüber 80,93 % am 20.11. Die Verfügbarkeit fiel um 3,84 Prozentpunkte; Leistung und Qualität verbesserten sich.
- **149 Minuten Stillstand**, davon 105 Minuten F217 an EOL-B. Der Diagnoseentwurf bleibt beratend: MWO-2711 ist offen; ein kontrollierter Wiederanlauf ist dokumentiert, aber keine verifizierte dauerhafte Reparatur.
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

- **EOL-B / F217 – Diagnoseentwurf, Stand 28.11.2026 06:00 CET:** MES erfasst DT-1127-B-S2 am 27.11. von 19:10 bis 20:55 (105 min, Schicht S2); Historian und CMMS stimmen für den Trip um 19:10 überein. Nach qualifizierten Prüfungen wurde um 20:55 ein kontrollierter Wiederanlauf freigegeben. Der MES-Stillstand ist beendet; MWO-2711 bleibt OPEN und die Ursache ist nicht bestätigt.

  **Abgleich und Berichtszählung:** MES-Zeile DT-1127-B-S2 und Diagnose MWO-2711 wurden nach Anlage plus Startzeit abgeglichen (EOL-B, 27.11. 19:10 CET); der Stillstand ist **einmal gezählt** und bleibt die vorhandene 105-Minuten-F217-Zeile. Die Diagnose ergänzt diese Zeile, erzeugt keinen zweiten Stillstand. Damit bleibt die bereits ausgewiesene F217-Kostenschätzung von 280,00 € unverändert.

  **Historian:** Der Export umfasst 121 Messpunkte für WO-1127-B-S2 von 17:00 bis 21:00 CET. Zwischen 17:00 und dem Trip stiegen Öltemperatur von 46,93 auf 66,82 °C, Filter-Differenzdruck von 0,59 auf 2,22 bar und Motorstrom von 9,98 auf 15,61 A; Vibration änderte sich nur von 1,49 auf 1,63 mm/s. Um 19:10 ist F217/TRIPPED protokolliert. Nach dem Wiederanlauf zeigen die Messungen um 20:56–21:00 weiterhin etwa 66,8–67,2 °C, 2,19–2,28 bar und 15,71–15,86 A bei niedriger Vibration. Das stützt eine fortbestehende Belastung, beweist aber keine Ursache. Die Werte der Manual-Seite sind nur **synthetische Demo-Warnschwellen** (60 °C, 1,8 bar, 15 A, Vibration 3,5 mm/s), nicht für eine reale Freigabe geeignet.

  **Rangfolge der Hypothesen** (alle unbestätigt; die zwei vorherigen EOL-B-Wartungsaufträge im Export sind MWO-1811 und MWO-2311):

  1. **Rücklauffilter eingeschränkt / hoher Rücklaufdruck – führend, mittlere Konfidenz.**
     - **Evidenz:** Der Differenzdruck stieg vor dem Trip stark an und lag zuletzt über der Demo-Warnschwelle. Bei MWO-1811 (18.11., derselbe Fehlercode F217) wurde nach Abkühlung zurückgesetzt, der Filter aber nicht geprüft. MWO-2311 (23.11.) dokumentiert, dass der Differenzdruck nicht gemessen und mangels Ersatzfilter nichts gewechselt wurde; der wöchentliche Differenzdruck-Check ist laut PM-Plan seit 23.11. überfällig. Das passt auch zur Manual-Fehlersuche (S. 1), die bei erhöhtem Differenzdruck eine Filterrestriktion favorisiert.
     - **Erstprüfung:** Nach sicherer Isolation und Druckentlastung Differenzdruck mit unabhängig geprüftem Messmittel feststellen und autorisiert Filter/Anzeige auf Restriktion prüfen.
     - **Erwartete Abhilfe / Reparaturpfad:** Nur bei bestätigter Restriktion Filter nach freigegebenem Wartungsverfahren ersetzen, Ursache/Ölzustand prüfen und dokumentierten Funktionstest durchführen.

  2. **Antriebs-/elektrische Überlast oder Schutz-/Antriebsfehler – möglich, mittlere bis niedrige Konfidenz.**
     - **Evidenz:** F217 trat erneut auf; Motorstrom stieg vor dem Trip und blieb nach dem kontrollierten Neustart erhöht. MWO-1811 beschreibt einen intermittierenden Antriebs-Überlastfall, der lediglich nach Abkühlung zurückgesetzt wurde. Das Manual nennt einen Antriebsfehler als mögliche Ursache.
     - **Erstprüfung:** Ereignis-/Fehlerspeicher und elektrische Verbindungen durch autorisierte Instandhaltung im freigeschalteten Zustand prüfen; Messwerte mit unabhängig geeignetem Prüfmittel bestätigen.
     - **Erwartete Abhilfe / Reparaturpfad:** Befundabhängig Antrieb/Schutzgerät instand setzen oder fachgerecht einstellen; anschließend dokumentierte Abnahme und überwachten Funktionstest durchführen.

  3. **Kühlleistungsverlust – nachrangige Hypothese, niedrige Konfidenz.**
     - **Evidenz:** Die Temperatur stieg vor dem Trip; das Manual nennt Kühlverlust als Möglichkeit. Der gleichzeitig hohe Differenzdruck macht eine reine Kühlursache weniger passend. Kein passender früherer Wartungsbefund belegt diese Hypothese; sie bleibt eine Datenhypothese.
     - **Erstprüfung:** Nach sicherer Isolation den Kühlkreislauf/Wärmetauscher auf Durchfluss, Verschmutzung und Funktion prüfen und Temperatur unabhängig verifizieren.
     - **Erwartete Abhilfe / Reparaturpfad:** Nur einen bestätigten Kühlungsfehler beheben und danach Temperatur und Differenzdruck unter freigegebenen Bedingungen überwachen.

  **Historien-/Textprüfung:** MWO-1811 und MWO-2311 enthalten jeweils konkrete, unterschiedliche EOL-B-Befunde. Die exakten Freitexte aller vier Wartungszeilen (EOL-A/B) sind unterschiedlich; es wurde kein wiederverwendeter Textbaustein als anlagenspezifischer Befund gewertet. Das Anlagenregister weist EOL-A und EOL-B als DT-300 aus; der EOL-A-Vergleichsauftrag MWO-2511 ist eine PM-Arbeit ohne F217-Befund.

  **Quellen:** `03_MES/downtime_events_2026-11-16_27.csv` (DT-1127-B-S2); `07_Historian/sensor_history_EOLA_EOLB.csv` und `clock_sync_checks.csv`; `06_CMMS/maintenance_work_orders.csv`, `technician_note_2026-11-27_EOL-B.txt`, `pm_plan.csv` und `asset_register.csv`; `09_Documents/Maintenance/DEMO_DT300_troubleshooting.pdf`, S. 1 (synthetisches Demomanual). Alle Exporte haben den angegebenen Datenstand 28.11.2026 06:00 CET.

  **Nächste Prüfschritte:** Ereignisdaten und Trends sichern; keine weiteren Reset-/Bypassversuche. Autorisierte Instandhaltung soll unter betrieblicher Energiefreischaltung zunächst Filter/Differenzdruck prüfen, danach bei unauffälligem Filter Kühlung und Antrieb getrennt untersuchen. Ein weiterer kontrollierter Lauf erfordert dokumentierte Prüfkriterien und engmaschige Überwachung; bei erneutem Trip abbrechen und nach Standortverfahren eskalieren. Keine dieser Prüfungen oder Freigaben ist durch diesen Bericht erfolgt.

  **PM-Entwurf für die Planung:** Den überfälligen wöchentlichen Rücklauffilter-Differenzdruck-Check wieder in den fälligen Zustand bringen, Messwert und Grenzwertprüfung dokumentieren und einen passenden Ersatzfilter verfügbar halten. Das ist eine Empfehlung, keine Änderung des CMMS-Plans.

  **Übergabestatus:** Diagnose advisory; führende Ursache „Rücklauffilterrestriktion“ vorgeschlagen, nicht bestätigt. Technikerschritt **pending** (Bestätigung/Korrektur durch Instandhaltung steht aus); das Aggregat ist laut Export nach kontrolliertem Wiederanlauf in RUN, der Vorfall bleibt aber in MWO-2711 offen. CMMS- und Historian-Daten sind statische Exporte mit Stand 28.11.2026 06:00 CET; kein Live-Zugriff. Es wurde ausschließlich dieser Berichts-Output ergänzt, keine Quelldatei und kein Wartungsauftrag geändert.
- **LOT-1126-A-S1 / D-SD-410:** QMS-Notiz meldet bei einer erweiterten Nachprüfung 3 von 6 Rückstellteilen oberhalb der Ölverlustgrenze; die Ursache ist nicht festgestellt. Der Kunden-Trace nennt 40 ausgelieferte Teile (8 installiert, 32 beim Wareneingang) sowie weitere 10 im Transit. Die Notiz fordert Disposition; laut Trace ist noch keine Kundennachricht versandt. Diese Ausnahme betrifft den 26.11.-Auftrag und ändert die historische MES-Gutmenge/OEE vom 27.11. nicht.

## Rechen- und Datenhinweise

- Berichtsdatum und Tagesgrenze gemäß Plant-Profil: Europe/Berlin, Produktionstag beginnt 06:00; beide Schichten am selben Kalendertag.
- Alle Quelldateien sind statische Demo-Exports mit Stand 28.11.2026 06:00, nicht Live-Systemdaten.
- Der mitgelieferte `pulse_compute.py`-Rechenkern konnte nicht ausgeführt werden, da in der Umgebung keine Python-Laufzeit verfügbar war. Die hier gezeigten Tages-/Vergleichskennzahlen wurden aus den genannten CSV-Zeilen mit den oben dokumentierten Formeln unabhängig berechnet. Ein vollständiger Acht-Klassen-Mismatchlauf des Plugins ist daher nicht behauptet.
- Quelldaten wurden nicht verändert; es erfolgte keine Veröffentlichung und kein Schreiben in ein Fachsystem.

