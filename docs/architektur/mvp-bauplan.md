# MVP-Bauplan: HorosCode / Wahrnehmungsagent

*Stand: 20.12.2026 | Jochen Kattler, HorosCode (Kleingewerbe), Waiblingen | horoscode.de*  
*Referenzen: `docs/projekt/projektstand.md`, `docs/skill/wahrnehmung-skill-v1.1.md` (v1.1, einzige verbindliche Basis)*  
*Architekturbasis: PersonaAgent-Framework (arXiv 2025 / ACL 2026)*

---

## Zweck dieses Bauplans

Dieser Bauplan definiert den kleinsten sinnvoll testbaren MVP für den **HorosCode Wahrnehmungsagenten** (Arbeitstitel). Ziel ist es, „Wahrnehmung als ersten Skill“ (`HOROSCODE_PERCEPTION_FIRST`) als eigenständige, reproduzierbare Web-Anwendung mit fixiertem UI-Rahmen und profilgesteuertem Agenten-Verhalten bis zur Pilotreife mit frühen Nutzern (Coder, Creator, Betroffene) umzusetzen – wartbar durch einen Einzelgründer und strikt getrennt vom bestehenden HorosCode-Dienstleistungsgeschäft.

---

## 1. MVP-Scope & Abgrenzung

### 1.1 Zwingender MVP-Umfang (In-Scope)

Der erste testbare MVP bildet exakt den vollständigen Kernzyklus **Verstehen → Übersetzen → Anwenden** ab:

| Stufe | Verbindlicher MVP-Baustein | Konkrete Funktion im MVP |
|---|---|---|
| **1. Verstehen** | **4-Fragen-Onboarding** | Erfasst bei neuem Nutzer (oder Profil-Reset) genau die vier definierten Fragen aus `wahrnehmung-skill-v1.1.md`: (1) Reiz- & Strukturfilter, (2) primäre Denkfigur, (3) Rückfrage-Takt, (4) Kontrolltiefe. Keine offenen Freitext-Romane, klare strukturierte Auswahl + optional kurze Ergänzung. |
| **2. Übersetzen** | **`perception_profile`-Persistenz** | Deterministische Ableitung eines kompakten, JSON-serialisierbaren und jederzeit vom Nutzer einseh- sowie editierbaren Profils (ein Primärtyp + optional ein Sekundärtyp + konkrete Interaktions- und UI-Parameter). Dauerhafte Speicherung im semantischen Gedächtnis des Nutzers. |
| **3. Anwenden** | **Alle 5 Denktypen** | Vollständige, testbare Unterstützung von `sensory_shield` (Reizschutz), `visual_spatial` (visuell-räumlich), `auditory_cadence` (auditiv-rhythmisch), `detail_control` (Detail-/Kontroll-Fokus) und `associative_focus` (sprunghaft-assoziativ) – sowohl im generierten System-Prompt als auch in der UI-Konfiguration. |
| **3. Anwenden** | **Fixierter UI-Rahmen** | Strikte Umsetzung aller globalen UI-Invarianten: vollständig sichtbarer Rahmen im Viewport, kein Scroll-in-Scroll, ausschließlich definierte innere Panels scrollen, permanente Vogelperspektive, vorhersehbare Geometrie ohne Layout-Sprünge. |
| **3. Anwenden** | **Test-Time-Alignment (Laufzeit-Korrektur)** | Reibungssignale (über Schnell-Buttons wie *„Zu viel auf einmal“*, *„Zu ungenau“*, *„Überblick verloren“* oder im Chat) aktualisieren zuerst das aktive `perception_profile`, protokollieren das Ereignis im episodischen Gedächtnis, bestätigen die Regeländerung in exakt einem Satz und setzen erst danach die Aufgabe fort. |
| **Validierung** | **Profil- & Skill-Export (Brücke zum 49-€-Report)** | Generierung eines strukturierten Markdown-/PDF-Exports aus dem aktiven `perception_profile` inklusive kopierbarem `HOROSCODE_PERCEPTION_FIRST`-System-Prompt und konkreten UI-/Workflow-Regeln. |

### 1.2 Bewusste Abgrenzung (Out-of-Scope für MVP v1)

Folgende Themen bleiben im ersten MVP **bewusst draußen**, um Scope-Explosion und regulatorische Risiken zu vermeiden:

