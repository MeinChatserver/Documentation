# Moderation
Chatroom-Moderatoren (CM) und Chatroom-Leitung sorgen in den Chatrooms für Ordnung: Nutzer sperren, stillstellen und kommentieren.

- **Aktiv:** in allen Chatrooms, sobald das Plugin eingeschaltet ist. Wirkung hat es dort, wo Leitung oder Moderatoren eingetragen sind.
- **Rollen:** je Chatroom (Chatroom bearbeiten → „Moderation“)
- **Einstellungen:** Einstellungen → „Moderation“

# Rollen
| | Chatroom-Moderator | Chatroom-Leitung |
|---|---|---|
| Nutzer sperren und stillstellen | ja | ja |
| Kommentare setzen und lesen | ja | ja |
| Gegen Chatroom-Moderatoren vorgehen | nein | ja |
| Chatroom-Moderatoren ernennen und entfernen | nein | ja |

Die Chatroom-Leitung selbst wird nur in der Verwaltung festgelegt. Gegen sie, gegen den Owner des Systems und gegen sich selbst kann niemand vorgehen. Eine Rolle gilt nur in ihrem Chatroom.

# Befehle
| Befehl | Beschreibung | Wer |
|---|---|---|
| `/cl [Name]:[Grund]:[Kommentar]` | Chatroom-Sperre: wirft den Nutzer aus dem Chatroom und sperrt ihn dort | Moderation |
| `/cl ![Name]` | Hebt die Chatroom-Sperre auf | Moderation |
| `/mute [Name]:[Grund]:[Kommentar]` | Stellt den Nutzer in diesem Chatroom still | Moderation |
| `/mute ![Name]` | Lässt ihn wieder schreiben | Moderation |
| `/cmc [Name]:[Text]` | Hinterlegt einen internen Kommentar | Moderation |
| `/cmc [Name]` | Zeigt die letzten 10 Kommentare und Maßnahmen | Moderation |
| `/cm` | Zeigt Leitung und Moderatoren des Chatrooms | alle |
| `/cm [Name]` | Ernennt einen Chatroom-Moderator | Leitung |
| `/cm ![Name]` | Entfernt einen Chatroom-Moderator | Leitung |

- **Grund:** Pflicht, bis 200 Zeichen. Ihn sehen nur der betroffene Nutzer und die Moderation, der Chatroom erfährt nur die Maßnahme. Er darf keinen Doppelpunkt enthalten, danach beginnt der Kommentar.
- **Kommentar:** freiwillig, bis 500 Zeichen. Ihn sieht nur die Moderation, auch später über `/cmc`.
- Die Befehle funktionieren auch bei Nutzern, die gerade offline sind.
- Eigene Kommentare kann ein Chatroom-Moderator nicht einsehen.

# Maßnahmen
| | Chatroom-Sperre | Stillgestellt |
|---|---|---|
| Wirkung | Der Nutzer kommt nicht mehr in den Chatroom, auch nicht über `/cc` oder die Anmeldung | Keine öffentlichen Nachrichten, kein `/me`, `/love` und `/away` |
| Dauer (Vorgabe) | 24 Stunden | 1 Stunde |
| Andere Chatrooms | nicht betroffen | nicht betroffen |

Private Nachrichten bleiben für stillgestellte Nutzer möglich. Eigene Befehle des Systems sind ebenfalls nicht gesperrt. Eine erneute Maßnahme ersetzt die bisherige und beginnt die Dauer von vorn.

# Icons in der Nutzerliste
Unter Einstellungen → „Moderation“ lässt sich je ein Icon für Chatroom-Moderatoren (CM) und für die Chatroom-Leitung (CLT) hochladen. Es steht in der Nutzerliste vor dem Namen, nur in den Chatrooms, in denen der Nutzer die Rolle hat. Ohne Bild wird nichts angezeigt.

