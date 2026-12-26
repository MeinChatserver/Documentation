# Moderation
Raum-Moderatoren (CM) und Raum-Leitung sorgen in den Chaträumen für Ordnung: Nutzer sperren, stillstellen und kommentieren.

- **Aktiv:** in allen Räumen, sobald das Plugin eingeschaltet ist. Wirkung hat es dort, wo Leitung oder Moderatoren eingetragen sind.
- **Rollen:** je Raum (Raum bearbeiten → „Moderation“)
- **Einstellungen:** Einstellungen → „Moderation“

# Rollen
| | Raum-Moderator | Raum-Leitung |
|---|---|---|
| Nutzer sperren und stillstellen | ja | ja |
| Kommentare setzen und lesen | ja | ja |
| Gegen Raum-Moderatoren vorgehen | nein | ja |
| Raum-Moderatoren ernennen und entfernen | nein | ja |

Die Raum-Leitung selbst wird nur in der Verwaltung festgelegt. Gegen sie, gegen den Owner des Systems und gegen sich selbst kann niemand vorgehen. Eine Rolle gilt nur in ihrem Raum.

# Befehle
| Befehl | Beschreibung | Wer |
|---|---|---|
| `/cl [Name]:[Grund]:[Kommentar]` | Channellock: wirft den Nutzer aus dem Raum und sperrt ihn dort | Moderation |
| `/cl ![Name]` | Hebt den Channellock auf | Moderation |
| `/mute [Name]:[Grund]:[Kommentar]` | Stellt den Nutzer in diesem Raum still | Moderation |
| `/mute ![Name]` | Lässt ihn wieder schreiben | Moderation |
| `/cmc [Name]:[Text]` | Hinterlegt einen internen Kommentar | Moderation |
| `/cmc [Name]` | Zeigt die letzten 10 Kommentare und Maßnahmen | Moderation |
| `/cm` | Zeigt Leitung und Moderatoren des Raums | alle |
| `/cm [Name]` | Ernennt einen Raum-Moderator | Leitung |
| `/cm ![Name]` | Entfernt einen Raum-Moderator | Leitung |

- **Grund:** Pflicht, bis 200 Zeichen. Ihn sieht der ganze Raum. Er darf keinen Doppelpunkt enthalten, danach beginnt der Kommentar.
- **Kommentar:** freiwillig, bis 500 Zeichen. Ihn sieht nur die Moderation über `/cmc`.
- Die Befehle funktionieren auch bei Nutzern, die gerade offline sind.
- Eigene Kommentare kann ein Raum-Moderator nicht einsehen.

# Maßnahmen
| | Channellock | Stillgestellt |
|---|---|---|
| Wirkung | Der Nutzer kommt nicht mehr in den Raum, auch nicht über `/cc` oder die Anmeldung | Keine öffentlichen Nachrichten, kein `/me`, `/love` und `/away` |
| Dauer (Vorgabe) | 24 Stunden | 1 Stunde |
| Andere Räume | nicht betroffen | nicht betroffen |

Private Nachrichten bleiben für stillgestellte Nutzer möglich. Eigene Befehle des Systems sind ebenfalls nicht gesperrt. Eine erneute Maßnahme ersetzt die bisherige und beginnt die Dauer von vorn.

# API: Leitung und Moderatoren
Anmeldung und Fehler: siehe [Plugins → API](../README.md#api). Ist das Plugin ausgeschaltet, antworten die Endpunkte mit `404`.

| Methode | Pfad | Beschreibung | Recht |
|---|---|---|---|
| `GET` | `/plugins/Moderation/staff?room=:id` | Leitung und Moderatoren eines Raums | `System.Administration.Rooms.View` |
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

Unbekannte Nutzer oder fehlende Felder ergeben `400`, ein unbekannter Raum `404`. Änderungen gelten sofort.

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
  "muteMinutes": 60
}
```

Dauer eines Channellocks und einer Stillstellung in Minuten, höchstens ein Jahr (`525600`). `0` gilt bis zur Aufhebung. Eine geänderte Dauer gilt für neue Maßnahmen.

# Protokoll
Für eigene Clients, bei einem Channellock:

- Hat der Nutzer noch andere Räume offen, kommt `WINDOW_ROOM_CLOSE` mit dem Namen des Raums und ein [`POPUP`](../../Protocol/Packets/POPUP.md) mit dem Grund.
- War es sein letzter Raum, kommt [`DISCONNECT`](../../Protocol/Packets/DISCONNECT.md) mit dem Grund im Feld `message`.
- Beim Versuch, den Raum wieder zu betreten, kommt das `POPUP` erneut.
