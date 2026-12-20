# UI-Konzept: Benachrichtigungen im HorosCode Wahrnehmungsagenten

*Stand: 20.12.2026 | Basis: `wahrnehmung-skill-v1.1.md` (v1.1, verbindlich), `architektur-und-schema.md`, `mvp-bauplan.md`, `projektstand.md` | Projekt: HorosCode / Wahrnehmungsagent (Jochen Kattler, Waiblingen)*

Dieses Dokument definiert die reizarme, deterministische Benachrichtigungs-Architektur für den testbaren MVP des HorosCode Wahrnehmungsagenten. Es verzahnt die globalen UI-Invarianten (Ebene 0), die fünf Denktypen aus `HOROSCODE_PERCEPTION_FIRST (v1.1)`, die vierstufige Konfliktauflösung, den Test-Time-Alignment-Loop sowie das Datenmodell aus `architektur-und-schema.md`.

---

## 1. Prinzipien & Globale UI-Invarianten für Benachrichtigungen

Benachrichtigungen im Wahrnehmungsagenten folgen strikt denselben unverhandelbaren Regeln der **Ebene 0** wie das gesamte Produkt:

### 1.1 Kernprinzipien
1. **Null Layout-Sprünge (CLS = 0):** Für Benachrichtigungen existiert ein **dauerhaft reservierter Slot** mit fixer Höhe in der äußeren Rahmen-Geometrie. Eine eingehende Meldung ändert weder Spaltenbreiten noch Panel-Höhen und verschiebt niemals den Haupt-Arbeitsbereich oder die Eingabezone.
2. **Verbot schwebender Toast-Kaskaden:** Es gibt **keine** überlagernden Floating-Toasts, Snackbars, Slide-In-Karten oder stapelnden Pop-ups, die Arbeitsinhalte, Navigation oder Eingabefelder verdecken.
3. **Einhaltung aller fünf globalen UI-Invarianten:**
   - **Fixierter äußerer Rahmen (`fixed_outer_frame: true`):** Der Benachrichtigungs-Slot ist fester Bestandteil des `100vw × 100dvh`-Grids.
   - **Kein Scroll-in-Scroll (`no_scroll_in_scroll: true`):** Der Meldungs-Slot selbst scrollt niemals. Das optionale Meldungs-Protokoll nutzt die **eine** definierte innere Scroll-Zone des rechten Kontext-Panels (per Ansichts-Umschalter, ohne Unter-Scroll-Container).
   - **Definierte Scroll-Zonen (`inner_scroll_panels_only: true`):** Nur der Haupt-Arbeitsbereich und die aktive Ansicht des rechten Kontext-Panels scrollen vertikal.
   - **Permanente Vogelperspektive (`birdseye_always_visible: true`):** Die Top-Bar (aktives Profil, aktuelle Phase, Reibungs-Buttons) und der linke Strukturanker bleiben auch bei aktiven Meldungen oder `L3`-Stopps zu 100 % sichtbar und unverrückt.
   - **Vorhersehbare Geometrie:** Jede Meldung erscheint immer am selben Ort, im selben visuellen Raster und ohne überraschende Bewegungseffekte.
4. **Reizarmut als Standard:** Keine Animationen, kein Blinken, kein Wackeln, keine aggressiven Farbwechsel. Stille Systemvorgänge bleiben still.

### 1.2 Benachrichtigungsklassen & Dringlichkeitsstufen (`L0`–`L3`)

Jedes Benachrichtigungsereignis wird im Action-Modul deterministisch genau einer der vier Klassen zugeordnet:

