# Snow
Lässt es im Chatraum schneien.

- **Aktiv:** je Raum (Raum bearbeiten → Einstellungen)
- **Preis:** kostenlos
- **Befehle:** keine
- **Einstellungen:** keine

# Protokoll
Für eigene Clients: Beim Betreten des Raums kommt das Paket `ROOM_FEATURE`. Den Effekt zeichnet der Client selbst.

```json
{
  "operation": "ROOM_FEATURE",
  "data": {
    "reference": "Lobby",
    "name": "Snow"
  }
}
```
`reference` ist der Name des Raums.

# API
Das Plugin hat keine eigenen Endpunkte. In einem Raum wird es mit dem Namen `Snow` eingeschaltet, siehe [Plugin in einem Raum einschalten](../README.md#plugin-in-einem-raum-einschalten).
