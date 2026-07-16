# Organizy

Lokale Desktop-Software zur PDF-Verwaltung: Ordner einbinden, PDFs indexieren, OCR im Batch, Duplikate (auch bei Scans) erkennen — ohne die Originaldateien unnötig anzufassen.

## Ziele

- **Quellen einbinden:** Ordner oder ganze Laufwerke auswählen; nur scannen/indexieren, Originale bleiben unberührt.
- **OCR-Batch:** Eingebundene PDFs nachträglich mit OCR versehen (mehrere Engines wählbar).
- **Schnellcheck:** Rechtsklick auf eine PDF → „Ist die schon woanders?“ (Index + Ähnlichkeitsvergleich).
- **Ordnung:** Duplikate finden, aber Entscheidungen dem Nutzer lassen (löschen / behalten / Verknüpfung).

## Geplante Phasen

1. **Index** — Quellen, rekursiver PDF-Scan, Metadaten + Hashes in lokaler DB
2. **OCR** — Batch-Pipeline mit austauschbaren Engines (Tesseract → bessere Offline-Modelle)
3. **Duplikate** — exakt (Hash) + nah-ähnlich (Seitenbilder / Text nach OCR)
4. **Shell** — Windows-Rechtsklick „Organizy-Schnellcheck“
5. **Assistent** — Vorschläge zu Verknüpfungen vs. Kopien, ohne Autodelete

## Technik (Vorschlag)

| Bereich | Richtung |
|--------|----------|
| App | Desktop (z. B. Tauri oder Electron) + lokaler Worker |
| Index | SQLite (Pfade, Größen, Seiten, Hashes, OCR-Status) |
| OCR | Pipeline mit mehreren Offline-Engines |
| Duplikate | SHA-256 + perceptual Hash der gerenderten Seiten + Textähnlichkeit |

Details und OCR-Vergleich: siehe Chat / spätere `docs/`.

## Status

Repository frisch angelegt. Nächster Schritt: Stack festlegen und Phase 1 (Scanner + Index) umsetzen.
