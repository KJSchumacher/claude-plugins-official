# BILSTEIN-inspired manufacturing demo | SYNTHETIC DATA ONLY
**Keine echten Unternehmensdaten.** Das öffentlich sichtbare Stoßdämpferportfolio dient nur als Inspiration. Alle Nummern, Anlagen, Kosten, Prozessdaten, Verträge, Messwerte, Kunden und Lieferanten sind erfunden. Keine Originalzeichnungen, keine tatsächliche Werksstruktur, keine freigegebenen Spezifikationen. Nicht für Fertigung, Instandhaltung oder Produktsicherheit verwenden.

## Start in VS Code
Ordner entpacken und als Workspace öffnen (oder neben dem Manufacturing-Repository ablegen). Agent auf das gewünschte SKILL.md und diesen Ordner verweisen. `01_Plant_Context/plant_profile.json` zuerst lesen, dann nur die fachlich relevanten Unterordner. `00_Demo_Guide` enthält Prompts und Abdeckungsmatrix; keine vorweggenommenen NCR/8D/Reports. Ausgaben in `output/` neu anlegen, Quelldaten unverändert lassen. Keine echten Verbindungen, keine E-Mails versenden, keine ERP-Schreiboperationen. Menschliche Freigaben nur als Demo-Dialog. Dateiformate CSV (UTF-8, Komma, Dezimalpunkt), JSON, MD, TXT, PNG und textselektierbare PDFs. Keine Videos, keine 3D-Dateien.

## Datenrahmen
- Ein fiktives Werk DEMO-DE-01; zwei Stoßdämpferfamilien (D-SD-410, D-SD-620), gemeinsamer Kolbenstangen-Zukauf; 10 Werktage 16.–27.11.2026, zwei Schichten und zwei Endprüflinien; Datenstand 2026-11-28T06:00:00+01:00.
- Für Tagesberichte explizit den 27.11.2026 als Referenztag nutzen, nicht das reale heutige Datum. Planreserve bis 11.12.2026; RFQ und Kundenklärung bis Datenstand.
- Primäre Verknüpfungen: part_number, production_wo, sales_order, lot_number, asset_id, supplier_id, material_lot. QMS-Ra-Zeilen sind Komponentenmessungen, über material_lot und genealogy zu Baugruppen verknüpfen; nicht als widersprüchliche Baugruppen-Teilenummer umschreiben. Inspection results sind Auditstichproben; MES good/scrap ist für OEE maßgebend. Spätere Sperrung ändert historische MES-Gutmenge nicht. Alle Preise EUR.
- Planzeiten: 480 min je Schicht minus 30 min Pause; downtime unplanned innerhalb 450 min. EOL ist der Bezugsprozess für OEE. Rüststandards pro Operation, geplante Kapazität separat.
- Bestand ist ein Snapshot, kein vollständiges Lagerbuch. Lieferstatus und bestätigte Installation sind getrennt. Materialrestbestände stehen in material_receipts.csv.
- CSVs sind Roh-Exporte, nicht die erzeugte konsolidierte Arbeitsmappe. `11_Optional_Data_Quality_Test` nur auf Anweisung zusätzlich einlesen. Keine vorab erstellten Outputs.

## Quellen (öffentliche Inspiration)
- https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-for-manufacturing (README, Skill-Beschreibungen, ausgewählte Schnittstellenverträge; Abruf 01.12.2026)
- https://bilstein.com/de/produkte/
- https://workshop.bilstein.com/de/produkte/bilstein-b4/
- https://workshop.bilstein.com/de/produkte/bilstein-b6/

## Grenzen
Lokale Dateien ersetzen Connector-Leseoperationen und Claude-Artefakt-/Memory-Seiten nur konzeptionell; das Original-Plugin wird nicht unverändert ausgeführt. Kein live CAD, keine echte Variantengenerierung/CAM, keine API-Verbindung oder automatische Dashboard-Publikation. Manuelle Variantenliste und fiktive Auswertung für Trade Study. Technische Zeichnungen sind schematische Demo-Unterlagen; der RFQ verwendet eine existierende Variante, sodass keine 3D-Rekonstruktion nötig ist. Keine echte technische oder kaufmännische Freigabe. Die Lieferantenangebote sind unverbindliche Marktsondierungen, kein freigegebener Vorgang.

PNG-Dateien in 08_PLM/Images sind Rasteransichten der zugehörigen Demo-Zeichnungen, keine Produktfotos.
