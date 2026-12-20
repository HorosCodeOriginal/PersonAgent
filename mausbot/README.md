# MausBot – Vollwertiger Arbeitsbereich (`mausbot/`)

Dieser Ordner ist der dedizierte Arbeits-, Anweisungs- und Persona-Bereich für **MausBot** im Repository `HorosCodeOriginal/PersonAgent`. Verwaltet wird er vom Spezialbot **HorosCode MausBot-Steuerung**.

## Struktur

- [`ANWEISUNG.md`](./ANWEISUNG.md) – Zentrale System- und Arbeitsanweisung für MausBot (Rolle, Wahrnehmungs-Gate, Guardrails, UI-Invarianten, Übergabe-Prozess).
- [`personas/`](./personas/README.md) – Direkt ladbare Bot-Personas für alle fünf HorosCode-Denktypen:
  - [`sensory_shield.md`](./personas/sensory_shield.md) – **Reizschutz** (Standard-Solo-Tester-Profil)
  - [`visual_spatial.md`](./personas/visual_spatial.md) – **Visuell-räumlich**
  - [`auditory_cadence.md`](./personas/auditory_cadence.md) – **Auditive Kadenz**
  - [`detail_control.md`](./personas/detail_control.md) – **Detail-Kontrolle**
  - [`associative_focus.md`](./personas/associative_focus.md) – **Assoziativer Fokus**
- `inbox/` – Eingang für Aufgaben, Briefings und konkrete Arbeitsaufträge an MausBot.
- `outbox/` – Ausgang für Ergebnisse, Entwürfe und Statusberichte von MausBot.

## Referenz

Vollständige Skill-Spezifikation: [`docs/skill/wahrnehmung-skill-v1.1.md`](../docs/skill/wahrnehmung-skill-v1.1.md).
