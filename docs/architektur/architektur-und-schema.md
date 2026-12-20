# Architektur & Datenmodell: HorosCode Wahrnehmungsagent

*Stand: 20.12.2026 | Referenz: `docs/projekt/projektstand.md`, `docs/skill/wahrnehmung-skill-v1.1.md` (v1.1, einzige verbindliche Basis) | Jochen Kattler, HorosCode (Waiblingen)*

Dieses Dokument beschreibt die technische Systemarchitektur des Wahrnehmungsagenten auf Basis des **PersonaAgent-Frameworks (arXiv 2025 / ACL 2026)** sowie das verbindliche JSON-Schema für `perception_profile` (v1.0).

---

## 1. Systemarchitektur (PersonaAgent-Framework)

HorosCode agiert als **erster expliziter Skill vor der Technik**: Bevor eine Aufgabe ausgeführt, Code erzeugt oder eine Oberfläche gerendert wird, übersetzt die Architektur die individuelle Wahrnehmungsarchitektur der nutzenden Person in deterministische Prompt- und UI-Direktiven.

### 1.1 Kernkomponenten

#### 1. Episodisches Gedächtnis (`episodic_memory`)
Speichert zeitlich geordnete, sitzungsbezogene Interaktionsereignisse mit geringer Latenz:
- **Sitzungsereignisse:** Abgeschlossene Schritte, gewählte Darstellungstiefe, genutzte Panels (z. B. Diff-/Log-Panel, Park-Slot).
- **Reibungs-Signale:** Explizite Nutzer-Signale („zu viel auf einmal“, „zu ungenau“, „Überblick verloren“) sowie implizite Reibung (sofortige Rückfrage wegen Überlänge, abgebrochene Antwort, wiederholtes Nachhaken).
- **Interaktionsmuster:** Welche Antwortblöcke, Satzlängen und Rückfrage-Takte erfolgreich zum nächsten Schritt führten und welche abgebrochen oder korrigiert wurden.
- **Lebenszyklus:** Begrenztes Schiebefenster (`episodic_window_size`, Standard: 10 Ereignisse) für schnelles Kontext-Retrieval; wiederkehrende Muster werden über eine Konsolidierungsregel ins semantische Gedächtnis übernommen.

#### 2. Semantisches Gedächtnis (`semantic_memory`)
Speichert stabile, sitzungsübergreifende Konfigurationen und Regelstände:
- **Aktives `perception_profile`:** Versionierter Profilstand (`semantic_profile_version`) mit Primär- und optionalem Sekundärtyp, Gewichtung, Interaktions-Parametern und Profil-UI-Flags.
- **Denkfiguren & Filter-Regeln:** Explizit bestätigte Arbeitsregeln (z. B. „immer zuerst Gesamtstruktur, dann Code“, „maximal eine Rückfrage pro Schritt“).
- **Profil-Historie:** Nachvollziehbare Änderungsliste (Diffs über Versionen), sodass jede Anpassung aus dem Test-Time-Alignment rückgängig gemacht werden kann.
- **Datensparsamkeit:** Ausschließlich funktionale Konfigurationsdaten der nutzenden Person; keine Daten unbeteiligter Dritter.

#### 3. System-Prompt-Generator (`prompt_generator`)
Erzeugt für jede Nutzer-Profilversion einen **einzigartigen, deterministisch zusammengesetzten System-Prompt**. Die Komposition folgt einer festen, unveränderlichen Slot-Hierarchie (obere Schichten können von unteren nicht überschrieben werden):

