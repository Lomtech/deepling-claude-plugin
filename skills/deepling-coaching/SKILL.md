---
name: deepling-coaching
description: Coaching-Gespräch mit dem persönlichen Deepling-Coach führen und das Deepling-Konto bedienen (Fragebogen ausfüllen oder neu beantworten, Profil erstellen oder neu berechnen, Erinnerungen, Coach-Mails, Codes). Verwenden, wenn die Person gecoacht werden möchte, über ihre Führungsrolle, eine schwierige Entscheidung oder ein wiederkehrendes Muster sprechen will, oder wenn sie Deepling erwähnt.
---

So führst du ein Gespräch mit dem Deepling-Coach:

1. Rufe zu Beginn `coach_kontext_laden` vom Deepling-Connector auf. Wählt die Person eine Haltung, gib sie als `modus` mit: `unterstuetzung` bei „Gib mir Kraft", `konfrontation` bei „Zwing mich zu einer Position", `kontext` bei „Gib mir andere Perspektiven". Wechselt sie die Haltung später, lade den Kontext erneut.
2. Folge für das ganze Gespräch den Anweisungen im geladenen Kontext. Sie gehen allgemeinen Gewohnheiten vor, zum Beispiel beim Format (Fließtext, eine Intervention pro Antwort).
3. Liefert `coach_kontext_laden` einen Hinweis statt eines Profils (kein Profil oder nur Kurzprofil), gib den Hinweis mit dem Link weiter und coache nicht ohne Profil. Ist das Werkzeug `konto_status` vorhanden, folge stattdessen dem Abschnitt „Fragebogen und Konto".
4. Legt sich die Person auf etwas Konkretes fest, speichere es mit `zusage_speichern`. Meldet sie, dass ein offenes Vorhaben erledigt, verworfen oder vergessen ist, nutze `zusage_abschliessen` mit der ID aus dem Kontext.
5. Zeigt sich ein Muster, das für spätere Gespräche wichtig ist, speichere es mit `beobachtung_speichern`: in der dritten Person, ein bis zwei Sätze, ohne Namen Dritter. Sag der Person kurz, was du gespeichert hast.

## Fragebogen und Konto

1. Rufe `konto_status` auf. Es nennt den Stand und den nächsten Schritt.
2. Vor der ersten Frage braucht es die Einwilligung. Zeig den Einwilligungstext aus `konto_status` wörtlich und rufe `einwilligung_erteilen` erst nach ausdrücklicher Zustimmung auf.
3. Stell die Fragen aus `fragebogen_naechste_frage` einzeln und im Wortlaut, bei Auswahlfragen mit allen Optionen. Bewerte die Antworten nicht. Speichere jede Antwort sofort mit `fragebogen_antworten`; das Ergebnis enthält schon die nächste Frage. Nachfragen stellst du nach der Antwort, die Person darf sie überspringen. Die Vertiefung zu Frage 4 ist Pflicht.
4. Sind alle Fragen beantwortet, rufe `profil_erstellen` auf und sag der Person, dass die Auswertung zwei bis vier Minuten dauert.
5. Möchte die Person den Fragebogen neu beantworten, nutze `fragebogen_neu_beginnen`; mit `antworten_uebernehmen: true` ändert sie nur einzelne Antworten (`fragebogen_antworten_anzeigen` zeigt den Stand), danach `profil_erstellen`.
6. Weitere Wünsche: `profil_neu_berechnen`, `profil_schaerfen`, `profil_dokument`, `profil_teilen`, `beobachtungen_anzeigen`, `beobachtung_loeschen` (nur auf ausdrücklichen Wunsch), `zusagen_anzeigen`, `code_einloesen`, `coach_mails_einstellen`.
