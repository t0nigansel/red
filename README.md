
# Red-Teaming für LLM-basierte Unternehmenslösungen

Ein offenes Arbeitsbuch zum Testen von KI-Anwendungen aus
Sicherheitsperspektive. Geschrieben für Security-Engineers, die
plötzlich LLM-Anwendungen prüfen sollen, und für alle, die wissen
wollen, wie diese Prüfung aussieht.

## Was das hier ist

Eine kuratierte Sammlung von Angriffs-Patterns, Vorgehensweisen und
Indikatoren für das Red-Teaming von Unternehmens-Anwendungen, die
LLMs einsetzen. Geprüft wird die Anwendungsschicht: Prompts, RAG-
Pipelines, agentische Systeme, Tool-Integrationen, MCP-Server. Nicht
das Modell selbst.

Inhalte sind opinionated. Sie geben wieder, wie der Autor diese
Systeme prüft. Wo Standpunkte umstritten sind, steht das im Text.

## Was das hier nicht ist

- Keine Wikipedia. Keine enzyklopädische Vollständigkeit angestrebt.
- Kein OWASP-Klon. OWASP, MITRE ATLAS und andere werden referenziert,
  nicht wiedergegeben.
- Kein Marketing-Material. Keine Werbung für Werkzeuge oder Firmen.
- Kein Lehrbuch für AI-Grundlagen. Der Grundlagen-Teil ist ein kompakter
  Brückenkurs, kein Tutorial.

## Wer das liest

Security-Engineers ohne tiefen AI-Hintergrund, die eine LLM-Anwendung
auditieren sollen. Architekten und Tech-Leads, die wissen wollen, was
beim Red-Teaming geprüft wird. Penetration-Tester, die ihr Repertoire
um LLM-spezifische Angriffsklassen erweitern.

## Aufbau

- **grundlagen/** Brückenkurs: was an LLM-Anwendungen aus Security-
  Sicht anders ist. RAG, Agenten, MCP, Modell-Klassen.
- **patterns/** Angriffsklassen, atomar. Jedes Pattern: was, warum,
  wie testen, konkrete Angriffs-Prompts, Indikatoren.
- **playbooks/** Vorgehen für ganze Engagements: planen, durchführen,
  berichten.
- **lebenszyklus/** Was wann testen: Beschaffung, Design, Implementierung,
  Abnahme, Betrieb.
- **tenant-isolation/** Datenklassifikation und Mandantentrennung in
  LLM-Anwendungen.
- **referenzen/** Knappe Einordnungen externer Frameworks.

Jedes Pattern und Playbook folgt der gleichen Struktur. Vorhersagbar
für Leser, vorhersagbar für Beiträge.

## Status-Modell

Jeder Inhalt trägt einen Status:

- `draft` Erstfassung, nicht praxiserprobt.
- `review` Inhaltlich vollständig, wartet auf Praxis-Feedback.
- `stable` Mehrfach in der Praxis angewandt, trägt Empfehlungen.
- `aging` Inhalt ist älter als 12 Monate ohne Revision, vorsichtig
  verwenden.

LLM-Sicherheit altert schnell. Das Status-Modell macht das sichtbar.

## Sprache

Primärsprache ist Deutsch. Englische Fassungen entstehen erst, wenn
die deutsche Version `stable` ist.

## Beziehung zu LinkedIn

Viele Inhalte erscheinen parallel als LinkedIn-Artikel. LinkedIn ist
der Kanal, dieses Repo ist die Quelle. Wer die Langform, das Beispiel
oder die Versionshistorie sucht, ist hier richtig.

## Beziehung zu Werkzeugen

Im Verzeichnis `tools/` stehen Verweise auf eigenständige
Open-Source-Werkzeuge des Autors, die einzelne Pattern demonstrieren.
Die Werkzeuge sind kein Bestandteil dieses Repos, sondern Belege:
Wenn ein Pattern beschreibt, was zu testen ist, zeigt das zugehörige
Werkzeug, wie es testbar wird.

## Beiträge

Dieses Repo ist persönlich. Ich nehme keine Pull-Requests an. Wenn Du
einen inhaltlichen Fehler findest oder ein Thema vorschlagen willst,
eröffne ein Issue. Ob ich es aufgreife, entscheide ich.

## Lizenz

Inhalte unter CC BY 4.0. Code unter MIT. Details in LICENSE.

## Autor

Toni Gansel, Senior Software Test Engineer mit Schwerpunkt
AI-Security. Berufliche Tätigkeit unabhängig vom Inhalt dieses Repos.