| Klasse | Bezeichnung | Zweck & typische Beispiele | Darstellungsort | Unterbricht Eingabe? | Quittierungsregel |
|---|---|---|---|---|---|
| **`L0`** | **Stilles Protokoll / Status** | Interne Zustandswechsel, gespeicherte Profil-Version, Episodic-Memory-Checkpoint, erfolgreicher Prompt-Hash-Sync. | Ausschließlich im abrufbaren Meldungs-/Prüf-Panel (kein Textwechsel im Slot; optional ruhiger Zähler). | **Nein** | Kein Quittieren nötig; dauerhaft im Sitzungsprotokoll einsehbar. |
| **`L1`** | **Hinweis im Ruhe-Slot** | Nicht-kritische Arbeits- oder Systemhinweise (z. B. „Nebenidee im Park-Slot gesichert“, „Export-Vorschau bereit“, „3 neue Protokoll-Einträge“). | Reservierter 40px-Benachrichtigungs-Slot (oder still im Sammel-Slot je nach Denktyp). | **Nein** | Sanfte Ablösung bei neuerer Meldung oder manuelles Quittieren; kein hektisches Wegspringen. |
| **`L2`** | **Test-Time-Alignment-Bestätigung** | Verbindliche **1-Satz-Regeländerung** nach einem der 5 Trigger aus Skill v1.1 (z. B. „Regel angepasst: Dichte auf minimal reduziert und maximal eine Rückfrage pro Schritt aktiv.“). | Reservierter 40px-Benachrichtigungs-Slot (hervorgehoben über ruhigen Status-Indikator) + Eintrag im `alignment_log`. | **Nein** (läuft geordnet vor dem nächsten Arbeitsschritt) | Bleibt bis zum nächsten abgeschlossenen Arbeitsschritt oder manuellem Quittieren sichtbar; niemals kurzes Auto-Dismiss. |
| **`L3`** | **Blockierender Fehler / Sicherheits- oder Bestätigungsstopp** | Nicht auflösbarer Fehler, Invarianten-Verletzung, Guardrail-Stopp oder erforderliche ausdrückliche Bestätigung vor einer kritischen Aktion. | Reservierter 40px-Slot **plus** fokussierter, statischer Hinweisblock innerhalb der definierten Inhaltszone (ohne globales Modal-Overlay, das die Vogelperspektive verdeckt). | **Ja** (einzige Klasse, die eine aktive Entscheidung verlangt) | **Zwingend manuelles Quittieren** bzw. explizite Auswahl einer Handlungsoption; niemals Auto-Dismiss. |

---

## 2. Geometrie, Slot-Architektur & CSS-/Layout-Spezifikation

### 2.1 Verankerung im fixierten Viewport-Grid

Das feste Viewport-Grid aus `mvp-bauplan.md` (`100vw × 100dvh`) wird um genau **eine dauerhaft reservierte 40px-Status- und Benachrichtigungszeile** am unteren Rahmenrand erweitert. Dadurch bleibt die 56px-Top-Bar vollständig der Vogelperspektive vorbehalten, während jede Meldung einen konstanten, unverrückbaren Anker besitzt.

Im Ruhezustand (keine aktive `L1`–`L3`-Meldung) zeigt der 40px-Slot den ruhigen Grundstatus (`Bereit · Profil: [Primärtyp]`), sodass beim Eintreffen einer Meldung **keine neue Zeile eingeblendet** wird und **kein einziger Pixel springt**.

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ TOP-BAR / VOGELPERSPEKTIVE (fix: 56px)                                       │
│ [HorosCode Logo] │ Profil: [Primär + Sekundär] │ Phase: Verstehen/Übersetzen │
│ [Profil editieren] [Reibung: Zu viel | Zu ungenau | Überblick weg]           │
├──────────────────┬───────────────────────────────────┬───────────────────────┤
│ LINKER ANKER     │ HAUPT-ARBEITSBEREICH (1fr)        │ KONTEXT-PANEL (320px) │
│ (fix: 240px)     │                                   │ ┌───────────────────┐ │
│                  │ ┌───────────────────────────────┐ │ │ ANSICHTS-SCHALTER │ │
│ • Struktur /     │ │ EINZIGE INNERE SCROLL-ZONE    │ │ │ [Kontext] [Log (n)]│ │
│   Aufgaben-Map   │ │ (overflow-y: auto;            │ │ ├───────────────────┤ │
│ • Aktive Regeln  │ │  overscroll-behavior: contain)│ │ │ EINZIGE INNERE    │ │
│ • Schnellwechsel │ │                               │ │ │ SCROLL-ZONE       │ │
│   Denktyp (Test) │ │ Konversation / Arbeits-Output │ │ │ (entweder Denktyp-│ │
│ • Export-Vorsch. │ │ (bei L3: statischer Stopp-    │ │ │  Panel ODER       │ │
│                  │ │  Block im Kopf dieser Zone)   │ │ │  Meldungs-/Prüf-  │ │
│ (kein Scroll-in- │ └───────────────────────────────┘ │ │  Protokoll – kein │ │
│  Scroll)         ├───────────────────────────────────┤ │ │  Scroll-in-Scroll)│ │
│                  │ EINGABEZONE (fix: auto, max 140px)│ └───────────────────┘ │
│                  │ [Eingabefeld]  [Senden]           │                       │
├──────────────────┴───────────────────────────────────┴───────────────────────┤
│ RESERVIERTER BENACHRICHTIGUNGS-SLOT (fix: 40px, immer sichtbar, CLS = 0)     │
│ [Stufe: L0–L3] │ [1-Zeilen-Meldung / 1-Satz-Bestätigung] │ [Details] [OK]   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Verbindliche CSS-Erweiterung (aufbauend auf `mvp-bauplan.md`)

