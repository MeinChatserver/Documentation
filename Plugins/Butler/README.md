# Butler
Ein Nutzer deines Systems sitzt als Butler im Chatraum und antwortet automatisch auf Nachrichten.

- **Aktiv:** je Raum (Raum bearbeiten → Einstellungen → „Butler“)
- **Einstellungen:** Menüpunkt „Butler“ in den Einstellungen der Verwaltung

# Einrichtung
1. Einen Benutzer für den Butler anlegen und in den Einstellungen des Plugins auswählen. Solange er eingetragen ist, kann er nicht gelöscht werden.
2. Im Reiter „Interaktionen“ festlegen, worauf der Butler antwortet.
3. Den Butler in den gewünschten Räumen einschalten.

# Befehle
| Befehl | Beschreibung |
|---|---|
| `/b [Text]` | Schreibt eine öffentliche Nachricht als Butler |
| `/b mute` | Stellt den Butler in diesem Raum still |
| `/b !mute` | Lässt ihn wieder antworten |
| `/b join` | Lässt den Butler den Raum betreten |
| `/b leave` | Lässt den Butler den Raum verlassen |

Die Befehle darf nur der Owner benutzen oder wer das Recht `System.Module.Butler.Edit` hat.

# Interaktionen
Eine Interaktion besteht aus einem Trigger und einer oder mehreren Antworten. Der erste passende Trigger zählt, die Antwort wird zufällig gewählt und erscheint nach 1,5 Sekunden.

## Trigger
Ein Trigger ist ein regulärer Ausdruck, z. B. `^(hi|hallo)\b`. Groß- und Kleinschreibung spielt keine Rolle. Damit der Chat schnell bleibt, gelten Grenzen:

- höchstens 200 Zeichen
- höchstens eine Wiederholung (`*`, `+`, `{…}`), und nur hinter einem einzelnen Zeichen, einer Zeichenklasse oder einem Kürzel wie `\w`
- höchstens 5 Verzweigungen aus `?` und aus `|` innerhalb von Gruppen
- Gruppen dürfen nur mit `?` versehen werden, z. B. `(guten )?`
- keine Lookarounds, benannten Gruppen oder Rückverweise

Geprüft werden die ersten 500 Zeichen einer Nachricht.

## Platzhalter in Antworten
| Platzhalter | Bedeutung |
|---|---|
| `$USERNAME` | Name des Nutzers |
| `$RAW:USERNAME_LINKED` | Name als Link (ohne `RAW:` erscheint der HTML-Code als Text) |
| `$MESSAGE` | Nachricht, auf die der Butler antwortet |

# API
Anmeldung und Fehler: siehe [Plugins → API](../README.md#api). Lesen braucht das Recht `System.Module.Butler.View`, Ändern `System.Module.Butler.Edit`. Änderungen gelten sofort.

| Methode | Pfad | Beschreibung |
|---|---|---|
| `GET` | `/plugins/Butler/settings` | Benutzer des Butlers lesen |
| `PUT` | `/plugins/Butler/settings` | Benutzer des Butlers festlegen |
| `GET` | `/plugins/Butler/lists/interactions` | Alle Interaktionen |
| `POST` | `/plugins/Butler/lists/interactions` | Interaktion anlegen |
| `PUT` | `/plugins/Butler/lists/interactions/:id` | Interaktion ändern |
| `DELETE` | `/plugins/Butler/lists/interactions/:id` | Interaktion löschen |

## Einstellungen
```json
{ "userId": 12 }
```
`userId` ist die ID des Benutzers. `null` oder ein fehlendes Feld entfernt den Butler. Gibt es den Benutzer nicht, kommt `404`.

## Interaktion anlegen
```
curl -X POST 'https://<dein-system>/api/plugins/Butler/lists/interactions' \
  -H 'Authorization: Bearer <token>' \
  -H 'Content-Type: application/json' \
  -d '{ "keyword": "^(hi|hallo)\\b", "response": [ "Hallo $USERNAME!", "Willkommen!" ] }'
```

Antwort (`200`):
```json
{
  "id": 3,
  "keyword": "^(hi|hallo)\\b",
  "response": [ "Hallo $USERNAME!", "Willkommen!" ]
}
```
Beim Ändern sind ebenfalls immer beide Felder nötig. Ein unzulässiger Trigger oder eine leere Liste von Antworten ergibt `400`.

## Interaktion löschen
Die Antwort nennt die Zahl der gelöschten Einträge, `0` bei einer unbekannten ID:
```json
{ "affected": 1 }
```