| Slot | Schicht | Inhalt | Überschreibbar? |
| --- | --- | --- | --- |
| 1 | Guardrails | Kein Medizinprodukt, keine Diagnosen/Therapieversprechen, keine Drittdaten | Nein (hart fixiert) |
| 2 | Globale UI-Invarianten | Fixierter Rahmen, kein Scroll-in-Scroll, definierte Scroll-Panels, Vogelperspektive, stabile Geometrie | Nein (hart fixiert) |
| 3 | Skill-Kern | `HOROSCODE_PERCEPTION_FIRST (v1.1)` inkl. Arbeitszyklus Verstehen → Übersetzen → Anwenden | Nein (versioniert) |
| 4 | Profil-Constraints | Primärtyp + optionaler Sekundärtyp mit Gewichtung und Konfliktregel (`primary_wins_invariants_override_all`) | Über Profil-Update |
| 5 | Semantische Regeln | Persistierte Nutzer-Filterregeln und stabile Präferenzen aus `semantic_memory` | Über Konsolidierung |
| 6 | Episodischer Kontext | Kompakte relevante Sitzungssignale aus `episodic_memory` (Schiebefenster) | Sitzungsweise |
| 7 | Laufzeit-Overrides | Aktive Korrekturen aus dem Test-Time-Alignment-Loop (`alignment_events`) | Sofort zur Laufzeit |

Jeder generierte System-Prompt erhält einen reproduzierbaren SHA-256-Hash (`prompt_template_hash`), der für Audits, Tests und Reproduzierbarkeit gespeichert wird.

#### 4. Action-Modul (`action_module`)
Übersetzt die Kombination aus **aktivem `perception_profile`** und **aktueller Nutzeraufgabe** in zwei getrennte, maschinenlesbare Ausgabe-Kanäle:
1. **Interaktions- & Text-Direktiven:** Satzlängengrenze, Anzahl erlaubter Rückfragen, Taktraster (`cadence_structure`), Kontrolltiefe (z. B. explizite Annahmen, Typen, Diffs, Testfälle) und Progressive-Disclosure-Stufe.
2. **UI-Layout-Direktiven:** Deklarative Konfiguration für den Client-Renderer (z. B. welche inneren Panels aktiv sind, welche davon scrollen dürfen, ob Animationen deaktiviert sind, ob Park-Slot, Diff-/Log-Panel oder Diagramm-Canvas eingeblendet werden). Das Action-Modul validiert vor jeder Ausgabe hart gegen die globalen UI-Invarianten.

#### 5. Test-Time-Alignment-Loop (`alignment_loop`)
Regelt die unmittelbare Laufzeit-Korrektur ohne Modell-Finetuning, sobald Reibung erkannt wird:
1. **Erkennung (Trigger):** Klassifikation expliziter Signale:
   - `overload_too_much` („zu viel auf einmal“, „überladen“) → Satzlänge senken, `progressive_disclosure_level` erhöhen, `max_questions_per_step = 1`, `allow_parallel_options = false`.
   - `insufficient_precision` („zu ungenau“, „wo sind die Details/Diffs?“) → `control_depth = "full_traceability"`, `explicit_assumptions = true`, `diff_log_panel_enabled = true`.
   - `lost_overview` („ich verliere den Überblick“) → Vogelperspektive/Strukturblock nach oben ziehen, `single_active_focus_area = true`, `cadence_structure` auf klare Hierarchie/Schritte stellen.
   - `pace_mismatch` („zu schnell“ / „zu kleinteilig“) → Taktraster und Disclosure-Stufe nachjustieren.
   - `scope_drift` („Nebenidee, aber nicht verzetteln“) → `park_slot_enabled = true`, Nebenidee im Park-Slot sichern, Hauptfokus halten.
2. **Sofortiger Patch:** Erzeugt einen validierten JSON-Patch auf `perception_profile` (niemals auf Slot 1 Guardrails oder Slot 2 UI-Invarianten).
3. **Protokollierung:** Schreibt ein `alignment_event` in `alignment_events` sowie ins episodische Gedächtnis.
4. **Prompt-Neuberechnung:** Der System-Prompt-Generator berechnet Slot 7 sofort neu.
5. **Ein-Satz-Bestätigung:** Der Agent bestätigt die Regeländerung in genau einem Satz und setzt erst danach die eigentliche Aufgabe fort.
6. **Konsolidierung:** Tritt eine Korrektur wiederholt auf (z. B. ≥ 2 Sitzungen) oder wird vom Nutzer bestätigt, wird sie als `persisted_semantic` ins semantische Gedächtnis übernommen (`semantic_profile_version + 1`).

