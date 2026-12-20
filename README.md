# HorosCode / Wahrnehmungsagent (PersonAgent)

*Stand: 20.12.2026 | Projektträger: HorosCode (Jochen Kattler, Waiblingen) | [horoscode.de](https://horoscode.de)*

## Überblick

**HorosCode / Wahrnehmungsagent** ist das Bindeglied vor der Technik – der erste explizite, konfigurierbare Skill zwischen Mensch und KI/Software. Bevor Werkzeuge, Prompts oder Benutzeroberflächen aktiv werden, erfasst ein deterministisches 4-Fragen-Onboarding die individuelle Wahrnehmungsarchitektur (Filter, Tempo, Reizschwellen, Denkfiguren) und übersetzt sie in verbindliche Interaktions- und UI-Regeln (**Wahrnehmungs-Gate vor dem ersten Tool-Zugriff**).

- **Arbeitszyklus:** `Verstehen → Übersetzen → Anwenden`
- **Fünf funktionale Denktypen:** `sensory_shield` (Reizschutz), `visual_spatial` (visuell-räumlich), `auditory_cadence` (auditiv-rhythmisch), `detail_control` (Detail-/Kontroll-Denker), `associative_focus` (sprunghaft-assoziativ)
- **Globales UI-Prinzip:** Fixierte, vollständig sichtbare Rahmen (`100vw × 100dvh`), kein Scroll-in-Scroll, nur definierte innere Panels scrollen, permanente Vogelperspektive.
- **Technische Referenzbasis:** PersonaAgent-Framework (arXiv 2025 / ACL 2026) mit personalisiertem Gedächtnis (episodisch + semantisch), Action-Modul, individuellem System-Prompt pro Nutzer und Test-Time-Alignment.

---

## Repository-Struktur

| Bereich | Datei | Inhalt |
|---|---|---|
| **Skill-Spezifikation** | [`docs/skill/wahrnehmung-skill-v1.1.md`](docs/skill/wahrnehmung-skill-v1.1.md) | Verbindliche Spezifikation `HOROSCODE_PERCEPTION_FIRST (v1.1)`: kopierbarer Skill-Block, 4-Fragen-Onboarding, Scoring-Matrix, Konfliktauflösung, Test-Time-Alignment & 8 MVP-Testfälle |
| **Architektur & Schema** | [`docs/architektur/architektur-und-schema.md`](docs/architektur/architektur-und-schema.md) | Systemarchitektur nach dem PersonaAgent-Framework, End-to-End-Datenfluss und vollständiges JSON-Schema (Draft 2020-12) für `perception_profile` (v1.0) |
| **MVP-Bauplan** | [`docs/architektur/mvp-bauplan.md`](docs/architektur/mvp-bauplan.md) | Minimaler MVP-Scope, schlanker Tech-Stack, fixiertes Viewport-Grid, CSS-Invarianten, 4-Wochen-Bauplan und Pilot-Testablauf |
| **Benachrichtigungs-UI** | [`docs/ui/ui-konzept-benachrichtigungen.md`](docs/ui/ui-konzept-benachrichtigungen.md) | Reizarme, deterministische Benachrichtigungs-Architektur: reservierter 40px-Slot, Dringlichkeitsstufen `L0`–`L3`, Ausprägung für alle 5 Denktypen & `notification_policy` |
| **Projektstand** | [`docs/projekt/projektstand.md`](docs/projekt/projektstand.md) | Öffentliche Master-Referenz: Positionierung, Geschäftstrennung, Selbstzahler-Modell, Förderorientierung (zu prüfen) und Artefakt-Übersicht |
| **Arbeits- & Fahrplan** | [`docs/projekt/orchestrationsplan.md`](docs/projekt/orchestrationsplan.md) | Öffentliche Rollenverteilung, wiederkehrende Prüfzyklen und 30-Tage-Fahrplan |
| **Schnittstellenmodell** | [`docs/projekt/vela-integration.md`](docs/projekt/vela-integration.md) | Öffentliche Übersicht zur Rollen- und Schnittstellenarchitektur (Single Point of Contact, Melde-Regeln, Guardrails) |

---

## Verbindliche Guardrails & Abgrenzungen

1. **Kein Medizinprodukt:** HorosCode / Wahrnehmungsagent ist eine rein funktionale Software-, Prompt- und UI-Konfiguration. Es werden keinerlei medizinische oder psychologische Diagnosen gestellt und keine Therapie- oder Heilversprechen abgegeben.
2. **Reizschutz (`sensory_shield`) rein funktional:** Der Profiltyp `sensory_shield` beschreibt ausschließlich technische Reizreduktion in Ausgabe und Oberfläche (ruhige Blöcke, keine Animationen, maximal eine Rückfrage pro Schritt).
3. **Strikte Geschäftstrennung:** Das Produktvorhaben Wahrnehmungsagent wird organisatorisch, technisch und buchhalterisch strikt vom bestehenden HorosCode-Dienstleistungsgeschäft getrennt geführt.
4. **Keine Förderzusagen & Faktentreue:** Genannte Förderprogramme dienen ausschließlich als unverbindliche Orientierung („zu prüfen“). Es werden keine erfundenen Zahlen, Partnerzusagen oder Rap-/Musikbezüge verwendet.
5. **Öffentlicher Sicherheitsstandard:** Dieses Repository enthält ausschließlich kuratierte, öffentlich geeignete Projektdokumentation – ohne Zugangsdaten, interne System-IDs, private Kontaktdaten, E-Mail-Entwürfe oder Drittdaten.
