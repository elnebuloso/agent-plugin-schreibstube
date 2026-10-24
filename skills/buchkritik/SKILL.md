---
name: buchkritik
description: >-
  Schickt ein fertiges Manuskript durch die volle Kritikerrunde: acht Kritiker (Sprache, Struktur,
  Figuren, Genre, Leseerlebnis, Subtext, Fakten, Advocatus Diaboli) begutachten den Text unabhängig
  voneinander, der Advocatus prüft in einer zweiten Runde die Gutachten auf zu milde Urteile, und
  am Ende entsteht ein Gesamturteil mit priorisierter Überarbeitungsliste. Der Manuskript-Ordner
  wird beim Aufruf übergeben (z. B. /schreibstube:buchkritik chapters/) oder automatisch erkannt.
  Nutze diesen Skill, wenn der Nutzer sein Manuskript, seinen Roman, seinen Text oder einzelne
  Kapitel begutachten, kritisieren, lektorieren oder bewerten lassen will – auch wenn nur
  „was taugt mein Buch" oder „lass die Kritiker ran" gesagt wird. Er begutachtet fertigen Text;
  für neue Buchideen ist buchidee zuständig.
---

# kritik — die volle Kritikerrunde

Drei Runden über ein Manuskript: **acht unabhängige Gutachten**, dann der **Advocatus als
Meta-Kritiker** über die Gutachten, dann ein **Gesamturteil** mit priorisierter
Überarbeitungsliste. Alles landet in einem Runden-Ordner mit Zeitstempel, damit spätere Runden die
früheren nicht überschreiben und du Fortschritt vergleichen kannst.

## Schritt 0 — Pfade auflösen

Das ist der einzige Schritt, in dem Pfade bestimmt werden. Alle Agenten bekommen sie **fertig
serviert** – so liest garantiert die ganze Runde denselben Text.

**Manuskript-Ordner:**

1. Nennt der Aufruf einen Pfad (`/schreibstube:buchkritik chapters/`), gilt dieser. Existiert er nicht
   oder enthält er keine `.md`-Dateien: **abbrechen** mit klarer Meldung. Nicht raten.
2. Sonst suche Kandidaten – Ordner mit `.md`-Dateien, in dieser Reihenfolge: `chapters/`,
   `manuskript/`, `kapitel/`, `manuscript/`, `text/`.
   - **Genau einer:** nimm ihn und sag im Chat, welchen du nimmst.
   - **Mehrere oder keiner:** frag per `AskUserQuestion`.

**Dateiliste — was zählt als Manuskript:**

- **Rekursiv** alle `.md`-Dateien unter dem Manuskript-Ordner (Unterordner wie `teil-1/` sind
  erlaubt), **alphabetisch sortiert** – Kapitel sind nummeriert benannt.
- **Ausfiltern:** `README.md`, `NOTES.md`, `GENRE.md`, `TODO.md`, alles mit führendem `_` oder `.`
  sowie alles unterhalb eines `docs/schreibstube/`-Ordners. Sonst begutachten acht Kritiker die
  Notizen des Autors als Prosa – oder alte Gutachten früherer Runden.
- Bleibt nach dem Filtern nichts übrig: **abbrechen** und sagen, was gefiltert wurde.
- Die Liste enthält **Pfade, nicht bloße Dateinamen** – relativ zum aktuellen Arbeitsverzeichnis,
  z. B. `chapters/teil-1/01-ankunft.md`. Nur so ist bei Unterordnern eindeutig, wo eine Datei liegt,
  und gleichnamige Dateien in verschiedenen Teilen bleiben unterscheidbar.
- **Zeig die Liste im Chat** (Anzahl + Pfade), bevor die Runde startet. So fällt sofort auf, wenn
  ein Kapitel fehlt oder etwas Fremdes drinsteckt.

**Runden-Ordner:** `<buchprojekt>/docs/schreibstube/buchkritik/<YYYY-MM-DD-HHMM>/`, wobei
`<buchprojekt>` normalerweise der **Elternordner des Manuskript-Ordners** ist (`chapters/` und
`docs/` sind Geschwister). Damit funktioniert der Skill auch, wenn Claude nicht im
Buchprojekt-Root läuft. Ist der Manuskript-Ordner selbst das Projekt-Root (z. B. Aufruf
`/schreibstube:buchkritik .`, Kapitel liegen im Root), ist `<buchprojekt>` dieser Ordner **selbst**,
nicht sein Elternordner – `docs/schreibstube/` entsteht dann direkt darin. Zeitstempel mit
`date +%F-%H%M` holen – minutengenau, weil es mehrere Runden pro Tag geben kann. Existiert der
Ordner schon (gleiche Minute): wiederverwenden, nicht abbrechen.

## Schritt 1 — Runde 1: acht unabhängige Gutachten

Starte **alle acht Agenten über das `Task`-Tool, in einer einzigen Nachricht**, damit sie parallel
laufen:

