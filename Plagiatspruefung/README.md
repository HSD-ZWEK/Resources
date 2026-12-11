# Abgaben auf Übereinstimmungen prüfen

Lernmaterial für Lehrende: Abgaben mit freier Software unter Windows, macOS und GNU/Linux auf Plagiate prüfen, ohne sie hochzuladen. Etwa 30 Minuten mit Übung, elf Seiten.

## Inhalt

- Teil 1: Was Software findet und was nicht
- Teil 2: Das passende Werkzeug wählen (WCopyFind, sim_text, text-matcher, Similarity Texter, JPlag)
- Teil 3: Abgaben Ihrer Teilnehmer*innen vergleichen: Windows mit WCopyFind, GNU/Linux mit sim_text, macOS mit text-matcher
- Teil 4: Übung mit zwei Beispieltexten und Auflösung
- Teil 5: Einen Treffer prüfen, bevor von einem Plagiat die Rede ist

## Dateien

| Datei | Beschreibung |
|---|---|
| [`Plagiatsprüfung-mit-freier-Software.pdf`](Plagiatsprüfung-mit-freier-Software.pdf) | Druckfertige PDF (A4) |
| [`main.tex`](main.tex) | LaTeX-Quellcode (XeLaTeX) |
| [`Uebung/quelle.txt`](Uebung/quelle.txt) | Erfundener Fachtext für die Übung |
| [`Uebung/abgabe.txt`](Uebung/abgabe.txt) | Erfundene Abgabe mit wörtlicher Übernahme, Umschreibung und belegtem Zitat |
| `icons/` | Symbole und Logos |

Gebaut wird mit `latexmk -xelatex -jobname=Plagiatsprüfung-mit-freier-Software main.tex`. Ohne Arial nimmt die Vorlage Liberation Sans.

## Lizenz

CC BY 4.0, Christian-Maximilian Steier, ZWEK, Hochschule Düsseldorf. Die Logos von HSD und ZWEK sind ausgenommen.
