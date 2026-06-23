# Bibelweisheiten Story-Generator

Ein Werkzeug, um ruhige WhatsApp-Story-Bilder (1080×1920) mit Bibelweisheiten zu
erstellen. Du gibst **Satz** und **Quelle** ein, wählst einen Stil — und lädst das
fertige Bild als **PNG** herunter.

Basiert auf dem Design **Story-System** (vier Stimmungen) aus Claude Design.

## Benutzung

1. `index.html` im Browser öffnen (Doppelklick genügt, kein Server nötig).
2. **Satz**, **Quelle** und optional die kleine **Überschrift** eingeben.
3. Einen der vier **Stile** wählen:
   - **01 · Cremeweiß** – reduziert, helle, warme Fläche, zentrierte Serifenschrift
   - **02 · Tiefes Schwarz** – edel, dunkler Anthrazit mit Terrakotta-Akzent
   - **03 · Terrakotta** – warme Vollfläche, linksbündige Groteske
   - **04 · Sand & Olive** – editoriales Layout mit Olivstrich
4. **PNG herunterladen** klicken → Bild in voller Auflösung 1080×1920 px.

Die Vorschau aktualisiert sich live. „Textgröße automatisch anpassen" verkleinert
längere Sätze, damit sie sicher ins Bild passen.

## Hinweise

- Schriften: *Spectral* und *DM Sans* (Google Fonts, werden online geladen).
- Der PNG-Export nutzt [`html-to-image`](https://github.com/bubkoo/html-to-image)
  (per CDN). Beim ersten Export bitte kurz warten, bis die Schriften geladen sind.
- Halte die Sätze kurz (max. 2–3 Zeilen) für das beste Ergebnis.

## Dateien

- `index.html` – der Generator (eigenständig, eine Datei).
- `design-reference/` – das ursprüngliche Design `Story-System.dc.html` aus Claude Design.
