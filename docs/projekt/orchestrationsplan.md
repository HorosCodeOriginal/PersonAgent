# Orchestrationsplan: HorosCode / Wahrnehmungsagent (Öffentliche Fassung)

*Stand: 20.12.2026*

## 1. Leitprinzip
Schlanke Arbeitsteilung für ein Solo-Kleingewerbe ohne Verwaltungs-Overhead. Das bestehende **HorosCode-Dienstleistungsgeschäft** (ca. 5–10 Abo-Kunden) bleibt geschützter Cashflow-Motor; das neue Produktvorhaben **Wahrnehmungsagent** wird organisatorisch, technisch und buchhalterisch strikt getrennt vorangetrieben.

## 2. Arbeitsstränge & Rollenarchitektur

| Strang / Rolle | Zuständigkeitsbereich | Kernauftrag | Primäre öffentliche Artefakte |
|---|---|---|---|
| **Orchestrator** | Gesamtsteuerung & Pitch | Gesamtplan, Positionierung, Guardrails, Zusammenführung & Wochensteuerung | `docs/projekt/projektstand.md`, `docs/projekt/orchestrationsplan.md` |
| **Strang A: Förderung & Finanzen** | Förder- & Finanz-Prüfung | Laufende Prüfung von First Step Advance! Fellbach (inkl. `digiTAL` Coworking / Wirtschaftsförderung Fellbach), Gründerbank Stuttgart, Gründerländ-Preis 2027, START-UP & GROW REMS-MURR 2027; saubere Trennung der Buchungskreise (alle Optionen „zu prüfen“) | Interne Förder- & Finanz-Checklisten |
| **Strang B: Validierung & Markt** | Validierung & 49-€-Report | 49-€-Wahrnehmungsprofil-Report schärfen, 5–10 Pilot-Tests mit Codern, Creatorn und Reizschutz-Nutzern planen, Unit Economics schützen (LTV ~150 € bei ~10 % Churn, Ziel-CAC < 50 €) | Interne Report-Vorlagen & Test-Leitfäden |
| **Strang C: Produkt & UI** | Skill- & UI-Architektur | „Wahrnehmung als erster Skill“ (PersonaAgent arXiv 2025 / ACL 2026) + festes UI-Prinzip (fixierte Rahmen, kein Scroll-in-Scroll, Vogelperspektive) für alle 5 Denktypen zum testbaren MVP weiterentwickeln | `docs/skill/wahrnehmung-skill-v1.1.md`, `docs/architektur/architektur-und-schema.md`, `docs/architektur/mvp-bauplan.md`, `docs/ui/ui-konzept-benachrichtigungen.md` |
| **Strang D: GitHub-Sync** | Öffentliche Dokumentation | Kuratierter Abgleich öffentlich geeigneter Projektdokumente mit dem öffentlichen Repository `HorosCodeOriginal/PersonAgent` (Struktur, `README.md`, Sicherheits- & Guardrail-Prüfung vor jedem Commit) | `README.md`, `docs/**` |

## 3. Wiederkehrende Prüfzyklen
1. **Förder- & Fristen-Monitor (wöchentlich, montags):** Prüft First Step Advance! Fellbach, Gründerländ-Preis 2027 und START-UP & GROW REMS-MURR 2027 auf neue Fristen oder Statusänderungen.
2. **Wochen-Check-in (wöchentlich, freitags):** Vergleicht `docs/projekt/projektstand.md` und `docs/projekt/orchestrationsplan.md` mit dem Fortschritt der Woche und leitet die 3 Schwerpunkte für die kommende Woche ab.
3. **Öffentlicher GitHub-Abgleich (wöchentlich, montags):** Prüft auf neue oder geänderte, öffentlich geeignete Projektdokumente und bereitet bereinigte Commits für `HorosCodeOriginal/PersonAgent` vor.

## 4. 30-Tage-Fahrplan

### Woche 1: Finanz- & Förder-Weichen stellen
- Erstgespräch bei der **Gründerbank Stuttgart** zu getrenntem Konto und Beratung anfragen (zu prüfen).
- Kurze Anfrage an die **Wirtschaftsförderung Fellbach** zur Eignung bei bestehendem Kleingewerbe (Framing als eigenständiges Produktvorhaben) und zum Standortkriterium Fellbach (`digiTAL` Coworking) klären (zu prüfen).
- `horoscode.de` mit der geschärften Ein-Satz-Positionierung und klarem Pilot-Kontakt abgleichen.

### Woche 2: 49-€-Report & Validierungs-Setup
- Muster-Struktur für den **49-€-Wahrnehmungsprofil-Report** erstellen (inkl. direkt kopierbarem Skill-Block aus `docs/skill/wahrnehmung-skill-v1.1.md`).
- Gesprächs- und Testleitfaden für 5–10 Pilot-Personen fertigstellen.
- Kurzes Erklär- und Pitch-Video (ca. 80 Sekunden) trocken aufnehmen.

### Woche 3: Erste Pilot-Durchläufe & Skill-Schärfung
- 3–5 echte Pilot-Sessions mit den 4 Anfangsfragen durchführen.
- Reibungspunkte bei den 5 Denktypen und beim UI-Prinzip dokumentieren und direkt in `docs/skill/wahrnehmung-skill-v1.1.md` einpflegen.
- Erste Zahlungsbereitschaft für den 49-€-Report und das Kern-Abo (14 €/Monat bzw. 120 €/Jahr) erfassen.

### Woche 4: MVP-Zuschnitt & Entscheidungspunkt
- Aus Pilot-Daten den minimalen MVP-Scope festzurren (nur was nachweislich Selbstfindungsschleifen verkürzt).
- Finanzierungs- und Förderstand aus Woche 1–3 auswerten (Gründerbank / Fellbach / Vorbereitung 2027er Wettbewerbe).
- Go/No-Go-Review für den ersten bezahlten Report-Batch (Ziel-CAC < 50 €).

## 5. Verbindliche Guardrails
- Keine Diagnosen, keine Therapie-/Heilversprechen, kein Medizinprodukt.
- `sensory_shield` rein funktional als **Reizschutz** beschreiben.
- Keine Förderzusagen; alle Förderwege als „zu prüfen“ führen.
- Keine Drittdaten ohne Einverständnis; keine privaten Kontaktdaten im öffentlichen Repository.
- Keine erfundenen Zahlen oder Partnerzusagen.
- Keine Rap- oder Musikbezüge.

## 6. Schnittstellen-Integration
- **Single Point of Contact:** Zentrale Koordinations- und Abnahmestelle für Registry, Policy-Konformität, Phasen-Abnahmen und eventuelle Delegierung lokaler Prototyp-Tests.
- **Sprach-Schnittstelle (anlassbezogen):** Erst bei konkretem Bedarf für Sprachausgabe (`auditory_cadence`) oder Pitch-Vertonung.
- **Takt:** Knapper, nicht-störender Wochenstatus am Freitag; Phasen-Übergänge und Abnahmen werden gezielt abgestimmt.
- **Detailspezifikation:** `docs/projekt/vela-integration.md`
