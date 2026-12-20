# Projektstand & Master-Referenz: HorosCode / Wahrnehmungsagent (Öffentliche Fassung)

*Stand: 20.12.2026*

## 1. Gründer & Unternehmen
- **Inhaber:** Jochen Kattler, Waiblingen, Kleingewerbe, `horoscode.de`
- **Hintergrund:** IT-Praxis seit dem 11. Lebensjahr.
- **Erfahrungsanker:** Eigene Praxiserfahrung mit auditiver Reizverarbeitung und Reizüberflutung – als sachlicher Erfahrungsanker für reizarme Software- und KI-Schnittstellen, ausdrücklich kein Medizinprodukt und keine Therapiegeschichte.

## 2. Geschärfte Kernidee
- **Positionierung:** HorosCode ist das Bindeglied vor der Technik – der erste explizite Skill zwischen Mensch und KI/Technik für Coder, Creator und Menschen mit besonderem Bedarf an strukturierter, reizarmer Technikinteraktion.
- **Mechanik:** Individuelle Wahrnehmungsarchitektur (Filter, Tempo, Reizschwellen, Denkfiguren) wird über gezielte Anfangsfragen erfasst und als konfigurierbarer erster Skill gesetzt. „Vibe Coding“ wird explizit und konfigurierbar.
- **Zentrales Lösungsziel & globale Regel (Wahrnehmungs-Gate vor dem ersten Tool-Zugriff):** Bevor der erste Zugriff auf Werkzeuge oder KI-Aktionen stattfindet, greift verbindlich das Wahrnehmungs-Gate – kein Tool-Aufruf startet ohne geladenes oder erfasstes Wahrnehmungsprofil. In der frühen Einzeltestphase dient das Reizschutz-Referenzprofil (`sensory_shield`) als verbindliche Testbasis für das gesamte Vorhaben.
- **Drei Stufen:** Verstehen → Übersetzen → Anwenden.
- **UI-Prinzip (Nutzenversprechen):** Fixierte, vollständig sichtbare Rahmen; kein Scroll-in-Scroll; nur definierte innere Panels scrollen; Vogelperspektive bleibt erhalten. Die Technik stellt von Anfang an die richtigen Fragen und liefert die passende Struktur – Selbstfindungsphasen vor sich selbst und vor der Technik werden vermieden oder verkürzt.
- **Technische Basis:** PersonaAgent-Framework (arXiv 2025 / ACL 2026) mit personalisiertem Gedächtnis (episodisch + semantisch), Action-Modul, einzigartigem System-Prompt pro Nutzer und Test-Time-Alignment.

## 3. Klare Trennung zweier Geschäfte
1. **HorosCode Dienstleistung:** Bestehendes Abo-Geschäft mit ca. 5–10 Kunden (Cashflow-Motor).
2. **Wahrnehmungsagent (Arbeitstitel):** Neues Produktvorhaben. Fördermittel, Kosten und Erlöse strikt getrennt vom Dienstleistungsgeschäft buchen.

## 4. Zahlungsmodell & Unit Economics (Selbstzahler-Kern)
- **Wahrnehmungsprofil-Report:** 49 € (Filter + Akquisefinanzierung)
- **Kern-Abo:** 14 €/Monat oder 120 €/Jahr
- **Begleitetes Abo:** 89 €/Monat (inkl. kurzem Gespräch)
- **Spätere Phasen:** B2B2C und institutionelle Wege erst nach bewiesenem Selbstzahler-Kern.
- **Unit Economics:** Bei ~10 % Churn liegt der LTV bei ~150 € → CAC muss unter ~50 € bleiben. Jahresabo und bezahlter 49-€-Report sind die zentralen Hebel gegen Churn und zur Akquisefinanzierung.

## 5. Förderwege (Orientierung, alle „zu prüfen“, keine Zusage)
- **First Step Advance! Fellbach:** Mikrokredit-Programm bis 9.000 €, kleiner Topf (~11 Kredite), laufend. Standortkriterium Fellbach ist entscheidend (`digiTAL` Coworking als möglicher Türöffner). Eignung bei bestehendem Kleingewerbe (Framing als eigenständiges neues Produktvorhaben) ist im Erstgespräch mit der Wirtschaftsförderung Fellbach zu prüfen.
- **Gründerbank Stuttgart:** Gründerkonto und Erstberatung zur sauberen finanziellen Trennung des Produktvorhabens (zu prüfen).
- **Gründerländ-Preis & START-UP & GROW REMS-MURR:** 2026er Runden abgeschlossen → nächste Zyklen 2027 als Option im Blick behalten (zu prüfen).
- **AOK / Innovationsfonds (G-BA):** Perspektivische Option erst nach bewiesenem Selbstzahler-Kern und ggf. mit Partnern sehr vorsichtig zu prüfen.

## 6. Verbindliche Guardrails
- Keine Diagnosen, keine Therapie- oder Heilversprechen, kein Medizinprodukt (rein funktionale Beschreibung, Übersetzung und Konfiguration).
- `sensory_shield` wird ausschließlich funktional als **Reizschutz** beschrieben.
- Keine Förderzusagen; alle Förderwege als „zu prüfen“ führen.
- Keine Drittdaten ohne Einverständnis; keine privaten Kontaktdaten oder internen Notizen im öffentlichen Repository.
- Keine erfundenen Zahlen oder Partnerzusagen.
- Keine Rap- oder Musikbezüge.

## 7. Öffentliche Dokumentations-Artefakte im Repository
- `README.md` — Projektüberblick, Ordnerstruktur und verbindliche Guardrails
- `docs/skill/wahrnehmung-skill-v1.1.md` — Spezifikation „Wahrnehmung als erster Skill“ (v1.1) inkl. kopierbarem Skill-Block, Scoring-Matrix, Konfliktauflösung & 8 MVP-Testfällen *(Nachtrag 20.12.2026)*
- `docs/architektur/architektur-und-schema.md` — Systemarchitektur (PersonaAgent-Framework) & JSON-Schema für `perception_profile` (v1.0) *(Nachtrag 20.12.2026)*
- `docs/architektur/mvp-bauplan.md` — MVP-Bauplan (Scope, Tech-Stack, fixiertes Viewport-Grid, CSS-Invarianten & Pilot-Testablauf) *(Nachtrag 20.12.2026)*
- `docs/ui/ui-konzept-benachrichtigungen.md` — UI-Konzept für reizarme, deterministische Benachrichtigungen (40px-Slot, `L0`–`L3`, `notification_policy`) *(Nachtrag 20.12.2026)*
- `docs/projekt/projektstand.md` — Diese öffentliche Master-Referenz
- `docs/projekt/orchestrationsplan.md` — Öffentliche Arbeitsstruktur & 30-Tage-Fahrplan
- `docs/projekt/vela-integration.md` — Öffentliche Schnittstellen- und Rollenübersicht

*Hinweis: Interne Arbeitsunterlagen (z. B. Korrespondenz, interne Gesprächsnotizen und Kontaktdaten) werden bewusst außerhalb dieses öffentlichen Repositories geführt.*
