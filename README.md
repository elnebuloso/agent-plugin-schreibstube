# schreibstube

Agent-Plugin zum Schreiben von Büchern: von der ersten Idee bis zum fertigen Manuskript.

## Installation

```bash
claude plugin marketplace add elnebuloso/agent-plugins
claude plugin install schreibstube@elnebuloso
```

Update:

```bash
claude plugin marketplace update elnebuloso
claude plugin update schreibstube@elnebuloso
```

## Skills

### Buchidee – `/schreibstube:buchidee`

Erzeugt fünf frische Buchideen und lässt sie von einem Kritiker-Quartett im Streitgespräch
bewerten – aus einem Startimpuls (Motiv, Genre, ein Bild, ein „Was wäre wenn“) oder ganz ohne.
Am Ende stehen alle Ideen als Pitches, nach Fazit sortiert.

### Buchkritik – `/schreibstube:buchkritik`

Schickt ein fertiges Manuskript durch die volle Kritikerrunde: acht Kritiker begutachten den Text
unabhängig voneinander, der Advocatus Diaboli prüft anschließend die Gutachten, am Ende steht ein
Gesamturteil mit priorisierter Überarbeitungsliste. Der Manuskript-Ordner wird übergeben
(`/schreibstube:buchkritik chapters/`) oder automatisch erkannt; die Gutachten landen in
`docs/schreibstube/buchkritik/<zeitstempel>/`.
