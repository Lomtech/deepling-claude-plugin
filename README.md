# Deepling für Claude

Deepling ist ein persönlicher Coach für Führungskräfte. Aus einem Fragebogen erstellt Deepling ein Coach-Profil: wie du entscheidest, was dich unter Druck setzt, welche Art von Coaching dir hilft. Mit diesem Plugin coacht dich Claude nach deinem Deepling-Profil, kennt deine früheren Gespräche und deine offenen Vorhaben und hält neue Erkenntnisse bei Deepling fest. So bleibt der Coach in Claude, in der Deepling-App und in den Coach-Mails auf demselben Stand.

## Voraussetzungen

- ein Deepling-Konto mit vollständiger Analyse (https://deepling.de)
- ein Claude-Konto

## Verwendung

Verbinde nach der Installation den Deepling-Connector und melde dich mit deinem Deepling-Konto an. Danach reicht ein Satz wie „Deepling, ich muss heute eine schwierige Entscheidung treffen." Claude lädt dein Profil und coacht dich. Du kannst eine Haltung wählen: „Gib mir Kraft", „Zwing mich zu einer Position" oder „Gib mir andere Perspektiven".

Enthalten sind der Skill `deepling-coaching` und der Connector `https://deepling.de/api/mcp` mit vier Werkzeugen:

| Werkzeug | Wirkung |
|---|---|
| `coach_kontext_laden` | liest Profil, Erinnerungen, offene Vorhaben und Coach-Regeln |
| `beobachtung_speichern` | speichert eine Beobachtung bei Deepling |
| `zusage_speichern` | speichert ein konkretes Vorhaben |
| `zusage_abschliessen` | schließt ein offenes Vorhaben ab |

## Alle Funktionen

Wer den Fragebogen in Claude ausfüllen, später neu beantworten, das Profil neu berechnen oder Konto-Einstellungen ändern möchte, verbindet zusätzlich den eigenen Connector `https://deepling.de/api/mcp/voll` (Client-ID und Schritte: https://deepling.de/claude). Der Skill erkennt ihn am Werkzeug `konto_status`.

## Daten

Der Connector liest dein Deepling-Profil, deine Erinnerungen und offenen Vorhaben und schreibt neue Beobachtungen und Vorhaben in dein Deepling-Konto. Das Gespräch selbst verarbeitet Claude nach den Bedingungen von Anthropic. Deepling speichert aus dem Gespräch nur, was über die Werkzeuge zurückgeschrieben wird. Datenschutzerklärung: https://deepling.de/datenschutz (Abschnitt 5a). Anleitung: https://deepling.de/claude. Kontakt: kontakt@deepling.de.
