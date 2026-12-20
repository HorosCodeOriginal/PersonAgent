# Schnittstellen- & Flotten-Integration: HorosCode / Wahrnehmungsagent (Öffentliche Fassung)

*Stand: 20.12.2026*

## 1. Grundprinzip: Klare Befehlskette statt unkoordinierter Meldungen
Die Integration verbindet das HorosCode-Projektteam mit der übergreifenden Arbeits- und Betriebsinfrastruktur über **einen einzigen Hauptkontakt (Single Point of Contact, SPOC)**. Es gibt keinen unkoordinierten Fan-out an alle beteiligten Einheiten, sondern klare Rollen, definierte Übergaben und strenge Guardrails.

## 2. Rollen & Zuständigkeiten

| Einheit | Rolle in der Zusammenarbeit |
|---|---|
| **HorosCode-Orchestrator** | Fachliche Steuerung von HorosCode / Wahrnehmungsagent (Positionierung, Pitch, 30-Tage-Plan, Koordination der Arbeitsstränge, Einhaltung der Projekt-Guardrails). |
| **Registry & Abnahme (SPOC)** | Führt HorosCode / Wahrnehmungsagent in der Projekt-Registry, prüft Policy-Konformität, nimmt Phasen-Übergänge ab (z. B. Validierung → MVP → bezahlter Report-Batch) und delegiert bei Bedarf lokale Prototyp-Tests. |
| **Lokaler Node-Betrieb** | Nur nach Freigabe durch die zentrale Abnahmestelle (oder bei klarer lokaler Aufgabe): dokumentiert den lokalen Entwicklungsstand, unterstützt lokale Prototyp- und Umgebungstests auf dem lokalen Windows-Entwicklungsrechner und meldet lokale Blocker strukturiert zurück. |
| **Sprach- & Stimm-Schnittstelle** | Nur anlassbezogen für Sprach- und Ausgabefragen: Stimmprofil und Sprachmodi (`STILL`/`HORCH`/`SPRECH`) für das Denktyp-Profil **Auditiver / rhythmischer Denker (`auditory_cadence`)** (klare Schritt- und Taktfolgen, Sprachausgabe) sowie optional die gesprochene Fassung des 80-Sekunden-Pitch-Skripts – strikt innerhalb der definierten Vollmachtsgrenzen und ohne Musikbezüge. |

## 3. Informationsfluss & Melde-Regeln (Was wird wann gemeldet?)

### A. Wöchentliche Statusmeldung (automatisiert, leise)
- **Auslöser:** Wöchentlicher Check-in (freitags ca. 14:00 Uhr MEZ).
- **Empfänger:** Zentrale Abnahmestelle (SPOC), rein informativ und nicht-störend.
- **Inhalt (max. 5 Zeilen):** Aktuelle Phase (Woche 1–4), erledigte Meilensteine, offene Blocker, nächste 3 Schwerpunkte, Verweis auf `docs/projekt/projektstand.md`.

### B. Phasen-Übergang & Abnahme (ereignisbezogen, aktiv)
- **Auslöser:** Abschluss einer Projektphase (z. B. Ende Woche 1 Förder-/Konto-Klärung, Abschluss der 5–10 Pilot-Sessions, Go/No-Go für MVP oder ersten bezahlten 49-€-Report-Batch).
- **Empfänger:** Zentrale Abnahmestelle (SPOC), aktiv bei benötigter Policy-Prüfung, Abnahme oder Delegierung lokaler Tests.
- **Inhalt:** Kurzbericht + konkrete Abnahme- oder Delegierungsfrage.

### C. Lokale Entwicklungs- und Testaufgaben
- **Auslöser:** Sobald der Prototyp auf dem lokalen Entwicklungsrechner getestet oder im lokalen Status vermerkt werden soll.
- **Weg:** HorosCode-Orchestrator meldet Bedarf an den SPOC → SPOC delegiert an den lokalen Node-Betrieb → Ergebnis fließt zurück in `docs/projekt/projektstand.md`.

### D. Sprachausgabe & Stimmprofil (anlassbezogen)
- **Auslöser:** Erst wenn der Prototyp Sprachausgabe für `auditory_cadence` testet oder das 80-Sekunden-Pitch-Video eingesprochen werden soll.
- **Weg:** Gezielte, einmalige Abstimmung mit der Sprach-Schnittstelle (unter Beachtung der Modi `STILL`/`HORCH`/`SPRECH` und der Vollmachtsgrenzen).

## 4. Verbindliche Guardrails für alle Schnittstellen
- **Geschäftstrennung:** HorosCode Dienstleistung (ca. 5–10 Abo-Kunden) und das neue Produktvorhaben Wahrnehmungsagent bleiben in jeder Meldung strikt getrennt.
- **Kein Medizinprodukt:** Keine Diagnosen, keine Therapie- oder Heilversprechen – reine technische Beschreibung, Übersetzung und Konfiguration; `sensory_shield` ausschließlich funktional als Reizschutz.
- **Keine Förderzusagen:** Alle Förderwege (First Step Advance! Fellbach, Gründerbank Stuttgart, 2027er Wettbewerbe) bleiben als „zu prüfen“ markiert.
- **Datenschutz & Faktentreue:** Keine Drittdaten ohne Einverständnis, keine internen System-IDs oder Rechnernamen in öffentlichen Dokumenten, keine erfundenen Zahlen oder Partnerzusagen, keine Rap- oder Musikbezüge.
