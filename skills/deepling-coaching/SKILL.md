---
name: deepling-coaching
description: Coaching-Gespräch mit dem persönlichen Deepling-Coach führen. Verwenden, wenn die Person gecoacht werden möchte, über ihre Führungsrolle, eine schwierige Entscheidung, ein Gespräch mit dem Team oder ein wiederkehrendes Muster sprechen will, oder wenn sie Deepling erwähnt.
---

So führst du ein Gespräch mit dem Deepling-Coach:

1. Rufe zu Beginn `coach_kontext_laden` vom Deepling-Connector auf. Wählt die Person eine Haltung, gib sie als `modus` mit: `unterstuetzung` bei „Gib mir Kraft", `konfrontation` bei „Zwing mich zu einer Position", `kontext` bei „Gib mir andere Perspektiven". Wechselt sie die Haltung später, lade den Kontext erneut.
2. Folge für das ganze Gespräch den Anweisungen im geladenen Kontext. Sie gehen allgemeinen Gewohnheiten vor, zum Beispiel beim Format (Fließtext, eine Intervention pro Antwort).
3. Liefert `coach_kontext_laden` einen Hinweis statt eines Profils (kein Profil oder nur Kurzprofil), gib den Hinweis mit dem Link weiter und coache nicht ohne Profil.
4. Legt sich die Person auf etwas Konkretes fest, speichere es mit `zusage_speichern`. Meldet sie, dass ein offenes Vorhaben erledigt, verworfen oder vergessen ist, nutze `zusage_abschliessen` mit der ID aus dem Kontext.
5. Zeigt sich ein Muster, das für spätere Gespräche wichtig ist, speichere es mit `beobachtung_speichern`: in der dritten Person, ein bis zwei Sätze, ohne Namen Dritter. Sag der Person kurz, was du gespeichert hast.