- **Keine B2B2C-Mandantenfähigkeit** (keine Team-Admin-Konsolen, SSO/SAML, Rollen-Hierarchien oder Unternehmens-Lizenzen).
- **Keine Kassen-, G-BA-/Innovationsfonds- oder Gesundheitsdaten-Integrationen** (keine medizinischen Schnittstellen, keine klinischen Fragebögen, keine ePA-/DiGA-Logik).
- **Keine tiefen Drittsystem-Integrationen** (kein IDE-Plugin, kein GitHub-Write-Access, kein Slack-/Jira-/Notion-Sync – im MVP reicht Copy/Export des generierten Skills und ein eigenständiger Arbeitsbereich).
- **Kein eigenes Modell-Finetuning** (Personalisierung erfolgt strikt über System-Prompt-Kompilierung, episodisches/semantisches Gedächtnis und Test-Time-Alignment nach PersonaAgent).
- **Keine nativen Mobile-Apps** (Desktop-First-Web-App mit definiertem Mindest-Viewport ab 1024 × 640 px, da die Vogelperspektive und das Rahmen-Raster primär für produktive Arbeitsplätze gedacht sind).
- **Kein komplexes Billing-Portal im Kern-MVP** (der 49-€-Wahrnehmungsprofil-Report wird zunächst über einen einfachen externen Checkout-Link / manuelle Rechnungsstellung im Kleingewerbe abgewickelt; automatisierte Abo-Verwaltung für 14 €/Monat, 120 €/Jahr bzw. 89 €/Monat folgt erst nach validierter Pilotphase).

### 1.3 Strikte Trennung zum HorosCode-Dienstleistungsgeschäft

Das bestehende **HorosCode-Dienstleistungsgeschäft** (ca. 5–10 Abo-Kunden) ist der Cashflow-Motor und darf durch den Produktbau nicht beeinträchtigt werden. Für den **Wahrnehmungsagenten** gelten ab Tag 1 folgende Trennungsregeln:

1. **Buchhalterische & finanzielle Trennung:** Eigener Kosten- und Erlöskreis (getrennte Belegablage, Perspektive auf separates Geschäftskonto / Gründerkonto – Gespräch mit Gründerbank Stuttgart ist zu führen, ohne Vorgriff auf Zusagen). Etwaige künftige Fördermittel (alle Förderwege derzeit „zu prüfen“, keine Zusage) werden strikt produktbezogen gebucht.
2. **Technische Trennung:** Eigenes Git-Repository, eigene Datenbank, eigene Subdomain bzw. eigenständige Deployment-Umgebung (z. B. getrennte App-Instanz neben `horoscode.de`), keine gemeinsamen Kundendatenbanken mit dem Dienstleistungsgeschäft.
3. **Zeitliche & operative Trennung:** Feste Wochen-Zeitfenster für den MVP-Bau, sodass laufende Kunden-SLAs aus dem Dienstleistungsgeschäft unberührt bleiben.
4. **Kommunikative Trennung:** Der Wahrnehmungsagent tritt als klar abgegrenztes Produktvorhaben mit eigenem Funktionsumfang und eigenständigen Nutzungsbedingungen auf.

---

## 2. Schlanker Tech-Stack & Komponenten-Schnitt (Einzelgründer-Architektur)

### 2.1 Leitprinzipien

- **Ein-Repository-Monolith statt Microservices:** Ein einziges TypeScript-Repository (Frontend + API-Routen) hält Build, Deployment und Typisierung zwischen UI, Profilschema und LLM-Orchestrator synchron.
- **Strikte Typisierung als Sicherheitsnetz:** Gemeinsame Zod-/TypeScript-Schemas für `perception_profile`, episodische Ereignisse und Action-Modul-Anweisungen verhindern implizite Zustände.
- **Provider-Unabhängigkeit:** Der LLM-Client spricht über eine schlanke interne Schnittstelle (OpenAI-kompatible Chat-API / austauschbarer Adapter), damit Modelle ohne Architekturumbau gewechselt werden können.
- **Geringe Fixkosten & einfache Wiederherstellbarkeit:** Standard-SQL-Datenbank (SQLite im lokalen Prototyp / Postgres via schlankem Hosting im Pilottest), täglicher Dump, keine teure Spezial-Infrastruktur.

### 2.2 Konkrete Stack-Empfehlung

