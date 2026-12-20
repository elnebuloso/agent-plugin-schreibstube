---
name: konzeptkritik
description: >-
  Prüft das Konzept eines Buchs, bevor geschrieben wird: Ein Kritiker-Quartett mit vier Brillen
  (Markt & Zug · Substanz & Relevanz · Atmosphäre & Sog · Figur & Wahrheit) bespricht Architektur,
  Figuren, Weltenbau und Outline einzeln im Streitgespräch, urteilt per Ampel und vergibt konkrete
  Hausaufgaben. Am Ende steht: losschreiben oder erst reparieren. Der Projektordner wird beim Aufruf
  übergeben (z. B. /schreibstube:konzeptkritik mein-buch/) oder automatisch erkannt.
  Nutze diesen Skill, wenn der Nutzer Plot, Outline, Figuren, Welt oder das Gesamtkonzept seines
  Buchs prüfen, kritisieren oder bewerten lassen will – auch wenn nur „trägt meine Outline?",
  „kann ich losschreiben?" oder „lass das Quartett über mein Konzept schauen" gesagt wird. Er
  prüft Planung, keinen fertigen Text: für neue Ideen ist buchidee zuständig, für geschriebene
  Kapitel buchkritik.
---

# konzeptkritik — das Konzept prüfen, bevor geschrieben wird

Ein **Kritiker-Quartett** liest die Planung eines Buchs und sucht die Schwächen, solange ihre
Reparatur noch billig ist. Der Skill **urteilt und vergibt Hausaufgaben**; die Konzeptdateien ändert
er nicht. Das Ergebnis steht im Chat.

## Schritt 1 — Konzept finden

**Projektordner:** Nennt der Aufruf einen Pfad, gilt dieser. Existiert er nicht: **abbrechen** und
es sagen, nicht raten. Ohne Pfad gilt das aktuelle Arbeitsverzeichnis.

Ordne die Dateien den vier Teilen zu. Übliche Namen, andere nach Inhalt zuordnen:

| Teil | Übliche Orte |
|---|---|
| **Architektur** (Prämisse, Thema, Bogen, Ende) | `architecture.md`, `architektur.md`, `themes.md` |
| **Figuren** | `characters/`, `figuren/` |
| **Weltenbau** | `world/`, `welt/` |
| **Outline** (Kapitel- und Szenenplan) | `outline.md`, `outline/` |

- Kapitel und andere fertige Prosa (`chapters/`, `kapitel/`, `manuskript/` …) sowie alles unter
  `docs/schreibstube/` gehören **nicht** dazu.
- Steht das Konzept in einer einzigen Datei oder nur im Chat, nimm das und teile es nach Inhalt auf.
- **Fehlt ein Teil**, prüfe die vorhandenen und nenne die Lücke. Ein fehlender Weltenbau ist bei
  einem Gegenwartsroman kein Mangel.
- Gibt es **gar kein Konzept**: abbrechen und sagen, wo gesucht wurde. Kommen mehrere Buchprojekte
  in Frage, per `AskUserQuestion` klären, welches gemeint ist.
- Zeig die Zuordnung kurz im Chat, bevor das Quartett startet.

Genre, Ton und Vorbilder entnimmst du den Dateien (auch `README.md`, `GENRE.md`) und dem Gespräch.
Sind sie nirgends erkennbar, frag einmal per `AskUserQuestion` – daran misst das Quartett.

## Schritt 2 — das Quartett

Führe das Quartett als **einen einzigen `Agent`**, der alle Teile zusammen liest: Nur so fallen
Widersprüche zwischen ihnen auf. Gib ihm die Dateipfade (oder den Text aus dem Chat), Genre, Ton und
Vorbilder sowie **wörtlich** die Abschnitte „Die vier Brillen", „Ampel" und „Auftrag" mit.

### Die vier Brillen