```css
/* 1. Äußeres Anwendungs-Grid mit fest reservierter 40px-Benachrichtigungszeile */
.app-shell {
  display: grid;
  height: 100dvh;
  width: 100vw;
  grid-template-rows: 56px minmax(0, 1fr) 40px;
  grid-template-columns: 240px minmax(0, 1fr) 320px;
  overflow: hidden;
}

/* 2. Reservierter Benachrichtigungs-Slot über die gesamte Rahmenbreite */
.notification-slot {
  grid-column: 1 / -1;
  grid-row: 3;
  height: 40px;
  display: grid;
  grid-template-columns: auto minmax(0, 1fr) auto;
  align-items: center;
  gap: 12px;
  padding: 0 16px;
  overflow: hidden;           /* Niemals Scrollbalken im Slot */
  white-space: nowrap;        /* Exakt 1 Zeile – garantiert 40px Fixhöhe */
  border-top: 1px solid var(--border-subtle);
  background: var(--surface-calm);
}

/* 3. Meldungstext wird sauber gekürzt, Detailansicht liegt im Kontext-Panel */
.notification-slot__message {
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* 4. Kein Blinken, kein Wackeln, keine Übergangs-Unruhe */
.notification-slot,
.notification-slot * {
  animation: none !important;
}

[data-profile="sensory_shield"] .notification-slot,
[data-profile="sensory_shield"] .notification-slot * {
  transition: none !important;
}
```

### 2.3 Queueing, Bündelung (Coalescing), Verweildauer & Quittieren

1. **Deterministische Prioritäts-Warteschlange (Queueing):**
   - Im 40px-Slot ist zu jedem Zeitpunkt **höchstens genau eine** Meldung aktiv.
   - Prioritätsreihenfolge: **`L3` > `L2` > `L1`** (`L0` betritt den Slot nie).
   - Innerhalb derselben Klasse gilt striktes **FIFO** (First-In, First-Out).
   - Trifft eine höher priorisierte Meldung ein (z. B. `L2` während `L1` aktiv ist), wird `L1` ohne Verlust ins Meldungs-Protokoll verschoben und `L2` übernimmt sofort den Slot.
2. **Bündelung (Coalescing):**
   - Gleichartige `L0`- oder `L1`-Ereignisse innerhalb eines kurzen Sammel-Intervalls (Standard: `2000 ms`, bei `sensory_shield` und `associative_focus` strenger auf Sammel-Checkpoints gebündelt) werden zu **einer** kompakten Sammelmeldung verdichtet (z. B. *„3 neue Hinweise im Protokoll“* statt drei aufeinanderfolgender Slot-Wechsel).
   - `L2`-Meldungen (Test-Time-Alignment) und `L3`-Stopps werden **niemals** still weggedrückt; mehrere `L2`-Patches innerhalb eines einzigen Auslöse-Ereignisses werden zu einer konsistenten 1-Satz-Bestätigung zusammengefasst.
3. **Verweildauer & manuelles Quittieren:**
   - **`L0`:** Sofort ins Protokoll, keine Slot-Verweildauer.
   - **`L1`:** Standard-Verweildauer im Ruhe-Slot (z. B. `6000 ms` bei `balanced`), **kein** aggressives Ausblenden während der Cursor über dem Slot ruht oder Tastaturfokus dort liegt; bei `sensory_shield` und `detail_control` bleibt die letzte `L1`-Meldung ruhig stehen, bis sie manuell quittiert (`OK`) oder geordnet abgelöst wird.
   - **`L2`:** Kein Auto-Dismiss nach wenigen Sekunden. Bleibt stabil sichtbar, bis die nutzende Person quittiert oder den nächsten Arbeitsschritt abschließt.
   - **`L3`:** **Niemals** Auto-Dismiss. Erfordert explizite Bestätigung oder Fehlerbehebung durch die nutzende Person.