| Agent | Ausgabe |
|---|---|
| `schreibstube:buchkritiker-handwerker` | `01-handwerker.md` |
| `schreibstube:buchkritiker-dramaturgin` | `02-dramaturgin.md` |
| `schreibstube:buchkritiker-figurenpsychologe` | `03-figurenpsychologe.md` |
| `schreibstube:buchkritiker-genre-expertin` | `04-genre-expertin.md` |
| `schreibstube:buchkritiker-naiver-leser` | `05-naiver-leser.md` |
| `schreibstube:buchkritiker-subtext-kritikerin` | `06-subtext-kritikerin.md` |
| `schreibstube:buchkritiker-fachpruefer` | `07-fachpruefer.md` |
| `schreibstube:buchkritiker-advocatus-diaboli` (**Modus 1**) | `08-advocatus-diaboli-runde-1.md` |

Jeder Auftrag enthält wörtlich:

> **Manuskript** (genau diese Dateien, nichts sonst):
> `<vollständige, sortierte Liste der Dateipfade>`
>
> **Buchprojekt-Ordner:** `<buchprojekt>` – dort liegen Kontextdateien wie `GENRE.md`. Lies daraus
> nur, soweit deine eigenen Instruktionen das vorsehen; sie sind Kontext, nicht Manuskript.
>
> **Schreibe dein Gutachten nach:** `<runden-ordner>/NN-name.md`
>
> Du arbeitest **unabhängig**: Lies die Gutachten der anderen Kritiker **nicht**, auch wenn sie im
> selben Ordner entstehen. Folge im Übrigen deinen eigenen Instruktionen.

Beim Advocatus zusätzlich: **Modus 1 (Erstlektüre).**

Liefert ein Agent nichts, **meldest du das** und läufst mit den vorhandenen Gutachten weiter –
Schritt 2 und 3 nennen die Lücke ausdrücklich.

**Nach Runde 1: Vollständigkeit prüfen.** Sobald alle acht Agenten zurückgemeldet haben, liste den
Runden-Ordner per `Glob` (`<runden-ordner>/*.md`) und gleiche ihn gegen die acht erwarteten
Dateinamen ab (`01-handwerker.md` … `07-fachpruefer.md`, `08-advocatus-diaboli-runde-1.md`). Was
fehlt, **ist** die Lücke – melde sie im Chat. Die so ermittelte Liste der tatsächlich entstandenen
Gutachten ist zugleich die Grundlage für die Aufträge in Schritt 2 und 3.

## Schritt 2 — Runde 2: der Advocatus prüft die Runde

Sobald Runde 1 **durch** ist – vollständig oder nicht –, startest du `schreibstube:buchkritiker-advocatus-diaboli`
über das `Task`-Tool erneut, in **Modus 2**. Sein Auftrag nennt ihm die **explizite Liste der
Runde-1-Gutachten** aus der Vollständigkeitsprüfung (volle Pfade, `01`–`07`, ohne sein eigenes
`08`) – nie den Ordner als Ganzes, sonst müsste er selbst globben und könnte in einem
wiederverwendeten Runden-Ordner versehentlich ein altes `09-…runde-2.md` mitlesen. War Runde 1
unvollständig, nennt der Auftrag zusätzlich ausdrücklich, **welches Gutachten fehlt**:

> **Modus 2 (Gutachten-Prüfung).**
>
> **Gutachten der ersten Runde** (genau diese Dateien, dein eigenes
> `08-advocatus-diaboli-runde-1.md` ist bewusst ausgenommen):
> `<vollständige, sortierte Liste der tatsächlich entstandenen Gutachten 01–07>`
> (Fehlt eines: `<welches Gutachten fehlt>`.)
>
> **Manuskript** (zum Belegen deiner Einwände am Text):
> `<vollständige, sortierte Liste der Dateipfade>`
>
> **Buchprojekt-Ordner:** `<buchprojekt>` – dort liegen Kontextdateien wie `GENRE.md`. Lies daraus
> nur, soweit deine eigenen Instruktionen das vorsehen; sie sind Kontext, nicht Manuskript.
>
> **Schreibe nach:** `<runden-ordner>/09-advocatus-diaboli-runde-2.md`

## Schritt 3 — Runde 3: das Gesamturteil

Das machst **du selbst**, kein Agent. Lies genau die Gutachten, die tatsächlich entstanden sind –
die Liste aus der Vollständigkeitsprüfung in Schritt 1 plus `09-advocatus-diaboli-runde-2.md` aus
Schritt 2 – und schreibe `<runden-ordner>/00-gesamturteil.md`:

1. **Einigkeiten** – Punkte, in denen sich mehrere Kritiker einig sind
2. **Widersprüche** zwischen den Gutachten, jeweils mit deiner Einschätzung, wer recht hat
3. **Die drei wichtigsten Stärken**, die beim Überarbeiten **geschützt** werden müssen
4. **Priorisierte Überarbeitungsliste**: erst strukturelle Eingriffe, dann Figuren, dann Sprache

Fehlt ein Gutachten aus Runde 1, benenne die Lücke hier.

## Schritt 4 — Meldung

Kurz im Chat: welcher Manuskript-Ordner gelesen wurde, wo die Runde liegt, welche Gutachten fertig
sind. **Erzähl die Gutachten nicht nach** – sie stehen in den Dateien. Wer mag, liest ab
`00-gesamturteil.md`.
