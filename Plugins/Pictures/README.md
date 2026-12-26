# Pictures
Eigene Profilbilder für Nutzer, mit Kommentaren und Anzeige in Nickliste und Profilfenster.

- **Aktiv:** in allen Räumen. Die Nickliste ist je Raum abschaltbar (Raum bearbeiten → Nickliste).
- **Einstellungen:** Einstellungen → „Benutzerbilder“
- **Bilder:** JPG, PNG, GIF und WebP. Sie belegen den Speicherplatz des Pakets.

In der Verwaltung lässt sich das Bild eines Nutzers im Reiter „Profilbild“ hochladen, auswählen oder entfernen.

# Profilfenster
Damit das Bild im Profil erscheint, muss es im Fenster `profile_view` eingebaut sein. Dafür gibt es im Fenster-Designer das Element „Profilbild“. Alternativ stehen dort Platzhalter bereit:

| Platzhalter | Inhalt |
|---|---|
| `$PICTURE_URL` | Adresse des Bilds, ohne eigenes Bild die des Platzhalterbilds |
| `$RAW:PICTURE` | Fertiges HTML mit dem Bild, ohne eigenes Bild leer |

# API: Profilbild und Kommentare
Gedacht für die eigene Webseite: Nutzer verwalten ihr Bild selbst.

- Nötig ist eine Sitzung des Nutzers, siehe [Anmeldung](../README.md#anmeldung). API-Tokens funktionieren hier nicht.
- Ist das Plugin ausgeschaltet, antworten alle Endpunkte mit `404`.

| Methode | Pfad | Beschreibung |
|---|---|---|
| `GET` | `/plugins/Pictures/picture` | Bild und Kommentare lesen |
| `POST` | `/plugins/Pictures/picture` | Eigenes Bild hochladen, ersetzt das bisherige |
| `DELETE` | `/plugins/Pictures/picture` | Eigenes Bild entfernen |
| `GET` | `/plugins/Pictures/comments` | Kommentare eines Profils |
| `POST` | `/plugins/Pictures/comments` | Kommentar schreiben |
| `DELETE` | `/plugins/Pictures/comments/:id` | Kommentar löschen |

Die beiden `GET`-Endpunkte liefern das eigene Profil, mit `?user=<Name>` das eines anderen Nutzers. Ein unbekannter Name ergibt `404`.

## Bild lesen
```
curl 'https://<dein-system>/api/plugins/Pictures/picture?user=Testnutzer' \
  -H 'Authorization: Bearer <token>'
```

```json
{
  "picture": {
    "url": "/Uploads/pictures/abc123.png",
    "comments": [
      {
        "id": 7,
        "user": { "id": 12, "username": "Alice" },
        "text": "Schönes Bild!",
        "created": "2026-12-26 14:30:00",
        "deletable": false
      }
    ]
  }
}
```

| Feld | Bedeutung |
|---|---|
| `url` | Pfad auf deinem System, `null` ohne Bild |
| `comments` | Die neuesten 100, älteste zuerst. Leer, wenn Kommentare abgeschaltet sind. |
| `created` | Zeitpunkt in UTC |
| `deletable` | Ob der angemeldete Nutzer den Kommentar löschen darf |

> [!WARNING]
> `text` ist nicht maskiert. Füge ihn als Text ein (z. B. mit `textContent`), niemals als HTML.

## Bild hochladen
Als `multipart/form-data` im Feld `file`, höchstens 1 MB. Der Server verkleinert Bilder nicht.

```
curl -X POST 'https://<dein-system>/api/plugins/Pictures/picture' \
  -H 'Authorization: Bearer <token>' \
  -F 'file=@bild.png'
```

Die Antwort ist wie beim Lesen, ebenso beim Entfernen.

| Status | Bedeutung |
|---|---|
| `400` | Keine Datei oder kein erlaubtes Bildformat |
| `403` | Das Paket enthält keinen Speicherplatz für Bilder |
| `409` | Der Speicherplatz des Pakets ist erschöpft |
| `413` | Datei zu groß |

## Kommentar schreiben
```
curl -X POST 'https://<dein-system>/api/plugins/Pictures/comments' \
  -H 'Authorization: Bearer <token>' \
  -H 'Content-Type: application/json' \
  -d '{ "user": "Testnutzer", "text": "Schönes Bild!" }'
```

- `text`: 1 bis 500 Zeichen, sonst `400`
- `user`: Name des Profils, ohne Angabe das eigene
- höchstens 10 Kommentare je Minute, danach `403`

## Kommentar löschen
Erlaubt sind eigene Kommentare und alle auf dem eigenen Profil, sonst `403`.

Lesen, Schreiben und Löschen antworten mit der aktuellen Liste des Profils:
```json
{ "comments": [] }
```
Sind Kommentare in den Einstellungen abgeschaltet, antworten die Kommentar-Endpunkte mit `404`.

# API: Einstellungen
| Methode | Pfad | Recht |
|---|---|---|
| `GET` | `/plugins/Pictures/settings` | `System.Module.Pictures.View` |
| `PUT` | `/plugins/Pictures/settings` | `System.Module.Pictures.Edit` |

```json
{
  "nicklist": true,
  "comments": true,
  "notifyRoom": false,
  "notifyComment": true,
  "profileUrl": "/user/$USERNAME"
}
```

| Feld | Vorgabe | Bedeutung |
|---|---|---|
| `nicklist` | `true` | Profilbilder in der Nickliste anbieten |
| `comments` | `true` | Kommentare erlauben |
| `notifyRoom` | `false` | Neue Bilder im Chatraum melden |
| `notifyComment` | `true` | Nutzer privat über neue Kommentare informieren, wenn sie online sind |
| `profileUrl` | `/user/$USERNAME` | Ziel des Links in der Meldung. Beginnt mit `https://`, `http://` oder `/`, `$USERNAME` wird ersetzt. |

Beim Speichern genügen die Felder, die sich ändern sollen.

## Nickliste in einem Raum abschalten
Dafür kommt `!Pictures` (mit Ausrufezeichen) in das Feld `plugins` des Raums, siehe [Plugin in einem Raum einschalten](../README.md#plugin-in-einem-raum-einschalten).

# Protokoll
Für eigene Clients: Nutzer in der Nickliste haben zusätzlich das Feld `picture` mit der vollständigen Adresse des Bilds oder des Platzhalterbilds. Es fehlt, wenn die Anzeige abgeschaltet ist.