| Schicht | Empfohlene Technologie | Begründung für Einzelgründer-MVP |
|---|---|---|
| **Frontend & UI-Shell** | **Next.js (App Router) oder Vite + React + TypeScript** | Komponente-für-Komponente typisiert, schnelles Prototyping, natives CSS Grid ohne schwere UI-Frameworks, die eigene Scroll-Container einschleusen. |
| **Styling & Layout** | **Tailwind CSS + explizite CSS-Grid-Shell-Regeln** | Volle Kontrolle über `100dvh`, `min-height: 0`, `overflow: hidden` und deterministische Abstände ohne versteckte Framework-Wrapper. |
| **Backend / API** | **Next.js Route Handlers (oder Hono auf Node.js) + Zod** | Keine separate Backend-Codebasis nötig; strikte Validierung aller Profil- und Alignment-Payloads. |
| **Persistenz (Gedächtnis)** | **SQLite (lokal/Pilot) → PostgreSQL (bei Bedarf via Drizzle ORM)** | Tabellen für `users`, `perception_profiles` (semantisch), `alignment_episodes` (episodisch), `sessions`, `messages`, `parked_ideas`. |
| **LLM-Orchestrator** | **Schlanker TypeScript-Service mit Streaming (SSE)** | Kompiliert pro Request den einzigartigen System-Prompt, steuert strukturierte UI-Metadaten (Action-Modul) und verarbeitet Test-Time-Alignment-Signale. |
| **Auth (Pilotphase)** | **Magic-Link oder Einladungs-Code pro Pilotnutzer** | Minimaler Reibungsverlust im 30-Minuten-Pilottest; keine Passwort-Komplexität und keine Speicherung sensibler Drittdaten. |
| **Report-Export (49 €)** | **Server-seitiger Markdown- & Print-to-PDF-Renderer** | Erzeugt aus dem gespeicherten `perception_profile` deterministisch den formatierten Wahrnehmungsprofil-Report + kopierbaren Skill-Block. |

### 2.3 Komponenten-Schnitt nach PersonaAgent-Prinzip

Die Architektur bildet die vier Kernbausteine des **PersonaAgent-Frameworks (arXiv 2025 / ACL 2026)** direkt als überschaubare Module ab:

```text
[Nutzer / UI-Shell]
   │  (1) Onboarding-Antworten / Arbeitsaufgabe / Reibungssignal
   ▼
┌──────────────────────────────────────────────────────────────────────┐
│  ORCHESTRATOR (API-Layer)                                            │
│                                                                      │
│  ┌─────────────────────────┐     ┌────────────────────────────────┐  │
│  │ Semantisches Gedächtnis │     │ Episodisches Gedächtnis        │  │
│  │ • perception_profile    │     │ • Letzte Reibungsereignisse    │  │
│  │ • Primär-/Sekundärtyp   │     │ • Bestätigte Regelanpassungen  │  │
│  │ • Stabile Arbeitsregeln │     │ • Kontext-Auslöser (Zeitstempel│  │
│  └───────────┬─────────────┘     └───────────────┬────────────────┘  │
│              └──────────────────┬────────────────┘                   │
│                                 ▼                                    │
│                  ┌──────────────────────────────┐                    │
│                  │   System-Prompt-Compiler     │                    │
│                  │  HOROSCODE_PERCEPTION_FIRST  │                    │
│                  │  + Profil-Constraints        │                    │
│                  │  + Top-N episodische Regeln  │                    │
│                  │  + Guardrail-Kern (fix)      │                    │
│                  └──────────────┬───────────────┘                    │
│                                 ▼                                    │
│                  ┌──────────────────────────────┐                    │
│                  │  LLM-Aufruf + Action-Modul   │                    │
│                  │  • Antworttext im Profilstil │                    │
│                  │  • UI-Direktiven (Panels,    │                    │
│                  │    Fokus, Park-Slot, Diffs)  │                    │
│                  └──────────────┬───────────────┘                    │
│                                 │                                    │
│        [Bei Reibungssignal] ────┴──► Test-Time-Alignment-Handler     │
│        1. Profil-Delta berechnen & speichern (semantisch)            │
│        2. Vorfall protokollieren (episodisch)                        │
│        3. 1-Satz-Bestätigung + UI sofort aktualisieren               │
└──────────────────────────────────────────────────────────────────────┘
```

**Kern-Schnittstellen (Datenmodell-Übersicht):**
- **`perception_profile` (Semantisches Gedächtnis):**
  - `primary_type`: `"sensory_shield" | "visual_spatial" | "auditory_cadence" | "detail_control" | "associative_focus"`
  - `secondary_type`: optional einer der 5 Typen
  - `parameters`: `max_questions_per_turn` (z. B. `1` bei `sensory_shield`), `density` (`low | medium | high`), `output_structure` (`blocks | diagram | cadence | diff_spec | single_focus`), `control_depth` (`summary | full_trace`), `tts_ready` (`boolean`)
  - `custom_rules`: Array kurzer, expliziter Nutzerregeln aus Test-Time-Alignment (z. B. *„Maximal 3 Aufzählungspunkte pro Schritt“*)