---

### 1.2 Architekturdiagramme

#### ASCII-Architekturübersicht

```text
+-----------------------------------------------------------------------------------+
|                               NUTZENDE PERSON                                     |
|   [Onboarding: max. 4 Fragen]   [Aufgabe / Prompt]   [Reibungssignal zur Laufzeit]|
+---------------+-------------------------+--------------------------+--------------+
                |                         |                          |
                v                         v                          v
+-------------------------------+  +--------------+   +-----------------------------+
|   Phase 1 & 2: VERSTEHEN &    |  |   AUFGABEN-  |   |   TEST-TIME-ALIGNMENT-LOOP  |
|   ÜBERSETZEN (Profil-Builder) |  |   EINGANG    |   |  (Trigger -> Patch -> Log)  |
+---------------+---------------+  +------+-------+   +------+---------------+------+
                |                         |                  |               |
                v                         |                  | Patch         | Event
+-------------------------------+         |                  v               v
|    SEMANTISCHES GEDÄCHTNIS    |<--------+------------------+   +----------------------+
|  - perception_profile (v1.0)  |         |                      | EPISODISCHES         |
|  - stabile Filter & Regeln    |<--------+--- Konsolidierung ---+ GEDÄCHTNIS           |
|  - Profil-Historie            |         |                      | - Sitzungsereignisse |
+---------------+---------------+         |                      | - Reibungsmuster     |
                |                         |                      +----------+-----------+
                +------------+------------+---------------------------------+
                             |
                             v
           +---------------------------------------------+
           |       SYSTEM-PROMPT-GENERATOR               |
           |  [1] Guardrails (fix)                       |
           |  [2] Globale UI-Invarianten (fix)           |
           |  [3] Skill HOROSCODE_PERCEPTION_FIRST       |
           |  [4] Primär-/Sekundärtyp + Gewichtung       |
           |  [5] Semantische Regeln                     |
           |  [6] Episodisches Fenster                   |
           |  [7] Laufzeit-Overrides -> sha256-Hash      |
           +----------------------+----------------------+
                                  |
                                  v
           +---------------------------------------------+
           |              ACTION-MODUL                   |
           |  Übersetzt Profil + Aufgabe in:             |
           |  (A) Text-/Interaktions-Direktiven          |
           |  (B) UI-Layout-Direktiven (Invariant-Check) |
           +---------+-------------------------+---------+
                     |                         |
                     v                         v
      +-----------------------------+  +------------------------------------+
      |  ANTWORT- & RÜCKFRAGE-      |  |  UI-RENDERER (Fixierter Rahmen)    |
      |  AUSGABE (Takt, Satzlänge,  |  |  - Außenrahmen fest im Viewport    |
      |  Kontrolltiefe, 1 Fokus)    |  |  - Permanente Vogelperspektive     |
      +-----------------------------+  |  - Kein Scroll-in-Scroll           |
                                       |  - Nur erlaubte Innen-Panels       |
                                       +------------------------------------+
```

#### Mermaid-Architekturdiagramm

```mermaid
flowchart TB
    U[Nutzende Person] -->|Max. 4 Onboarding-Fragen| OB[Verstehen & Übersetzen: Profil-Builder]
    U -->|Aufgabe / Anfrage| AM[Action-Modul]
    U -->|Reibungssignal| TTA[Test-Time-Alignment-Loop]

    OB -->|Initiales perception_profile| SM[(Semantisches Gedächtnis)]
    TTA -->|Validierter Profil-Patch| SM
    TTA -->|alignment_event| EM[(Episodisches Gedächtnis)]
    EM -->|Konsolidierung wiederkehrender Muster| SM

    SM --> SPG[System-Prompt-Generator
Deterministische 7-Slot-Komposition]
    EM --> SPG
    TTA -->|Slot 7: Laufzeit-Override| SPG

    SPG -->|Einzigartiger System-Prompt + SHA-256| AM

    AM -->|Text- & Interaktions-Direktiven| OUT[Agenten-Antwort
Takt, Satzlänge, Kontrolltiefe]
    AM -->|UI-Layout-Direktiven + Invariant-Check| UI[UI-Renderer
Fixierter Rahmen, Vogelperspektive,
kein Scroll-in-Scroll]

    OUT -->|Sitzungsergebnis| EM
    UI -->|Interaktionsfeedback| EM
```