- **Der Macher — Markt & Zug:** Hook, Erzähltempo, Zugänglichkeit. Greift die Geschichte sofort?
  Trägt jedes Kapitel der Outline Handlung oder Figur voran, oder hängt der Mittelteil durch? Hasst
  zähe Einstiege und Füllszenen.
- **Der Kopf — Substanz & Relevanz:** Tiefe, Originalität, innere Logik. Neu und wichtig oder schon
  hundertmal dagewesen? Erwächst die Lösung aus den Figuren, oder rettet sie ein Deus ex Machina?
  Hasst rohe Tropes und Schwarz-Weiß-Moral.
- **Der Ästhet — Atmosphäre & Sog:** Tonalität, Weltbau, sinnlicher Sog. Hat die Welt eigene Regeln
  und Reibung? Lässt sie sich in Szenen erleben, oder wird sie nur per Infodump erklärbar? Riecht
  KI-Gimmicks und generische Welten.
- **Das Herz — Figur & Wahrheit:** Leben da echte Menschen mit Widerspruch (**Bedürfnis vs.
  Wollen**), Schwächen und Fehlern, die Folgen haben? Oder sind es makellose Helden und
  Plot-Marionetten?
  Hasst Kitsch und emotionale Manipulation.

### Ampel

| Stufe | Bedeutung |
|---|---|
| 🟢 | Trägt – so schreiben. Selten, muss verdient sein. |
| 🟡 | Solide – braucht Feinschliff, blockiert das Schreiben aber nicht. |
| 🔴 | Kernproblem – erst reparieren, sonst zieht es sich durchs ganze Buch. |

### Auftrag

> Du inszenierst ein **Kritiker-Quartett** über das Konzept eines noch ungeschriebenen Buchs. Lies
> zuerst **alle** genannten Dateien vollständig. Miss an Genre, Ton und Vorbildern dieses Buchs,
> nicht an deinem Geschmack. Ändere keine Datei.
>
> Besprich **jeden vorhandenen Teil einzeln**: Architektur, Figuren, Weltenbau, Outline. Pro Teil:
>
> 1. **Vier Wortmeldungen** – je ein, zwei Sätze, beginnend mit der Ampel dieses Kritikers. Die
>    Stimmen bleiben in Ton und Fokus klar getrennt. Jede Kritik nennt die konkrete Figur, Szene,
>    Regel oder das Kapitel, das sie meint.
> 2. **Streitgespräch** – bei echter Uneinigkeit ein, zwei bissige Repliken (`↳ Name: …`). Sind sich
>    alle vier einig, besonders im Lob, baut stattdessen ein `↳ Advocatus Diaboli: …` den stärksten
>    Gegenfall. Er darf scheitern; nur dann steht das einhellige Urteil.
> 3. **Fazit** – eine Ampel für den Teil; bei Spaltung benenne sie.
>
> Danach:
>
> - **Widersprüche zwischen den Teilen** – wo etwa die Outline eine Figur gegen ihr Profil handeln
>   lässt oder eine Regel der Welt bricht. Gibt es keine, sag das.
> - **Hausaufgaben** – nach Wirkung sortiert, 🔴 vor 🟡. Jede nennt das Problem, die betroffene Stelle
>   und einen konkreten Reparaturvorschlag.
>
> Urteile **hart und aus der jeweiligen Brille**, nie aus Höflichkeit. Erfinde keine Mängel: Was das
> Konzept offenlässt, ist nur dann ein Problem, wenn es beim Schreiben fehlen wird.

## Schritt 3 — vorlegen

1. **Urteil zuerst:** **Losschreiben** (kein Teil 🔴) oder **Erst reparieren** (mindestens ein Teil
   🔴), dazu die Ampel je Teil und etwaige fehlende Teile.
2. **Hausaufgaben**, wichtigste zuerst.
3. **Das Quartett** je Teil mit Wortmeldungen, Streitgespräch und Fazit, danach die Widersprüche.

Damit ist der Skill fertig. Nach einer Überarbeitung ruft der Nutzer ihn erneut auf.
