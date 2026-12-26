# Plugins
Plugins (in der Verwaltung „Zusatzoptionen“) erweitern ein Chatsystem um weitere Funktionen.

| Plugin | Beschreibung | Aktiv | Eigene API-Endpunkte |
|---|---|---|---|
| [Away](Away/README.md) | Abwesenheitsstatus mit Icon | in allen Räumen | – |
| [Butler](Butler/README.md) | Butler, der auf Nachrichten antwortet | je Raum | Einstellungen, Interaktionen |
| [Currency](Currency/README.md) | Eigene Chat-Währung (in Vorbereitung) | – | – |
| [GameMafia](GameMafia/README.md) | Textbasiertes Mafia-Spiel | je Raum | – |
| [Moderation](Moderation/README.md) | Chatroom-Moderatoren und Chatroom-Leitung mit Sperren, Stillstellen und Kommentaren | in allen Räumen | Einstellungen, Leitung und Moderatoren |
| [Pictures](Pictures/README.md) | Profilbilder und Kommentare | in allen Räumen, je Raum abschaltbar | Einstellungen, Profilbild, Kommentare |
| [Snow](Snow/README.md) | Schnee-Effekt im Chatraum | je Raum | – |

# API
Alle Pfade beginnen mit `https://<dein-system>/api`. Der Name des Plugins ist der Name aus der Tabelle oben, Groß- und Kleinschreibung zählt. Die allgemeine Schnittstelle steht unter [API](../API/README.md).

## Anmeldung
Der Token wird als Header `Authorization: Bearer <token>` mitgeschickt.

| Art | Geeignet für |
|---|---|
| API-Token | Verwaltung: Module, Räume, Einstellungen und Listen. Er gilt nur von freigegebenen IP-Adressen. |
| Sitzung der Verwaltung | alles, wofür der Nutzer Rechte hat |
| Nutzer-Sitzung (`scope: "user"`) | Endpunkte für das eigene Konto, z. B. das eigene Profilbild |

Eine Nutzer-Sitzung bekommt jedes Konto, auch ohne Zugang zur Verwaltung:

```
curl -X POST 'https://<dein-system>/api/auth/login' \
  -H 'Content-Type: application/json' \
  -d '{ "username": "Testnutzer", "password": "mein-passwort", "scope": "user" }'
```

```json
{
  "token": "<token>",
  "expiresAt": "…",
  "sessions": [],
  "user": { "id": 12, "username": "Testnutzer", "rank": null, "owner": "NO", "permissions": [] }
}
```

Hat das Konto einen Passkey, kommt stattdessen `{ "twoFactor": true, "ticket": "…" }`, und der Passkey muss zusätzlich bestätigt werden.

## Module verwalten
| Methode | Pfad | Beschreibung | Recht |
|---|---|---|---|
| `GET` | `/modules` | Alle Plugins mit Zustand (`installed`, `state`) | `System.Administration.Modules.View` |
| `POST` | `/modules/toggle` | `{ "name": "Away", "state": "ENABLED" }` oder `"DISABLED"` | `System.Administration.Modules.Manage` |
| `POST` | `/modules/purchase` | `{ "name": "Away" }`, bucht den Preis **sofort** vom Guthaben ab | `System.Administration.Modules.Manage` |

`toggle` und `purchase` funktionieren nur mit einer Sitzung der Verwaltung, nicht mit einem API-Token.

## Plugin in einem Raum einschalten
Je Raum schaltbare Plugins stehen im Feld `plugins` des Raums:

```
curl -X PUT 'https://<dein-system>/api/room/1' \
  -H 'Authorization: Bearer <token>' \
  -H 'Content-Type: application/json' \
  -d '{ "plugins": [ "Butler", "Snow" ] }'
```

> [!IMPORTANT]
> Die Liste ersetzt die bisherige vollständig. Lies sie vorher mit `GET /room/:id` aus und schicke alle Einträge mit, die bleiben sollen.

Benötigtes Recht: `System.Administration.Rooms.Edit`

## Einstellungen und Listen
Diese Endpunkte gibt es nur bei Plugins mit eigenen Einstellungen (`Butler`, `Moderation`, `Pictures`) bzw. Listen (`Butler`).

| Methode | Pfad | Beschreibung | Recht |
|---|---|---|---|
| `GET` | `/plugins/:name/settings` | Einstellungen lesen | `System.Module.<Name>.View` |
| `PUT` | `/plugins/:name/settings` | Einstellungen speichern | `System.Module.<Name>.Edit` |
| `GET` | `/plugins/:name/schema` | Aufbau des Formulars, `null` ohne Formular | `System.Module.<Name>.View` |
| `GET` | `/plugins/:name/lists/:listKey` | Einträge einer Liste | `System.Module.<Name>.View` |
| `POST` | `/plugins/:name/lists/:listKey` | Eintrag anlegen | `System.Module.<Name>.Edit` |
| `PUT` | `/plugins/:name/lists/:listKey/:id` | Eintrag ändern | `System.Module.<Name>.Edit` |
| `DELETE` | `/plugins/:name/lists/:listKey/:id` | Eintrag löschen | `System.Module.<Name>.Edit` |

## Fehler
```json
{
  "code": "ERR_BAD_REQUEST",
  "name": "Bad Request",
  "message": "Trigger erforderlich",
  "field": "keyword"
}
```
`field` ist nur dabei, wenn der Fehler zu einem bestimmten Feld gehört.

| Status | Bedeutung |
|---|---|
| `400` | Ungültige Angaben |
| `401` | Nicht angemeldet, Token ungültig oder Endpunkt nicht für API-Tokens |
| `403` | Recht fehlt oder IP-Adresse nicht freigegeben |
| `404` | Plugin ausgeschaltet, nicht vorhanden oder ohne diesen Endpunkt; Eintrag nicht gefunden |
