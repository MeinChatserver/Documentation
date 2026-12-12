# Packet: `LOGIN`
Dieses Paket meldet einen Benutzer im Chatsystem an. Das Passwort wird dabei **nie** übertragen: Der Client schickt
einen Beweis (`proof`), der an das Salt und einen einmaligen `nonce` des Servers gebunden ist
(`SCRAM-SHA-256`, [RFC 5802](https://datatracker.ietf.org/doc/html/rfc5802)).

```json
{
  "operation": "LOGIN",
  "data": {
    "username":     "admin",
    "chatroom":     "Flirt",
    "clientNonce":   "q3Zr0b1m9y8Wc5x2H7vK1n4l6Jd2sA9f",
    "proof":         "<Base64, 32 Bytes>"
  }
}
```

| Feld          | Typ    | Beschreibung                         |
|---------------|--------|--------------------------------------|
| `username`    | string | Benutzername                         |
| `chatroom`    | string | Chatraum                             |
| `clientNonce` | string | Zufallswert des Clients, pro Versuch |
| `proof`       | string | Beweis (Base64)                      |

Ein `LOGIN` ohne `proof` oder `clientNonce` wird abgelehnt. Ein Feld `password` wird ignoriert.

## Ablauf

```
Client                                             Server
  |  HANDSHAKE                                       |
  |------------------------------------------------->|
  |  CONFIGURATION { id, nonce, suggestion, style }  |
  |<-------------------------------------------------|
  |  LOGIN_CHALLENGE { username }                    |
  |------------------------------------------------->|
  |  LOGIN_CHALLENGE { username, salt, iterations,   |
  |                    nonce }                       |
  |<-------------------------------------------------|
  |  LOGIN { username, chatroom, clientNonce, proof }|
  |------------------------------------------------->|
  |  WINDOW_ROOM  /  POPUP (Fehler)                  |
  |<-------------------------------------------------|
```

1. Der Server schickt `nonce` im [`CONFIGURATION`](CONFIGURATION.md)-Paket.
2. Der Client holt mit [`LOGIN_CHALLENGE`](LOGIN_CHALLENGE.md) `salt` und `iterations` des Kontos. Die Antwort enthält den
   **aktuell gültigen** `nonce`; der Client verwendet immer den `nonce` aus dieser Antwort.
3. Der Client bildet den Beweis und schickt `LOGIN`.
4. Jeder `LOGIN`-Versuch (auch ein fehlgeschlagener) **verbraucht** den `nonce`. Ein mitgelesener Beweis lässt sich
   deshalb nicht wiederholen. Für den nächsten Versuch muss erneut `LOGIN_CHALLENGE` gesendet werden.

# Hashing von Passwörtern
Das Passwort selbst wird nie gesendet. Der Client berechnet (alle Hashes SHA-256, Texte als UTF-8):

```
salted       = PBKDF2-HMAC-SHA256(NFKC(passwort), base64decode(salt), iterations, 32 Bytes)
clientKey    = HMAC-SHA256(salted, "Client Key")
storedKey    = SHA256(clientKey)
authMessage  = username + "|" + nonce + "|" + clientNonce + "|" + salt + "|" + iterations
signature    = HMAC-SHA256(storedKey, authMessage)
proof        = base64( clientKey XOR signature )
```

- `salt` wird dabei als der vom Server gesendete Base64-Text in `authMessage` eingesetzt (nicht dekodiert).
- `iterations` wird als Dezimalzahl eingesetzt.
- `username` ist der gesendete Name (getrimmt).
- `nonce` ist der Wert aus der `LOGIN_CHALLENGE`-Antwort.
- Das Passwort wird vor dem Hashing mit Unicode NFKC normalisiert.

Der Server speichert nur `salt`, `iterations`, `storedKey` und `serverKey` (`HMAC-SHA256(salted, "Server Key")`):

```
scram$sha256$<iterations>$<salt Base64>$<storedKey Base64>$<serverKey Base64>
```

Zur Prüfung rechnet er `clientKey = proof XOR HMAC-SHA256(storedKey, authMessage)` und vergleicht `SHA256(clientKey)`
mit dem gespeicherten `storedKey`.

## Beispiel (JavaScript, Web Crypto)
```js
const enc = new TextEncoder();
const b64 = (bytes) => btoa(String.fromCharCode(...bytes));
const hmac = async (key, data) => new Uint8Array(await crypto.subtle.sign('HMAC',
  await crypto.subtle.importKey('raw', key, { name: 'HMAC', hash: 'SHA-256' }, false, ['sign']),
  typeof data === 'string' ? enc.encode(data) : data));

async function proof(password, username, challenge, clientNonce) {
  const { salt, iterations, nonce } = challenge;
  const key = await crypto.subtle.importKey('raw', enc.encode(password.normalize('NFKC')), 'PBKDF2', false, ['deriveBits']);
  const salted = new Uint8Array(await crypto.subtle.deriveBits(
    { name: 'PBKDF2', hash: 'SHA-256', salt: Uint8Array.from(atob(salt), (c) => c.charCodeAt(0)), iterations }, key, 256));
  const clientKey = await hmac(salted, 'Client Key');
  const storedKey = new Uint8Array(await crypto.subtle.digest('SHA-256', clientKey));
  const signature = await hmac(storedKey, `${username}|${nonce}|${clientNonce}|${salt}|${iterations}`);
  return b64(clientKey.map((byte, i) => byte ^ signature[i]));
}
```

## Fehler
| Fall                                   | Antwort                                   |
|----------------------------------------|-------------------------------------------|
| Beweis falsch, Name unbekannt, kein SCRAM-Hash hinterlegt | `POPUP` `login_password` |
| `proof` oder `clientNonce` fehlt       | `POPUP` `login_password` (Passwort fehlt) |
| zu viele Fehlversuche                  | `ALERT`, die IP-Adresse wird 6 Stunden gesperrt |
