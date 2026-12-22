# Deepling Coach für Claude

Deepling ist ein persönlicher Coach für Führungskräfte. Aus einem Fragebogen erstellt Deepling ein Coach-Profil: wie du entscheidest, was dich unter Druck setzt, welche Art von Coaching dir hilft. Mit diesem Plugin coacht dich Claude nach deinem Deepling-Profil, kennt deine früheren Gespräche und deine offenen Vorhaben und hält neue Erkenntnisse bei Deepling fest. So bleibt der Coach in Claude, in der Deepling-App und in den Coach-Mails auf demselben Stand.

## Voraussetzungen

- ein Deepling-Konto (https://deepling.de); das Coaching setzt die vollständige Analyse voraus
- ein Claude-Konto

## Verwendung

Verbinde nach der Installation den Deepling-Connector und melde dich mit deinem Deepling-Konto an. Danach reicht ein Satz wie „Deepling, ich muss heute eine schwierige Entscheidung treffen." Claude lädt dein Profil und coacht dich. Du kannst eine Haltung wählen: „Gib mir Kraft", „Zwing mich zu einer Position" oder „Gib mir andere Perspektiven".

Enthalten sind der Skill `deepling-coaching` und der Connector `https://deepling.de/api/mcp` mit allen Funktionen von deepling.de: Coaching nach deinem Profil, Fragebogen im Chat ausfüllen oder neu beantworten, Profil erstellen, neu berechnen und schärfen, Erinnerungen und Vorhaben verwalten, Codes einlösen, Coach-Mails einstellen, Profil teilen. Die Liste aller 21 Werkzeuge steht unter https://deepling.de/claude.

## Daten

Der Connector liest und schreibt dein Deepling-Konto: Profil, Erinnerungen, Vorhaben, Fragebogen-Antworten und Einstellungen. Den Fragebogen wertet Deepling aus, nach deiner Einwilligung. Das Gespräch selbst verarbeitet Claude nach den Bedingungen von Anthropic. Deepling speichert aus dem Gespräch nur, was über die Werkzeuge zurückgeschrieben wird. Datenschutzerklärung: https://deepling.de/datenschutz (Abschnitt 5a). Anleitung: https://deepling.de/claude. Kontakt: kontakt@deepling.de.
