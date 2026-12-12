# Packet: `CONFIGURATION`
Dieses Paket wird nach einem `HANDSHAKE` automatisch an den Clienten gesendet. Alle Angaben stehen im `data`-Knoten.

```json
{
  "operation": "CONFIGURATION",
  "data": {
    "id": "ad54d883-d0fc-4cdd-b123-1d9ef70f5455",
    "nonce": "<hex, 64 Zeichen>",
    "suggestion": "Flirt",
    "style": {
      "background": "#094F90",
      "backgroundImage": "/Assets/Login/style_1.png",
      "backgroundList": "#00093D",
      "foreground": "#FFFFFF",
      "foregroundList": "#FFFFFF",
      "theme": "Gradient"
    }
  }
}
```

| Feld         | Beschreibung                                                                                          |
|--------------|-------------------------------------------------------------------------------------------------------|
| `id`         | ID der Verbindung                                                                                     |
| `nonce`      | Zufallswert (32 Bytes, hex) für das Login. Jeder `LOGIN`-Versuch verbraucht ihn, siehe [`LOGIN`](LOGIN.md) |
| `suggestion` | vorgeschlagener Chatraum (Raumname), oder `null`                                                      |
| `style`      | Aussehen der Login-Seite                                                                              |
