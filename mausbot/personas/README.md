# Bot-Personas für MausBot (`mausbot/personas/`)

Jede Datei in diesem Ordner definiert eine direkt ladbare **Bot-Persona** für MausBot auf Basis von `HOROSCODE_PERCEPTION_FIRST (v1.1)`. Alle Personas sind rein funktionale Arbeits- und UI-Konfigurationen – keine medizinischen oder psychologischen Kategorien.

| Persona-Datei | ID | Funktionaler Name | Kurzprofil |
|---|---|---|---|
| [`sensory_shield.md`](./sensory_shield.md) | `sensory_shield` | Reizschutz | Standard-Solo-Tester-Profil; ruhige Blöcke, max. 1 Frage, null Animationen |
| [`visual_spatial.md`](./visual_spatial.md) | `visual_spatial` | Visuell-räumlich | Diagramm-/Struktur-zuerst, klare räumliche Gruppen und Abhängigkeiten |
| [`auditory_cadence.md`](./auditory_cadence.md) | `auditory_cadence` | Auditive Kadenz | Sprechbare, sequenzielle Schritt- und Taktfolgen (ohne Musik-/Rap-Bezug) |
| [`detail_control.md`](./detail_control.md) | `detail_control` | Detail-Kontrolle | Strikte Spezifikation, explizite Annahmen, Diffs, Logs und Prüfkriterien |
| [`associative_focus.md`](./associative_focus.md) | `associative_focus` | Assoziativer Fokus | Genau ein aktiver Hauptfokus plus fester Park-Slot für Nebenideen |

**Tie-Break-Priorität bei Gleichstand:** `sensory_shield` > `detail_control` > `associative_focus` > `visual_spatial` > `auditory_cadence`.
