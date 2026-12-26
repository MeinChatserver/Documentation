# Away
Nutzer setzen sich als abwesend. Der Chatraum wird darüber informiert, und in der Nickliste erscheint ein Icon.

- **Aktiv:** in allen Räumen, sobald das Plugin eingeschaltet ist
- **Einstellungen:** keine

# Befehle
| Befehl | Beschreibung |
|---|---|
| `/away [Text]` | Setzt den eigenen Status auf abwesend, optional mit einem Grund |
| `/afk [Text]` | Wie `/away` |
| `/back` | Meldet sich im Raum zurück |

Die Abwesenheit gilt je Raum. Sie endet ohne Meldung, sobald der Nutzer dort eine öffentliche oder private Nachricht schreibt, einen anderen Befehl benutzt oder den Raum verlässt.

# Protokoll
Für eigene Clients: Das Icon kommt mit dem Paket `ROOM_USER_ICON` an alle im Raum. `type` ist `ADD` oder `REMOVE`.

```json
{
  "operation": "ROOM_USER_ICON",
  "data": {
    "room": "Lobby",
    "user": { "id": 12, "username": "Testnutzer" },
    "type": "ADD",
    "icon": {
      "path": "https://<dein-system>/plugin/Away/away.svg",
      "position": 0
    }
  }
}
```
`user` ist gekürzt dargestellt. Die Meldungen im Raum kommen als [`MESSAGE_ACTION`](../../Protocol/Packets/MESSAGE_ACTION.md).

# API
Das Plugin hat keine eigenen Endpunkte. Ein- und ausschalten: siehe [Module verwalten](../README.md#module-verwalten).