4. **Visuelle Ruhe:**
   - Keine Fortschrittsbalken, die herunterzählen (vermeidet Zeitdruck).
   - Keine animierten Icons, kein Pulsieren, kein Schütteln bei Fehlern. Statusstufen unterscheiden sich klar über Text-Label (`INFO`, `REGEL`, `STOPP`), Symbolform und ruhigen Kontrast (WCAG-konform, nicht allein farbbasiert).

### 2.4 Tastatur- & Screenreader-Zugänglichkeit (A11y)

- **Live-Regionen strikt nach Dringlichkeit trennen:**
  - Für `L1` und `L2`: `role="status"`, `aria-live="polite"`, `aria-atomic="true"` (liest erst aus, wenn die aktuelle Screenreader-Ausgabe beendet ist).
  - Für `L3`: `role="alert"`, `aria-live="assertive"`, `aria-atomic="true"` (sofortige Ankündigung bei blockierendem Fehler oder Sicherheitsstopp).
  - Für `L0`: **keine** Live-Region (nur reguläre, per Tastatur ansteuerbare Protokoll-Liste im Kontext-Panel).
- **Fokus-Schutz:** Das Eintreffen von `L0`, `L1` oder `L2` darf **niemals** den Tastaturfokus aus dem Eingabefeld oder Haupt-Arbeitsbereich stehlen. Nur bei `L3` mit erforderlicher Bestätigung wird ein klar benannter Fokus-Übergang angeboten bzw. auf die Aktionsschaltfläche gesetzt, und nach dem Quittieren kehrt der Fokus deterministisch zum vorherigen Element zurück.
- **Feste Tastaturbedienung:**
  - `Alt + N`: Fokus direkt in den Benachrichtigungs-Slot setzen.
  - `Escape` (bei Fokus im Slot): aktive `L1`/`L2`-Meldung quittieren (nicht bei ungelöstem `L3`).
  - `Alt + L`: Umschalten des rechten Kontext-Panels auf das Meldungs-/Prüf-Protokoll (und zurück).

---

## 3. Ausprägung für alle fünf Denktypen (Basis: Skill v1.1)

Die Benachrichtigungs-Ausgabe liest ihre Darstellungsparameter direkt aus dem aktiven `perception_profile` (`controls` + `notification_policy`). Alle Bezeichnungen sind rein funktional.

| Denktyp-ID | Funktionale Bezeichnung | Slot-Verhalten (`L1`/`L2`) | Bündelung & Unterbrechung | Kontext-Verknüpfung | Besonderheiten |
|---|---|---|---|---|---|
| **`sensory_shield`** | **Reizschutz** | Max. **1 aktive Meldung**, max. **1 kurzer, eindeutiger Satz** (≤ 14 Wörter), 0 Animationen, 0 Transitions. | Strikte Bündelung; **kein** Auto-Interrupt laufender Eingaben (Ausnahme: `L3`). | Ruhige Statuszeile; Details nur auf expliziten Abruf im rechten Panel. | Keine Zähler-Hektik, konstante Hintergrundschicht, klarer Kontrast. |
| **`visual_spatial`** | **Visuell / räumlich** | Meldung trägt expliziten **Kontext-Anker / Node-Bezug** (z. B. `[Ebene: Prompt-Generator] Regel aktiv`). | Normale Bündelung je Modul/Ebene. | Klick auf den Anker hebt das betroffene Modul **statisch** in der Struktur- & Abhängigkeitskarte hervor. | Klare räumliche Zuordnung statt isolierter Textmeldungen; keine Unruhe. |
| **`auditory_cadence`** | **Auditiv / rhythmisch** | Klar getaktete, **vorlesetaugliche Ein-Satz-Meldung** ohne verschachtelte Nebensatzketten. | Sequenzielle Warteschlange; neue Meldung wartet bis zum **Schrittende**. | Optional an Web-Speech-Vorlesefunktion im Takt-Panel gekoppelt. | **Niemals** mitten im laufenden Takt oder Vorlesesatz unterbrechen; `L3` erst nach sauberem Stopp. |
| **`detail_control`** | **Detail- / Kontroll-Denker** | Vollständig transparent: `[HH:MM:SS] [ZUSTANDSCODE] Ursache · [Prüf-Panel öffnen]`. | Keine stillen Automatismen: auch `L0` wird vollständig mit Diff/Hash protokolliert. | Direkter Sprunglink in das dedizierte Log-/Prüf-Panel (`detail_mode: dedicated_audit_panel`). | Exakte Ursachen, Zustandscodes und Rückgängig-Option für `L2`-Patches sichtbar. |
| **`associative_focus`** | **Sprunghaft / assoziativ** | Schutz des aktiven **Einzelfokus**: `L0` und `L1` wandern still in den festen **Sammel-/Park-Slot**. | Maximale Abschirmung während aktiver Aufgabe; Ausspielung erst an **Checkpoints** oder auf Abruf. | Progressive Disclosure im festen Park-/Sammel-Slot (ruhiger Zähler, kein Textwechsel im Fokus). | `L2` kompakt in 1 Satz ohne Themenwechsel; nur `L3` darf den Einzelfokus unterbrechen. |