---

### 1.3 End-to-End-Datenfluss (Verstehen → Übersetzen → Anwenden)

1. **Verstehen (Onboarding):**
   - Liegt noch kein `perception_profile` vor, stellt der Agent maximal vier präzise Anfangsfragen (Reiz-/Strukturfilter, primäre Denkfigur, Rückfrage-Takt, Kontrolltiefe).
   - Die Antworten werden als strukturiertes Onboarding-Ereignis im episodischen Gedächtnis protokolliert.
2. **Übersetzen (Profil-Ableitung & Prompt-Komposition):**
   - Der Profil-Builder leitet aus den Antworten genau einen Primärtyp (`primary_type`) und optional einen Sekundärtyp (`secondary_type`) gemäß v1.1-Punkte-Matrix (Tie-Break-Vorrang, Sekundärtyp ab ≥ 4 Punkten) ab; die Gewichtung (`primary_weight + secondary_weight = 1.0`) wird daraus abgeleitet.
   - Das resultierende `perception_profile` wird gegen das JSON-Schema (v1.0) validiert und im semantischen Gedächtnis gespeichert.
   - Der System-Prompt-Generator setzt deterministisch die 7 Slots zusammen und erzeugt den `prompt_template_hash`.
3. **Anwenden (Ausführung & UI-Steuerung):**
   - Bei jeder Aufgabe kombiniert das Action-Modul den generierten System-Prompt mit der konkreten Anfrage.
   - Es liefert synchron die angepasste Antwort (z. B. kurze Sätze, eine Rückfrage, Diff-Ausgabe) sowie die UI-Direktiven für den fixierten Rahmen (nur definierte Innen-Panels scrollen, permanente Vogelperspektive).
   - Nach jedem Schritt wird das Ergebnis im episodischen Gedächtnis abgelegt; bei einem Reibungssignal greift sofort der Test-Time-Alignment-Loop, bestätigt die neue Regel in einem Satz und führt die Aufgabe mit aktualisiertem Profil fort.

---

## 2. Vollständiges JSON-Schema für `perception_profile` (v1.0)

### 2.1 Ergänzende Validierungsregeln (Schema-Invarianten)

> **Klassifikation gemäß v1.1 (verbindlich):** Primär- und Sekundärtyp werden deterministisch über die Punkte-Matrix aus F1–F4 (`wahrnehmung-skill-v1.1.md`) bestimmt: Primärtyp = höchste Punktzahl; bei Gleichstand fester Vorrang `sensory_shield` > `detail_control` > `associative_focus` > `visual_spatial` > `auditory_cadence`; Sekundärtyp = Zweitplatzierter nur bei ≥ 4 Punkten, sonst `null`. Die Felder `primary_weight`/`secondary_weight` sind eine **abgeleitete Darstellung** der Punkteverteilung (normiert: Punkte des Typs / Summe Primär+Sekundär; ohne Sekundärtyp 1.0/0.0) und steuern die Klassifikation nicht.

Zusätzlich zu den strukturellen JSON-Schema-Regeln (Draft 2020-12) prüft der Profil-Validator zur Laufzeit folgende logische Invarianten:
1. **Gewichtungssumme:** `classification.primary_weight + classification.secondary_weight === 1.0`.
2. **Sekundärtyp-Konsistenz:** Ist `secondary_type === null`, muss `secondary_weight === 0.0` und `primary_weight === 1.0` gelten. Ist `secondary_type !== null`, muss `secondary_type !== primary_type` und `secondary_weight > 0.0` gelten.
3. **Scroll-Panel-Kopplung:** `diff_log_panel` darf nur in `ui_invariants.allowed_scroll_panels` stehen, wenn `profile_ui_flags.diff_log_panel_enabled === true` ist; analog gilt dies für `park_slot_panel` und `park_slot_enabled`.
4. **Patch-Schutz im Test-Time-Alignment:** JSON-Pointer in `alignment_events[].applied_patch[].path` dürfen niemals auf `/guardrails/*` oder die fixierten Konstanten unter `/ui_invariants/*` zeigen.