- **Formate:** JPEG, PNG, GIF, WebP
- **Größe:** Höhere Bilder verkleinert der Client auf 20 Pixel Höhe.

# API: Leitung und Moderatoren
Anmeldung und Fehler: siehe [Plugins → API](../README.md#api). Ist das Plugin ausgeschaltet, antworten die Endpunkte mit `404`.

| Methode | Pfad | Beschreibung | Recht |
|---|---|---|---|
| `GET` | `/plugins/Moderation/staff?room=:id` | Leitung und Moderatoren eines Chatrooms | `System.Administration.Rooms.View` |
| `POST` | `/plugins/Moderation/staff` | Leitung und Moderatoren festlegen | `System.Administration.Rooms.Edit` |
| `GET` | `/plugins/Moderation/users?search=:text` | Bis zu 10 Nutzer, deren Name den Text enthält | `System.Administration.Rooms.Edit` |

## Festlegen
```
curl -X POST 'https://<dein-system>/api/plugins/Moderation/staff' \
  -H 'Authorization: Bearer <token>' \
  -H 'Content-Type: application/json' \
  -d '{ "room": 1, "leaders": [ 12 ], "moderators": [ 15, 18 ] }'
```

Antwort, ebenso beim Lesen:
```json
{
  "leaders": [ { "id": 12, "username": "Alice" } ],
  "moderators": [ { "id": 15, "username": "Bob" }, { "id": 18, "username": "Carol" } ]
}
```

> [!IMPORTANT]
> Beide Listen ersetzen die bisherigen vollständig, höchstens 100 Einträge je Liste. Steht ein Nutzer in beiden, gehört er zur Leitung.

Unbekannte Nutzer oder fehlende Felder ergeben `400`, ein unbekannter Chatroom `404`. Änderungen gelten sofort.

## Nutzer suchen
```json
{ "users": [ { "id": 12, "username": "Alice" } ] }
```

# API: Einstellungen
| Methode | Pfad | Recht |
|---|---|---|
| `GET` | `/plugins/Moderation/settings` | `System.Module.Moderation.View` |
| `PUT` | `/plugins/Moderation/settings` | `System.Module.Moderation.Edit` |

```json
{
  "lockMinutes": 1440,
  "muteMinutes": 60,
  "moderatorIcon": "/Uploads/moderation/3f2a9c.png",
  "leaderIcon": ""
}
```

`lockMinutes` und `muteMinutes`: Dauer einer Chatroom-Sperre und einer Stillstellung in Minuten, höchstens ein Jahr (`525600`). `0` gilt bis zur Aufhebung. Eine geänderte Dauer gilt für neue Maßnahmen.

`moderatorIcon` und `leaderIcon`: ein Bild aus der Upload-Kategorie `moderation`, leer = kein Icon. Hochgeladen wird es vorher mit `POST /uploads/moderation` (Feld `file`), die Antwort enthält die `url`.

# Protokoll
Für eigene Clients: Das Icon steht bei jedem Nutzer in `ROOM_UPDATE` und [`ROOM_USER_ADD`](../../Protocol/Packets/ROOM_USER_ADD.md) im Feld `icons`. Eine negative `position` bedeutet vor dem Namen.

```json
{ "icons": [ { "path": "/Uploads/moderation/3f2a9c.png", "position": -1 } ] }
```

Bei einer Chatroom-Sperre:

- Hat der Nutzer noch andere Chatrooms offen, kommt `WINDOW_ROOM_CLOSE` mit dem Namen des Chatrooms und ein [`POPUP`](../../Protocol/Packets/POPUP.md) mit dem Grund.
- War es sein letzter Chatroom, kommt [`DISCONNECT`](../../Protocol/Packets/DISCONNECT.md) mit dem Grund im Feld `message`. Der Grund kommt davor auch als private Nachricht.
- Beim Versuch, den Chatroom wieder zu betreten, kommt das `POPUP` erneut.