### Konkrete Formulierungsbeispiele derselben Meldung (`L2` nach Trigger „zu viel auf einmal“)
- **`sensory_shield` (Reizschutz):** *„Regel angepasst: Ansicht vereinfacht, maximal eine Rückfrage pro Schritt.“*
- **`visual_spatial` (Visuell / räumlich):** *„[Profil → UI-Dichte] Regel angepasst: Dichte auf minimal gesetzt, Strukturkarte bleibt stabil.“*
- **`auditory_cadence` (Auditiv / rhythmisch):** *„Regel angepasst. Die Ansicht ist jetzt kompakter. Es folgt genau eine Frage pro Schritt.“*
- **`detail_control` (Detail- / Kontroll-Denker):** *„[12:34:08] [TTA_DENSITY_DOWN] controls.density: balanced → minimal; max_questions_per_turn: 2 → 1 · [Diff im Prüf-Panel]“*
- **`associative_focus` (Sprunghaft / assoziativ):** *„Regel angepasst: Einzelfokus geschärft – wir bleiben direkt beim aktuellen Schritt.“*

---

## 4. Konfliktauflösung bei Primär- + Sekundärtyp & Test-Time-Alignment

### 4.1 Vierstufige Konfliktauflösung (nach `wahrnehmung-skill-v1.1.md`, Schritt 4.3)

Sind sowohl `primary_type` als auch `secondary_type` (≥ 4 Punkte im Onboarding) aktiv, löst das Action-Modul abweichende Benachrichtigungsregeln deterministisch über die vier Ebenen auf:

1. **Ebene 0 – Guardrails & Globale UI-Invarianten (gewinnen immer):**
   - Fester 40px-Slot, `CLS = 0`, kein Scroll-in-Scroll, keine Floating-Toasts, permanente Vogelperspektive. Keine Profilkombination darf diese Regeln aushebeln.
2. **Ebene 1 – Reizschutz vor Elementdichte (`sensory_shield` als Primär- ODER Sekundärtyp):**
   - `animations_allowed = false`, strikte Bündelung, max. 1 ruhige 1-Zeilen-Meldung im Slot und kein Auto-Interrupt bei laufender Eingabe gewinnen **immer**.
   - **`sensory_shield` + `detail_control`:** Der 40px-Slot zeigt ausschließlich eine ruhige, kurze Ein-Zeilen-Meldung ohne Code-Ballast; Zeitstempel, exakter Zustandscode, Patch-Diff und volle `L0`-Logs liegen vollständig im abrufbaren **Prüf-Panel** (`detail_mode: dedicated_audit_panel`).
   - **`sensory_shield` + `visual_spatial`:** Die Meldung enthält einen knappen Knoten-Namen (z. B. `[Prompt-Generator]`), aber ohne visuelle Effekte oder Blink-Hervorhebungen in der Strukturkarte.
   - **`sensory_shield` + `associative_focus`:** Ruhige Minimal-Meldung; nicht-kritische `L1`-Hinweise wandern lautlos in den festen Sammel-/Park-Slot ohne Zähler-Hervorhebung.
3. **Ebene 2 – Einzelfokus vor Verzettelung (`associative_focus` als Primär- ODER Sekundärtyp):**
   - Solange ein aktiver Arbeitsschritt läuft, werden `L0`/`L1`-Meldungen im festen Sammel-/Park-Slot geparkt und erst am Schritt-Checkpoint oder auf Klick gezeigt.
   - **`visual_spatial` + `associative_focus`:** Der Kontext-Anker bleibt im Protokoll und am Checkpoint sichtbar, löst aber während der Eingabe keinen Fokuswechsel auf der Strukturkarte aus.
   - **`detail_control` + `associative_focus`:** Keine laufenden Status-Unterbrechungen im Fokus; alle detaillierten Codes und Diffs stehen geordnet im Prüf-Panel abrufbar bereit.