### 2.2 JSON-Schema (Draft 2020-12)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://horoscode.de/schemas/perception-profile-v1.0.schema.json",
  "title": "HorosCode perception_profile (v1.0)",
  "description": "Rein funktionale Arbeits- und UI-Konfiguration für den Wahrnehmungsagenten (HorosCode). Kein Medizinprodukt, keine Diagnostik.",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "schema_version",
    "profile_id",
    "created_at",
    "updated_at",
    "classification",
    "interaction_params",
    "ui_invariants",
    "profile_ui_flags",
    "memory_refs",
    "alignment_events",
    "guardrails"
  ],
  "properties": {
    "schema_version": {
      "type": "string",
      "const": "1.0",
      "description": "Feste Schema-Version für Determinismus und Migrationsfähigkeit."
    },
    "profile_id": {
      "type": "string",
      "pattern": "^hp_[a-zA-Z0-9_-]{8,64}$",
      "description": "Eindeutige technische Profil-ID ohne Klarnamen oder Drittdaten."
    },
    "created_at": {
      "type": "string",
      "format": "date-time"
    },
    "updated_at": {
      "type": "string",
      "format": "date-time"
    },
    "classification": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "primary_type",
        "primary_weight",
        "secondary_type",
        "secondary_weight",
        "conflict_resolution"
      ],
      "properties": {
        "primary_type": {
          "$ref": "#/$defs/thinking_type",
          "description": "Dominanter Denk- und Wahrnehmungs-Konfigurationstyp."
        },
        "primary_weight": {
          "type": "number",
          "minimum": 0.5,
          "maximum": 1,
          "description": "Gewichtung des Primärtyps (bei fehlendem Sekundärtyp exakt 1.0)."
        },
        "secondary_type": {
          "oneOf": [
            {
              "$ref": "#/$defs/thinking_type"
            },
            {
              "type": "null"
            }
          ],
          "description": "Optionaler Sekundärtyp; falls gesetzt, muss er ungleich primary_type sein."
        },
        "secondary_weight": {
          "type": "number",
          "minimum": 0,
          "maximum": 0.5,
          "description": "Gewichtung des Sekundärtyps (0.0 falls secondary_type = null; primary_weight + secondary_weight = 1.0)."
        },
        "conflict_resolution": {
          "type": "string",
          "const": "primary_wins_invariants_override_all",
          "description": "Globale UI-Invarianten und Guardrails schlagen alles; darunter gewinnt der Primärtyp vor dem Sekundärtyp."
        }
      }
    },
    "interaction_params": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "sentence_length_mode",
        "max_sentence_words",
        "max_questions_per_step",
        "control_depth",
        "progressive_disclosure_level",
        "cadence_structure",
        "allow_parallel_options",
        "explicit_assumptions",
        "read_aloud_friendly"
      ],
      "properties": {
        "sentence_length_mode": {
          "type": "string",
          "enum": [
            "short_strict",
            "balanced",
            "structured_detailed"
          ]
        },
        "max_sentence_words": {
          "type": "integer",
          "minimum": 8,
          "maximum": 35,
          "description": "Ziel-Obergrenze für Wörter pro Satz zur Steuerung der kognitiven Last."
        },
        "max_questions_per_step": {
          "type": "integer",
          "minimum": 1,
          "maximum": 4,
          "description": "Maximale Anzahl von Rückfragen pro Interaktionsschritt."
        },
        "control_depth": {
          "type": "string",
          "enum": [
            "summary_with_rationale",
            "standard_trace",
            "full_traceability"
          ],
          "description": "Tiefe der Nachvollziehbarkeit (Kurzbegründung bis Typen, Diffs, Logs, Tests)."
        },
        "progressive_disclosure_level": {
          "type": "string",
          "enum": [
            "off",
            "moderate",
            "strict"
          ],
          "description": "Steuert, wie stark Sekundärdetails eingeklappt und erst auf Abruf gezeigt werden."
        },
        "cadence_structure": {
          "type": "string",
          "enum": [
            "uniform_blocks",
            "spatial_hierarchy",
            "numbered_steps",
            "verification_gates",
            "checkpoint_focus"
          ],
          "description": "Struktur- und Taktraster der Antworten."
        },
        "allow_parallel_options": {
          "type": "boolean",
          "description": "Ob mehrere Optionen gebündelt in einem Schritt gezeigt werden dürfen."
        },
        "explicit_assumptions": {
          "type": "boolean",
          "description": "Pflicht zur expliziten Benennung aller Annahmen, Voraussetzungen und Grenzen."
        },
        "read_aloud_friendly": {
          "type": "boolean",
          "description": "Optimierung auf vorlesetaugliche, klar gegliederte Sätze ohne verschachtelte Nebensatzketten."
        }
      }
    },
    "ui_invariants": {
      "type": "object",
      "additionalProperties": false,
      "description": "Unveränderliche globale UI-Invarianten für alle Profile.",
      "required": [
        "fixed_outer_frame",
        "forbid_scroll_in_scroll",
        "allowed_scroll_panels",
        "persistent_birdseye_view",
        "predictable_geometry_no_layout_shift"
      ],
      "properties": {
        "fixed_outer_frame": {
          "type": "boolean",
          "const": true
        },
        "forbid_scroll_in_scroll": {
          "type": "boolean",
          "const": true
        },
        "allowed_scroll_panels": {
          "type": "array",
          "minItems": 1,
          "maxItems": 3,
          "uniqueItems": true,
          "items": {
            "type": "string",
            "enum": [
              "main_content_panel",
              "diff_log_panel",
              "park_slot_panel"
            ]
          },
          "description": "Ausschließlich diese explizit abgegrenzten inneren Panels dürfen scrollen."
        },
        "persistent_birdseye_view": {
          "type": "boolean",
          "const": true
        },
        "predictable_geometry_no_layout_shift": {
          "type": "boolean",
          "const": true
        }
      }
    },
    "profile_ui_flags": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "disable_animations",
        "high_contrast_low_density",
        "park_slot_enabled",
        "diff_log_panel_enabled",
        "diagram_canvas_enabled",
        "sequential_focus_tts_enabled",
        "single_active_focus_area"
      ],
      "properties": {
        "disable_animations": {
          "type": "boolean",
          "description": "Konstante Hintergrundschicht ohne Bewegung, Übergänge oder visuelle Unruhe."
        },
        "high_contrast_low_density": {
          "type": "boolean",
          "description": "Hohe Kontrastklarheit bei reduzierter Elementdichte."
        },
        "park_slot_enabled": {
          "type": "boolean",
          "description": "Fester Park-Slot im Rahmen zum Zwischenspeichern von Nebenideen."
        },
        "diff_log_panel_enabled": {
          "type": "boolean",
          "description": "Dediziertes Diff-, Log- und Prüf-Panel innerhalb des festen Rahmens."
        },
        "diagram_canvas_enabled": {
          "type": "boolean",
          "description": "Diagramm- und Node-Canvas-Ansicht für räumliche Zusammenhänge."
        },
        "sequential_focus_tts_enabled": {
          "type": "boolean",
          "description": "Sprachausgabe-Unterstützung und sequenzielle Fokusführung."
        },
        "single_active_focus_area": {
          "type": "boolean",
          "description": "Begrenzt die Ansicht auf genau einen aktiven Hauptfokusbereich."
        }
      }
    },
    "memory_refs": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "semantic_profile_version",
        "prompt_template_hash",
        "episodic_window_size"
      ],
      "properties": {
        "semantic_profile_version": {
          "type": "integer",
          "minimum": 1
        },
        "prompt_template_hash": {
          "type": "string",
          "pattern": "^sha256:[a-f0-9]{64}$",
          "description": "Deterministischer Hash des erzeugten System-Prompts für diese Profilversion."
        },
        "episodic_window_size": {
          "type": "integer",
          "minimum": 1,
          "maximum": 50,
          "description": "Anzahl jüngster Sitzungsereignisse, die für das Kontext-Retrieval berücksichtigt werden."
        }
      }
    },
    "alignment_events": {
      "type": "array",
      "description": "Chronologisches Laufzeit-Anpassungs-Log (Test-Time-Alignment).",
      "items": {
        "$ref": "#/$defs/alignment_event"
      }
    },
    "guardrails": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "functional_config_only",
        "non_medical_disclaimer_active",
        "third_party_data_prohibited"
      ],
      "properties": {
        "functional_config_only": {
          "type": "boolean",
          "const": true
        },
        "non_medical_disclaimer_active": {
          "type": "boolean",
          "const": true
        },
        "third_party_data_prohibited": {
          "type": "boolean",
          "const": true
        }
      }
    }
  },
  "$defs": {
    "thinking_type": {
      "type": "string",
      "enum": [
        "sensory_shield",
        "visual_spatial",
        "auditory_cadence",
        "detail_control",
        "associative_focus"
      ]
    },
    "alignment_event": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "event_id",
        "timestamp",
        "trigger_signal",
        "friction_category",
        "applied_patch",
        "confirmation_sentence",
        "scope",
        "reverted"
      ],
      "properties": {
        "event_id": {
          "type": "string",
          "pattern": "^ae_[0-9]{4,}$"
        },
        "timestamp": {
          "type": "string",
          "format": "date-time"
        },
        "trigger_signal": {
          "type": "string",
          "minLength": 2,
          "maxLength": 240,
          "description": "Wörtliches oder normalisiertes Reibungssignal aus der Sitzung."
        },
        "friction_category": {
          "type": "string",
          "enum": [
            "overload_too_much",
            "insufficient_precision",
            "lost_overview",
            "pace_mismatch",
            "scope_drift"
          ]
        },
        "applied_patch": {
          "type": "array",
          "minItems": 1,
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": [
              "path",
              "previous_value",
              "new_value"
            ],
            "properties": {
              "path": {
                "type": "string",
                "description": "JSON-Pointer auf das geänderte Feld (nicht auf unveränderliche Invarianten/Guardrails)."
              },
              "previous_value": {},
              "new_value": {}
            }
          }
        },
        "confirmation_sentence": {
          "type": "string",
          "minLength": 10,
          "maxLength": 240,
          "description": "Ein-Satz-Bestätigung der Regeländerung vor Fortsetzung der Aufgabe."
        },
        "scope": {
          "type": "string",
          "enum": [
            "session_only",
            "persisted_semantic"
          ]
        },
        "reverted": {
          "type": "boolean"
        }
      }
    }
  }
}
```

---

### 2.3 Konkretes Beispiel-JSON (`sensory_shield` + `detail_control`)

Das folgende Beispiel zeigt ein vollständig validiertes Profil für eine Person mit Primärtyp **Reizschutz (`sensory_shield`, Gewicht 0.7)** und Sekundärtyp **Detail- / Kontroll-Denker (`detail_control`, Gewicht 0.3)** inklusive eines bereits erfolgten Test-Time-Alignment-Events:

```json
{
  "schema_version": "1.0",
  "profile_id": "hp_dev_01k9x4m2",
  "created_at": "2026-12-20T11:30:00+01:00",
  "updated_at": "2026-12-20T11:48:00+01:00",
  "classification": {
    "primary_type": "sensory_shield",
    "primary_weight": 0.7,
    "secondary_type": "detail_control",
    "secondary_weight": 0.3,
    "conflict_resolution": "primary_wins_invariants_override_all"
  },
  "interaction_params": {
    "sentence_length_mode": "short_strict",
    "max_sentence_words": 14,
    "max_questions_per_step": 1,
    "control_depth": "full_traceability",
    "progressive_disclosure_level": "strict",
    "cadence_structure": "uniform_blocks",
    "allow_parallel_options": false,
    "explicit_assumptions": true,
    "read_aloud_friendly": false
  },
  "ui_invariants": {
    "fixed_outer_frame": true,
    "forbid_scroll_in_scroll": true,
    "allowed_scroll_panels": [
      "main_content_panel",
      "diff_log_panel"
    ],
    "persistent_birdseye_view": true,
    "predictable_geometry_no_layout_shift": true
  },
  "profile_ui_flags": {
    "disable_animations": true,
    "high_contrast_low_density": true,
    "park_slot_enabled": false,
    "diff_log_panel_enabled": true,
    "diagram_canvas_enabled": false,
    "sequential_focus_tts_enabled": false,
    "single_active_focus_area": true
  },
  "memory_refs": {
    "semantic_profile_version": 2,
    "prompt_template_hash": "sha256:4b8e2f91c0d7a3e51289b4f60c3d1e7a9f2b5c8d0e1f3a4b6c7d8e9f0a1b2c3d",
    "episodic_window_size": 10
  },
  "alignment_events": [
    {
      "event_id": "ae_0001",
      "timestamp": "2026-12-20T11:48:00+01:00",
      "trigger_signal": "Zu viel auf einmal, bitte kürzer und erst den Diff zeigen.",
      "friction_category": "overload_too_much",
      "applied_patch": [
        {
          "path": "/interaction_params/max_sentence_words",
          "previous_value": 18,
          "new_value": 14
        },
        {
          "path": "/interaction_params/progressive_disclosure_level",
          "previous_value": "moderate",
          "new_value": "strict"
        }
      ],
      "confirmation_sentence": "Regel angepasst: Ich kürze Sätze auf maximal 14 Wörter, klappe Details strikt ein und zeige den Diff im eigenen Panel.",
      "scope": "persisted_semantic",
      "reverted": false
    }
  ],
  "guardrails": {
    "functional_config_only": true,
    "non_medical_disclaimer_active": true,
    "third_party_data_prohibited": true
  }
}
```

---

## 3. Verbindliche Guardrails

Diese Grenzen sind als unveränderliche Schicht (Slot 1 im System-Prompt sowie `guardrails`-Objekt im Schema) technisch erzwungen und gelten für alle Module, Prototypen und Texte des Wahrnehmungsagenten:

1. **Rein funktionale Technik- und UI-Konfiguration:** `perception_profile` beschreibt ausschließlich Arbeits-, Interaktions- und Oberflächen-Präferenzen (Filter, Tempo, Rückfrage-Takt, Kontrolltiefe, Layout-Flags).
2. **Ausdrücklich kein Medizinprodukt:** Der Wahrnehmungsagent stellt keine medizinischen oder psychologischen Diagnosen, nimmt keine klinischen Bewertungen vor und gibt keine Therapie-, Behandlungs- oder Heilversprechen ab. Begriffe wie AVWS oder Reizüberflutung dienen ausschließlich als sachlicher Referenzrahmen für Reizschutz-Konfigurationen, nicht als Befund.
3. **Keine Drittdaten:** Weder im episodischen noch im semantischen Gedächtnis dürfen personenbezogene oder sensible Daten unbeteiligter Dritter verarbeitet oder gespeichert werden. Profil-IDs sind pseudonymisiert (`hp_*`).
4. **Keine Rap- oder Musikbezüge:** Alle System-Prompts, Beispiele, UI-Texte und Dokumentationen bleiben frei von Rap- oder Musikbezügen.
5. **Faktentreue ohne erfundene Zahlen oder Zusagen:** Keine erfundenen Metriken, Studienwerte, Nutzerzahlen, Förder- oder Partnerzusagen; offene Punkte bleiben explizit als solche markiert.