- **`alignment_episode` (Episodisches Gedächtnis):**
  - `timestamp`, `trigger` (z. B. `too_much_at_once`, `too_vague`, `lost_overview`, `free_feedback`), `applied_delta`, `confirmation_sentence`.
- **Action-Modul:**
  - Übersetzt `perception_profile` und Antwort-Metadaten deterministisch in UI-Zustände: welches rechte Kontext-Panel aktiv ist, ob Diagramm-/Diff-/Park-Slot-Daten gerendert werden, ob Progressive Disclosure aktiviert ist und ob Audio-/Schritt-Fokus eingeblendet wird.

---

## 3. UI-Layout-Raster & Invarianten-Checkliste

### 3.1 Fixiertes Viewport-Grid (Permanente Vogelperspektive)

Die gesamte Anwendung lebt in genau einem unverrückbaren Viewport-Rahmen (`100vw × 100dvh`). Es gibt **keinen Dokument-Scrollbalken** und **niemals verschachtelte Scroll-Container**.

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP-BAR / VOGELPERSPEKTIVE (fix: 56px)                                       │
│ [HorosCode Logo] │ Aktives Profil: [Typ + Sekundär] │ Phase: Verstehen/…     │
│ [Profil editieren] [Reibung melden: Zu viel | Zu ungenau | Überblick weg]    │
├──────────────────┬───────────────────────────────────┬───────────────────────┤
│ LINKER ANKER     │ HAUPT-ARBEITSBEREICH (1fr)        │ KONTEXT-PANEL         │
│ (fix: 240px)     │                                   │ (fix: 300–340px,      │
│                  │ ┌───────────────────────────────┐ │  profilabhängig)      │
│ • Struktur /     │ │ EINZIGE INNERE SCROLL-ZONE    │ │                       │
│   Aufgaben-Map   │ │ (overflow-y: auto;            │ │ Inhalt richtet sich   │
│ • Aktive Regeln  │ │  overscroll-behavior: contain)│ │ nach aktivem Denktyp: │
│   (kompakt)      │ │                               │ │ • Ruhe-/Status-Rahmen │
│ • Schnellwechsel │ │ Konversation / Arbeits-Output │ │ • Struktur-Diagramm   │
│   Denktyp (Demo/ │ │ im exakten Profil-Format      │ │ • Schritt-Taktleiste  │
│   Test)          │ │                               │ │ • Diff / Log / Tests  │
│ • Export (49-€-  │ └───────────────────────────────┘ │ • Park-Slot (Ideen)   │
│   Report-Vorsch.)├───────────────────────────────────┤                       │
│                  │ EINGABEZONE (fix: auto, max 140px)│ (Nur 1 eigene, klar   │
│ (kein Scroll-in- │ [Eingabefeld]  [Senden]           │  abgegrenzte Liste    │
│  Scroll; kompakt)│ [Kontext-Hinweis: 1 Frage / Takt] │  ohne Unter-Scrolls)  │
└──────────────────┴───────────────────────────────────┴───────────────────────┘
```

### 3.2 Profilabhängige Panel-Belegung der 5 Denktypen

| Denktyp-ID | Haupt-Arbeitsbereich | Rechtes Kontext-Panel | Besondere UI-Regeln |
|---|---|---|---|
| **`sensory_shield`** (Reizschutz) | Kurze, klar getrennte Blöcke (Fakten / Optionen / nächste Aktion); max. 1 Rückfrage. | **Ruhe- & Filter-Monitor** (optional ausblendbar auf reine Statusleiste, damit Bildfläche maximal ruhig bleibt). | Konstante Hintergrundschicht, 0 Animationen/Transitions, reduzierte Elementdichte, hoher Kontrast. |
| **`visual_spatial`** (Visuell-räumlich) | Gesamtstruktur vor Detail; räumlich gegliederte Modulblöcke; eingebettete Mermaid-/Node-Skizzen. | **Struktur- & Abhängigkeitskarte** (Input → Verarbeitung → Output, Ebenen-Übersicht). | Großzügige, konsistente Abstände; eindeutige räumliche Gruppierung zusammengehöriger Module. |
| **`auditory_cadence`** (Auditiv-rhythmisch) | Nummerierte Schrittfolgen („Erstens – Zweitens – Drittens“), sprechbare Sätze, klare Übergänge. | **Takt- & Schritt-Fokus** (aktueller Schritt hervorgehoben + optional Web-Speech-Vorlese-Button). | Visuell ruhige Sequenzführung; ein klarer Fokus-Indikator entlang der Schritte. |
| **`detail_control`** (Detail- / Kontroll-Denker) | Explizite Annahmen, Typen, Prüfkriterien, keine vagen Zusammenfassungen. | **Diff-, Log- & Prüf-Panel** (aktiver Prompt-Diff, Profil-JSON, Alignment-Log, Check-Status). | Transparente Statusanzeigen; deterministische Bedienpfade ohne versteckte Automatismen. |
| **`associative_focus`** (Sprunghaft-assoziativ) | Exakt **ein** aktiver Kernfokus; Sekundärdetails nur auf Klick (Progressive Disclosure, ohne Layout-Sprung). | **Fester Park-Slot** (1-Klick-Erfassung für Nebenideen, die gesichert werden, ohne den Hauptfokus zu verlassen). | Kurze Checkpoints gegen Verzettelung; Hauptbereich bleibt strikt auf eine Aufgabe begrenzt. |

### 3.3 Verbindliche CSS- & Layout-Regeln gegen Scroll-in-Scroll und Layout-Sprünge

Diese Regeln sind als unveränderliche Shell-Basis im Frontend-Code zu verankern:

```css
/* 1. Root sperrt Dokument-Scroll vollständig */
html, body, #app-root {
  height: 100dvh;
  width: 100vw;
  margin: 0;
  overflow: hidden;
}