4. **Ebene 3 – Primärstruktur vor Sekundärschicht (übrige Kombinationen):**
   - `primary_type` bestimmt Ton, Takt und Hauptdarstellung im 40px-Slot; `secondary_type` reichert gezielt an:
     - **`visual_spatial` + `detail_control`:** Slot zeigt `[Modul-Anker] + Zustandscode`, Detail-Diff liegt im Prüf-Panel.
     - **`auditory_cadence` + `detail_control`:** Slot nutzt sprechbaren 1-Satz-Takt (nach Schrittende), technische Codes und Zeitstempel stehen im Prüf-Panel.
     - **`visual_spatial` + `auditory_cadence`:** Knoten-bezogene Meldung in klar vorlesbarer, getakteter Ein-Satz-Form.

### 4.2 Test-Time-Alignment zur Laufzeit (5 Trigger aus Skill v1.1)

Erkennt der Agent eines der fünf Reibungssignale, greift der verbindliche **3-Schritt-Ablauf**: (1) `perception_profile` und `notification_policy` sofort patchen und im `alignment_log` / `alignment_events` protokollieren, (2) genau **eine** sachliche `L2`-Ein-Satz-Bestätigung im 40px-Slot ausgeben, (3) Aufgabe im aktualisierten Profil fortsetzen.

| Trigger-Signal (Skill v1.1) | Sofort-Patch in `notification_policy` | Wirkung auf Benachrichtigungen |
|---|---|---|
| **„zu viel auf einmal“** (`overload_too_much`) | `l1_delivery = "log_only"` (bzw. `"park_until_checkpoint"`); `coalesce_window_ms` erhöhen; `max_slot_words = 14`; `allow_interrupt_below_l3 = false` | Benachrichtigungs-Dichte wird sofort gedrosselt; im Slot erscheinen nur noch `L2`-Bestätigungen und `L3`-Stopps. |
| **„zu ungenau“** (`insufficient_precision`) | `show_timestamp_and_code = true` (bei aktivem `sensory_shield` bleibt der Slot ruhig, Details gehen ins Prüf-Panel) | Meldungen liefern nachvollziehbare Ursache, Zustandscode und direkten Sprung ins Prüf-Panel. |
| **„Überblick verloren“** (`lost_overview`) | `include_spatial_anchor = true`; `L1`-Hinweise temporär bündeln | Meldungen nennen explizit Modul/Phase, damit Orientierung und Vogelperspektive sofort gestützt werden. |
| **„zu langsam/kleinteilig“** (`pace_mismatch`) | `coalesce_window_ms` erhöhen; redundante Zwischen-Hinweise (`L1`) zu einer Schritt-Zusammenfassung bündeln | Weniger Kleinteiligkeit im Slot; gebündelte Statusmeldung am Ende eines Arbeitsblocks. |
| **„Nebenidee parken“** (`scope_drift`) | `park_non_critical_until_checkpoint = true`; `L1`-Bestätigung *„Nebenidee im Park-Slot gesichert.“* ohne Fokuswechsel | Hauptfokus bleibt ungestört; künftige nicht-kritische Hinweise werden ebenfalls im Park-/Sammel-Slot abgefangen. |

*Konsolidierung:* Tritt derselbe Trigger ≥ 2× sitzungsübergreifend auf (oder wird ausdrücklich bestätigt), wird die angepasste `notification_policy` als `persisted_semantic` im semantischen Gedächtnis gespeichert (`semantic_profile_version + 1`).

---

## 5. Datenmodell-Erweiterung & Abnahme-Checkliste

### 5.1 TypeScript-Interfaces (`NotificationEvent` & `NotificationPolicy`)

Die folgenden Interfaces erweitern `perception_profile` aus `architektur-und-schema.md` abwärtskompatibel, ohne bestehende Felder oder Ebene-0-Invarianten zu verändern:

