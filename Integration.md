# Integration in den Projektalltag

## Mit Git

Dokumentation wird zusammen mit der zugehörigen Umsetzung versioniert. Ein
guter Commit enthält Code und die konkret betroffenen Dokumentationsaussagen.
Bei größeren Entscheidungen kann ein eigener, klar benannter Dokumentations-
Commit sinnvoll sein.

## Mit Tests und Releases

- Nach Tests Ergebnis und Grenze dokumentieren.
- Vor einem Release offene kritische Risiken und Abhängigkeiten prüfen.
- Nach einem Deployment erst dann „bereitgestellt“ dokumentieren, wenn der
  Zielzustand tatsächlich geprüft wurde.
- Ein lokaler Build oder HTTP-Status allein belegt keine vollständige Funktion.

## Mit Aufgabenlisten

Eine Aufgabenliste beantwortet „Was ist zu tun?“. Living Documentation
beantwortet „Warum, in welchem Kontext und nach welchem aktuellen Stand?“. Ein
Todo sollte auf die relevante Spezifikation oder Entscheidung verweisen, aber
die Spezifikation nicht durch einen kurzen Aufgabentext ersetzen.

## Mit Autopilot

Bei einem autonomen `$autopilot`-Lauf ist Living Documentation verbindlicher
Bestandteil des Zyklus. Vor der ersten relevanten Änderung werden Ziel,
Abschluss- und Abbruchbedingung, Grundlinie sowie Leitplanken dokumentiert.
Nach jedem Teilziel folgt ein belegbarer Befund. Ein positiver Test wird erst
nach einer Gegenprobe am tatsächlichen Ziel als bestätigter Stand geführt.

Die vollständige Phasen-Zuordnung und kopierbare Vorlagen stehen unter
[Autopilot-Integration](Autopilot-Integration).

## Mit dem Projekt-Start-Assistenten

Für neue oder bestehende Projekte richtet der `project-start-assistant` eine
lokale `index.html`, globale Agentenregeln, einen Skill-Audit und die geschützten
Ordner `SECRETS/` sowie `USER CONCEPT/` ein. Die Markdown-Dokumentation bleibt
dabei die kanonische Quelle; das Dashboard ist ihre verständliche Übersicht.
Details stehen unter [Projekt-Start-Assistent](Projekt-Start-Assistent).

## Mit externem Wiki

Halte die Quellen im Repository aktuell und kopiere nur freigegebene Inhalte
in ein externes Wiki. So bleiben Änderungen reviewbar und ein Wiki-Ausfall oder
eine Berechtigungsänderung gefährdet nicht die kanonische Projektdokumentation.