/* 2. Äußeres Anwendungs-Grid mit fixierten Tracks */
.app-shell {
  display: grid;
  height: 100dvh;
  grid-template-rows: 56px minmax(0, 1fr);
  grid-template-columns: 240px minmax(0, 1fr) 320px;
  overflow: hidden;
}

/* 3. Jede Grid-Zelle erzwingt min-height: 0, damit Kinder nicht den Rahmen sprengen */
.app-shell > * {
  min-height: 0;
  min-width: 0;
}

/* 4. Ausschließlich explizit markierte innere Panels dürfen vertikal scrollen */
.scroll-panel {
  overflow-y: auto;
  overflow-x: hidden;
  overscroll-behavior: contain;
  scrollbar-gutter: stable; /* Verhindert horizontale Sprünge bei Scrollbalken */
}

/* 5. Verbot von Scroll-in-Scroll: Kinder eines Scroll-Panels dürfen nicht selbst scrollen */
.scroll-panel .scroll-panel,
.scroll-panel [data-scrollable="true"] {
  overflow: visible !important;
  max-height: none !important;
}

/* 6. Reizschutz-Modus: keine Animationen, keine Transitions */
[data-profile="sensory_shield"] * {
  animation: none !important;
  transition: none !important;
}
```

### 3.4 UI-Invarianten-Abnahmecheckliste (Go / No-Go)

Vor jedem internen Review und vor jedem Nutzertest müssen **alle** Punkte bestanden sein:

- [ ] **Rahmen-Stabilität:** Bei `1280×720` und `1440×900` ist der gesamte äußere Rahmen zu 100 % sichtbar; `document.documentElement.scrollHeight === window.innerHeight`.
- [ ] **Null Scroll-in-Scroll:** Kein einziger DOM-Knoten innerhalb eines `.scroll-panel` erzeugt einen zweiten vertikalen oder horizontalen Scrollbalken (auch nicht bei langen Code-Blöcken, Tabellen oder aufgeklappten Details).
- [ ] **Permanente Vogelperspektive:** Top-Bar (aktives Profil, aktuelle Stufe, Reibungs-Buttons) und linker Strukturanker bleiben beim Scrollen im Haupt-Arbeitsbereich unverrückt sichtbar.
- [ ] **Keine Layout-Sprünge (CLS = 0):** Beim Nachladen von Antworten, beim Streaming, beim Aufklappen von Progressive-Disclosure-Blöcken und beim Wechsel des rechten Kontext-Panels verschieben sich weder Top-Bar noch Spaltenbreiten.
- [ ] **Tastatur- & Kontrastklarheit:** Alle Kernaktionen (Onboarding, Eingabe, Reibungssignal, Park-Slot) sind klar fokussierbar; im Modus `sensory_shield` existieren keinerlei Animationen oder visuelle Unruhe.

---

## 4. Phasen- & Meilensteinplan bis zum testbaren MVP (Woche 1–4)

### Phasen-Übersicht

| Phase | Fokus | Zentrale Deliverables | Messbares Exit-Kriterium |
|---|---|---|---|
| **Woche 1** | **Fundament & UI-Shell** | Eigenes Repo (getrennt von DL), Datenbankschema (`perception_profiles`, `alignment_episodes`, `parked_ideas`), fixiertes Viewport-Grid inkl. CSS-Invarianten und statischer Profil-Umschaltung. | UI-Invarianten-Checkliste (Abschnitt 3.4) zu 100 % bestanden; kein Scroll-in-Scroll auf allen Ziel-Auflösungen; deterministischer Build & lokaler Start in < 2 Min. |
| **Woche 2** | **Verstehen & Übersetzen** | 4-Fragen-Onboarding-Flow, deterministischer Profil-Parser, persistentes `perception_profile` (einseh- & editierbar), System-Prompt-Compiler auf Basis von `HOROSCODE_PERCEPTION_FIRST` (v1.1; Profil-Ableitung per Punkte-Matrix F1–F4, Tie-Break `sensory_shield` > `detail_control` > `associative_focus` > `visual_spatial` > `auditory_cadence`, Sekundärtyp ab ≥ 4 Punkten) + LLM-Streaming-Anbindung. | Ein neuer Nutzer durchläuft das 4-Fragen-Onboarding in ≤ 3 Minuten, erhält ein gespeichertes `perception_profile` und sieht nach Reload exakt sein Profil sowie profilkonforme Antworten. |
| **Woche 3** | **Anwenden & Test-Time-Alignment** | Vollständige Ausarbeitung aller 5 Denktypen im Action-Modul (inkl. Strukturkarte, Takt-Fokus, Diff-/Log-Panel, Park-Slot), Reibungssignal-Buttons + automatische Laufzeit-Korrektur (semantisches + episodisches Gedächtnis). | Alle 5 Denktypen liefern anhand standardisierter Test-Prompts klar unterscheidbare, profilkonforme Outputs und Panels; jedes Reibungssignal aktualisiert Profil + Log und bestätigt die Regeländerung in exakt 1 Satz. |
| **Woche 4** | **Pilot-Readiness & 49-€-Report-Brücke** | Guardrail-Audit (Texte, Prompts, UI, Datenschutz), Export-Generator für den 49-€-Wahrnehmungsprofil-Report (Markdown/PDF + kopierbarer Skill), Deployment auf separater Pilot-URL, Durchführung der ersten Pilot-Testläufe. | Guardrail-Abnahmeliste (Abschnitt 5.4) zu 100 % erfüllt; 49-€-Report-Export in < 10 Sekunden fehlerfrei erzeugbar; erste strukturierte 30-Minuten-Pilottests durchgeführt und protokolliert. |

### Konkrete Brücke zum 49-€-Wahrnehmungsprofil-Report

Gemäß Geschäftsmodell (`projektstand.md` / `one-pager.md`) bildet der **49-€-Wahrnehmungsprofil-Report** den ersten bezahlten Validierungs- und Filter-Schritt im Selbstzahler-Kern (vor dem Kern-Abo zu 14 €/Monat bzw. 120 €/Jahr und dem begleiteten Abo zu 89 €/Monat; Richtwerte aus `projektstand.md`: bei ~10 % Churn liegt der LTV bei ~150 €, Ziel-CAC < ~50 €).

So verknüpft der MVP Technik und ersten Umsatz ohne Over-Engineering:
1. **Erzeugung direkt aus dem MVP:** Nach Abschluss von 4-Fragen-Onboarding + kurzer Praxis-Session (inkl. mindestens einer Test-Time-Alignment-Verfeinerung) generiert der MVP automatisch ein strukturiertes Report-Paket:
   - Persönliches `perception_profile` (Primär-/Sekundärtyp, Filter, Tempo, Reizschwellen, Denkfiguren – rein funktional beschrieben).
   - Sofort nutzbarer, personalisierter `HOROSCODE_PERCEPTION_FIRST`-System-Prompt zum Kopieren in beliebige KI-Tools.
   - Konkrete UI- und Workflow-Regeln (z. B. Fenster-/Rahmen-Setup, Rückfrage-Takt, Park-Slot- oder Diff-Arbeitsweise).
2. **Doppelfunktion als Filter & Akquisefinanzierung:** Wer bereit ist, 49 € für das strukturierte Profil + den konfigurierbaren Skill zu zahlen, validiert echtes Problem- und Nutzenbewusstsein – gleichzeitig finanziert der Report die Kundengewinnung für den anschließenden Übergang ins Jahres-/Monatsabo.
3. **Abwicklung im MVP:** Einfacher Bestell-/Rechnungsprozess im getrennt gebuchten Produkt-Buchungskreis (ohne eigenes komplexes Payment-Backend in Woche 1–4).

---

## 5. Validierungs- & Testpfad mit frühen Nutzern

### 5.1 Pilot-Zielgruppen

Der Pilottest richtet sich an die drei definierten Kern-Zielgruppen – stets unter rein funktionalem Technik-/Workflow-Fokus:
- **Coder:** Menschen, die mit KI programmieren („Vibe Coding“), aber an generischen Rückfragen, zu wenig Kontrolltiefe oder überladenen Oberflächen hängen bleiben.
- **Creator:** Menschen, die Konzepte, Texte, Skripte oder Strukturen mit KI erarbeiten und einen klaren Takt, räumliche Übersicht oder Ideen-Parkplatz brauchen.
- **Betroffene (z. B. Reizüberflutung / divergente Wahrnehmung):** Nutzer, die standardisierte, unruhige Oberflächen mit verschachteltem Scrollen als spürbare Arbeitsbremse erleben – ausdrücklich als funktionale UI-/Technik-Tester, **nicht** als Patienten oder Studienteilnehmer.

### 5.2 Strukturierter 30-Minuten-Testablauf (Pilot-Protokoll)

Jeder Pilottest folgt demselben reproduzierbaren Ablauf (1:1-Session mit Bildschirmfreigabe, lautes Denken, kein Eingreifen während der Kernaufgaben):

| Zeitfenster | Phase | Ablauf & Beobachtungsfokus |
|---|---|---|
| **00–05 Min.** | **Rahmen & Einordnung** | Kurze funktionale Einordnung (Technik-/UI-Konfiguration, kein Medizinprodukt). Frage nach aktueller Hauptreibung mit KI/Software. |
| **05–12 Min.** | **Verstehen & Übersetzen** | Nutzer absolviert eigenständig das **4-Fragen-Onboarding**. Prüfen: Sind die Fragen ohne Erklärung verständlich? Trifft das abgeleitete `perception_profile` das eigene Arbeitsgefühl? |
| **12–22 Min.** | **Anwenden (echte Arbeitsaufgabe)** | Nutzer bearbeitet eine eigene reale Mini-Aufgabe (z. B. Code-Struktur planen, Dokument gliedern, Entscheidung vorbereiten) im fixierten UI-Rahmen. Beobachtung: Bleibt die Vogelperspektive stabil? Funktioniert das profilabhängige Seitenpanel? |
| **22–27 Min.** | **Test-Time-Alignment (Stresstest)** | Nutzer löst bewusst mindestens ein Reibungssignal aus (z. B. *„Zu viel auf einmal“* oder *„Zu ungenau“*). Prüfen: Wird das Profil sauber angepasst, in einem Satz bestätigt und liefert die nächste Antwort spürbar weniger Reibung? |
| **27–30 Min.** | **Debrief & Wert-Check** | Kurze Bewertung entlang der Messkriterien + Prüfung des generierten Profil-Exports (würde der Nutzer diesen Skill weiterverwenden / wäre der 49-€-Report als eigenständiges Ergebnis den Preis wert?). |

### 5.3 Messkriterien für das Nutzenversprechen

Da im MVP keine Kennzahlen erfunden werden dürfen, dienen folgende **beobachtbare Zielkriterien** als strukturierte Auswertungsgrundlage nach den ersten Pilottests:

1. **Weniger Selbstfindungs- & Anpassungsschleifen:**
   - *Beobachtung:* Anzahl manueller Korrektur-Prompts („kürzer“, „nicht so viel“, „gib mir erst die Struktur“), bis der Nutzer einen brauchbaren Arbeitsschritt erhält – im Vergleich zu seinem gewohnten KI-Alltag.
   - *Zielkriterium für MVP-Abnahme:* Onboarding in ≤ 3 Minuten abgeschlossen; Nutzer benötigt nach Aktivierung des Profils spürbar weniger Nachjustierungen als in Standard-KI-Chats.
2. **Stabile Vogelperspektive & Reizschutz:**
   - *Beobachtung:* Verliert der Nutzer im 10-Minuten-Arbeitsblock Orientierung oder Scroll-Kontrolle? Treten Layout-Sprünge oder Scroll-in-Scroll-Effekte auf?
   - *Zielkriterium:* 0 beobachtete Scroll-in-Scroll-Vorfälle; Nutzer kann jederzeit benennen, in welcher Stufe und Aufgabe er sich befindet.
3. **Wirksames Test-Time-Alignment:**
   - *Beobachtung:* Führt ein Reibungssignal unmittelbar zu einer wahrnehmbaren Verhaltensänderung des Agenten im nächsten Zug?
   - *Zielkriterium:* Regeländerung wird in 1 Satz bestätigt, im Profil sichtbar persistiert und im Folge-Output eingehalten.
4. **Zahlungsbereitschaft & Filter-Signal (49-€-Report):**
   - *Beobachtung:* Konkrete Rückmeldung auf den exportierten Report + kopierbaren Skill (nicht nur „finde ich nett“, sondern konkrete Nutzungsabsicht oder Kaufbereitschaft für 49 €).

### 5.4 Verbindliche Guardrail-Abnahmeliste (vor jedem externen Test & Release)

- [ ] **Kein Medizinprodukt / keine Klinik-Sprache:** Weder UI-Texte noch System-Prompts, Onboarding-Fragen oder Report-Exporte enthalten Diagnosen, klinische Bewertungen, Therapie-, Behandlungs- oder Heilversprechen.
- [ ] **Rein funktionales Framing:** Alle fünf Denktypen werden ausschließlich als Arbeits-, Informations- und UI-Konfigurationen beschrieben und übersetzt.
- [ ] **Keine Förderzusagen:** Falls Projekt- oder Infoseiten Förderwege erwähnen, stehen alle Förderoptionen (z. B. First Step Advance! Fellbach, Gründerbank Stuttgart, 2027er Wettbewerbe) ausnahmslos mit dem Status „zu prüfen“ und ohne Zusage.
- [ ] **Keine Drittdaten:** Das System erfragt, verarbeitet und speichert keinerlei personenbezogene oder sensible Daten unbeteiligter Dritter; Pilotnutzer werden explizit darauf hingewiesen, keine Daten Dritter einzugeben.
- [ ] **Keine erfundenen Zahlen oder Partnerzusagen:** Keine unbewiesenen Wirksamkeitsprozente, keine erfundenen Nutzerzahlen, keine nicht bestätigten Referenzen.
- [ ] **Keine Rap- oder Musikbezüge:** Weder in Branding, Beispieltexten, Prompts noch im UI-Wording.
- [ ] **Geschäftstrennung gewahrt:** Produkt-Deployment, Datenablage und etwaige Abrechnung laufen vollständig getrennt vom HorosCode-Dienstleistungsgeschäft.

---

## 6. Verbindliche Guardrails & Risikokontrolle

### Nicht verhandelbare Leitplanken
1. **Technik- und UI-Fokus:** HorosCode beschreibt und übersetzt individuelle Wahrnehmungsarchitektur in konfigurierbare Software- und Agentenregeln – nicht mehr und nicht weniger.
2. **Kein Medizinprodukt:** Keine Diagnostik, keine Therapie, keine Heilversprechen.
3. **Datensparsamkeit:** Nur für das `perception_profile` und den Arbeitskontext notwendige Daten speichern; Profil jederzeit einsehbar, editierbar und löschbar.
4. **Faktentreue:** Keine erfundenen Zahlen, keine Förder- oder Partnerzusagen, keine Drittdaten, keine Rap-/Musikbezüge.

### Zentrale MVP-Risiken & Gegenmaßnahmen

| Risiko | Auswirkung | Gegenmaßnahme im Bauplan |
|---|---|---|
| **Scope-Überladung** (zu viele Features vor erstem Test) | Verzögerung, Verlust des Einzelgründer-Fokus, Belastung des DL-Geschäfts | Harte Begrenzung auf 4-Fragen-Onboarding, 5 Denktypen, fixiertes Grid, Test-Time-Alignment und Report-Export (Abschnitt 1.2). |
| **LLM driftet vom Profil ab** (generische Standard-Antworten trotz Profil) | Kernversprechen bricht im Pilottest | Kompakter, klar strukturierter System-Prompt-Compiler + sichtbares Profil-Panel + 1-Klick-Test-Time-Alignment zur sofortigen Korrektur. |
| **UI-Frameworks brechen Scroll-Invarianten** | Scroll-in-Scroll oder Layout-Sprünge zerstören die Vogelperspektive | Eigene, minimale CSS-Grid-Shell (Abschnitt 3.3) + zwingende Go/No-Go-Prüfung (Abschnitt 3.4) vor jedem Test. |
| **Vermischung mit Dienstleistungsgeschäft** | Unklare Kosten/Erlöse, erschwerte spätere Förderprüfung | Getrennte Buchungskreise, eigenes Repo/Deployment und feste Zeitfenster ab Woche 1 (Abschnitt 1.3). |