```ts
export type ThinkingType =
  | "sensory_shield"     // Reizschutz (rein funktional)
  | "visual_spatial"     // Visuell / räumlich
  | "auditory_cadence"   // Auditiv / rhythmisch
  | "detail_control"     // Detail- / Kontroll-Denker
  | "associative_focus"; // Sprunghaft / assoziativ

export type NotificationLevel = "L0" | "L1" | "L2" | "L3";

export type NotificationDeliveryMode =
  | "log_only"              // Nur im Meldungs-/Prüf-Panel
  | "calm_slot"             // Reservierter 40px-Slot (max. 1 Zeile)
  | "park_until_checkpoint" // Still im Sammel-/Park-Slot bis Checkpoint
  | "step_end_cadence"      // Erst nach Schrittende (optional vorlesbar)
  | "blocking_stop";        // Nur L3: 40px-Slot + statischer Stopp-Block

export interface NotificationPolicy {
  /** Aktiviertes Verhalten für L1-Hinweise im reservierten 40px-Slot */
  l1_delivery: Exclude<NotificationDeliveryMode, "blocking_stop">;
  /** Maximale Wortzahl im 40px-Slot (bei sensory_shield fest <= 14) */
  max_slot_words: number;
  /** Zeitfenster (ms) zur Bündelung gleichartiger L0/L1-Ereignisse */
  coalesce_window_ms: number;
  /** Ob L1-Meldungen manuell quittiert werden sollen statt ruhig abzulösen */
  manual_ack_for_l1: boolean;
  /** Nie true für L0/L1/L2; nur L3 darf aktive Eingaben unterbrechen */
  allow_interrupt_below_l3: false;
  /** Modul-/Ebenen-Anker im Meldungstext anzeigen (visual_spatial) */
  include_spatial_anchor: boolean;
  /** Vorlesetaugliche Ein-Satz-Syntax & Schrittende-Takt (auditory_cadence) */
  speech_friendly_cadence: boolean;
  /** Zeitstempel, Zustandscode & Direktlink ins Prüf-Panel (detail_control) */
  show_timestamp_and_code: boolean;
  /** Nicht-kritische Meldungen während aktivem Einzelfokus parken (associative_focus) */
  park_non_critical_until_checkpoint: boolean;
  /** Ebene-0-Schutz: Animationen im Slot bleiben zwingend deaktiviert */
  animations_allowed: false;
}

export interface NotificationEvent {
  event_id: string;                 // z. B. "ne_0042"
  timestamp: string;                // ISO-8601 mit Zeitzone, z. B. "2026-12-20T12:34:08+01:00"
  level: NotificationLevel;         // L0 | L1 | L2 | L3
  status_code: string;              // deterministischer Code, z. B. "TTA_DENSITY_DOWN"
  summary_text: string;             // 1-Zeilen-Text für den 40px-Slot (profilgerecht formatiert)
  detail_payload?: {
    cause: string;
    spatial_anchor?: string;        // z. B. "prompt_generator" | "main_content_panel"
    alignment_event_id?: string;    // Referenz auf alignment_events[].event_id bei L2
    audit_panel_target?: string;    // Ziel-Abschnitt im rechten Prüf-Panel
  };
  coalesced_count: number;          // >= 1 (Anzahl gebündelter Einzelereignisse)
  requires_ack: boolean;            // bei L3 immer true; bei L0 immer false
  acknowledged: boolean;
  aria_live: "off" | "polite" | "assertive"; // L0: off, L1/L2: polite, L3: assertive
}
```

### 5.2 Beispiel-JSON für `notification_policy` (Kombination `sensory_shield` + `detail_control`)

Passend zum Beispiel-Profil in `architektur-und-schema.md` (Abschnitt 2.3) ergibt die Konfliktauflösung nach Ebene 1 (Reizschutz vor Elementdichte):

```json
{
  "notification_policy": {
    "l1_delivery": "calm_slot",
    "max_slot_words": 14,
    "coalesce_window_ms": 3000,
    "manual_ack_for_l1": true,
    "allow_interrupt_below_l3": false,
    "include_spatial_anchor": false,
    "speech_friendly_cadence": false,
    "show_timestamp_and_code": false,
    "park_non_critical_until_checkpoint": false,
    "animations_allowed": false
  }
}
```
*Hinweis:* `show_timestamp_and_code` steht für den **40px-Slot** auf `false` (Reizschutz auf Ebene 1), während jedes `NotificationEvent` dennoch `timestamp`, `status_code` und `detail_payload` vollständig im abrufbaren **Prüf-Panel** bereitstellt.

### 5.3 Messbare Go/No-Go-Abnahmekriterien für den MVP (Pass/Fail)

