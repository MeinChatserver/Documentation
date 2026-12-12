# Packet: `LOGIN_CHALLENGE`
Holt die Angaben, die der Client für den Beweis im [`LOGIN`](LOGIN.md)-Paket braucht.

**Anfrage**
```json
{
  "operation": "LOGIN_CHALLENGE",
  "data": { "username": "admin" }
}
```

**Antwort**
```json
{
  "operation": "LOGIN_CHALLENGE",
  "data": {
    "username": "admin",
    "salt": "<Base64, 16 Bytes>",
    "iterations": 600000,
    "nonce": "<hex, 64 Zeichen>"
  }
}
```

| Feld         | Beschreibung                                                                              |
|--------------|-------------------------------------------------------------------------------------------|
| `salt`       | Salt des Benutzers (Base64)                                                               |
| `iterations` | Iterationen für PBKDF2                                                                    |
| `nonce`      | aktuell gültiger Zufallswert der Verbindung, gilt für den nächsten `LOGIN`-Versuch        |

Für unbekannte Namen antwortet der Server mit einem **Fakesalt**, das je Name stabil bleibt. Ob ein Konto existiert,
lässt sich daraus nicht ablesen. Erst das `LOGIN` schlägt dann mit der üblichen Meldung fehl.