Vor jedem internen Review und Pilottest müssen **alle** Kriterien mit **PASS** bestanden sein:

- [ ] **PASS – Null Layout-Sprünge (CLS = 0):** Beim Auslösen von `L0`, `L1`, `L2` und `L3` (bei `1280×720` und `1440×900`) bleiben `document.documentElement.scrollHeight === window.innerHeight`, die Top-Bar-Höhe (`56px`), die Slot-Höhe (`40px`) und alle drei Spaltenbreiten unverändert.
- [ ] **PASS – Keine Toast-Kaskaden & kein Scroll-in-Scroll:** Keine Meldung rendert überlagernd über Arbeitsbereich oder Navigation; weder der 40px-Slot noch das Meldungs-Protokoll erzeugen einen verschachtelten Scroll-Container.
- [ ] **PASS – Permanente Vogelperspektive:** Top-Bar und linker Strukturanker bleiben auch während eines `L3`-Stopps vollständig sichtbar und erreichbar.
- [ ] **PASS – Reizschutz (`sensory_shield`):** Null CSS-Animationen und Transitions im Slot, maximal 1 aktive Meldung, Textlänge ≤ 14 Wörter, keine Unterbrechung laufender Eingaben unterhalb `L3`.
- [ ] **PASS – Alle 5 Denktypen deterministisch unterscheidbar:** Dieselbe `L2`-Meldung rendert nachweisbar korrekt mit Kontext-Anker (`visual_spatial`), vorlesetauglichem Schrittende-Takt (`auditory_cadence`), Zeitstempel + Zustandscode + Prüf-Panel-Link (`detail_control`) sowie Sammel-/Park-Slot-Schutz für `L1` (`associative_focus`).
- [ ] **PASS – Konfliktauflösung Ebene 0–3:** Im Kombinationsprofil `sensory_shield` + `detail_control` bleibt der 40px-Slot minimal (≤ 14 Wörter, ruhig), während Zeitstempel, Zustandscode und Diff vollständig im Prüf-Panel abrufbar sind.
- [ ] **PASS – Test-Time-Alignment:** Das Signal *„zu viel auf einmal“* reduziert die Benachrichtigungs-Dichte sofort, schreibt ein `alignment_event` und zeigt genau eine `L2`-Ein-Satz-Bestätigung im 40px-Slot an.
- [ ] **PASS – Tastatur- & Screenreader-Zugänglichkeit:** `L1`/`L2` nutzen `aria-live="polite"`, `L3` nutzt `aria-live="assertive"`, `L0` stört keinen Screenreader; `L0`–`L2` stehlen niemals den Eingabefokus; `Alt+N`, `Escape` und `Alt+L` funktionieren durchgängig per Tastatur.
- [ ] **PASS – Guardrail-Prüfung:** Im gesamten UI-Text, Code und Protokoll erscheinen keinerlei Diagnose-Namen, klinische Bewertungen, Therapie-/Heilversprechen, Drittdaten oder Rap-/Musikbezüge; `sensory_shield` wird überall rein funktional als **„Reizschutz“** geführt.

---

## 6. Verbindliche Guardrails

1. **Rein funktionale Bezeichnung:** Der Denktyp `sensory_shield` wird in Spezifikation, Oberfläche, Code-Kommentaren und Nutzertexten ausnahmslos rein funktional als **„Reizschutz“** geführt (keinerlei Diagnose-Namen oder klinische Bezeichnungen).
2. **Kein Medizinprodukt:** Alle Benachrichtigungsregeln sind ausschließlich technische UI- und Interaktionskonfigurationen – keine Diagnostik, keine Therapie-, Behandlungs- oder Heilversprechen.
3. **Strikte Geschäftstrennung:** Das Konzept gilt ausschließlich für das eigenständige Produktvorhaben „HorosCode / Wahrnehmungsagent“, getrennt vom klassischen HorosCode-Dienstleistungsgeschäft.
4. **Datensparsamkeit & keine Drittdaten:** `NotificationEvent` und Meldungs-Protokolle enthalten ausschließlich technische Sitzungs- und Profilereignisse der nutzenden Person, niemals Daten unbeteiligter Dritter.
5. **Faktentreue & Abgrenzung:** Keine erfundenen Nutzer- oder Studienzahlen, keine Förder- oder Partnerzusagen, keine Rap- oder Musikbezüge.
