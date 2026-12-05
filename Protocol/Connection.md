# Verbindung
Die Verbindung zum Chatsystem erfogt über die bei der Registrierung gewählten Server-Daten (zum Beispiel `<subdomain>.mein-chatserver.de`) sowie des ausgewählten Portes `<port>`.

Alternativ kann in der Administration eine eigene Domain gebunden werden, die dann zur Verbindungsherstellung genutzt werden kann.

Wahlweise kann der Chatserver entweder über `WebSocket` als auch über ⚠️ `TCP` erreicht werden. Nach erfolgreicher Verbindung erhält der Client ein Initial-Paket mit Versionsinformationen. Sendet der Client nicht innerhalb von `5 Sekunden` ein `Handshake`-Paket, so wird die Verbindung wieder automatisch geschlossen.

> [!WARNING]
> Standardmäßig ist eine Verbindung über **TCP** deaktiviert und muss erst in der Administration über `Sicherheit` > `Backend` aktiviert werden.
> 
> Beachte, dass ein Login-Paket die Zugangsdaten von Nutzern hier mitgelesen werden können, da während der Übertragung das Passwort nicht gehasht wird.

## Pakete
Zwischen Client und Server werden die Daten in einem `JSON`-Paket versendet und empfangen.

Die Pakete haben immer den gleichen Aufbau und definieren, welche Aktion (`<operation>`) mit welchen Daten (`<data>`) Server- oder Clientseitig verarbeitet werden sollen:
```json
{
    "operation":   "<name>",
    "data":        <Object|Array|String|Number|Boolean|...>
}
```

## Protokoll
[`CATEGORY_CHANGE`](Packets/CATEGORY_CHANGE.md)
[`CONFIGURATION`](Packets/CONFIGURATION.md)
[`DISCONNECT`](Packets/DISCONNECT.md)
[`HANDSHAKE`](Packets/HANDSHAKE.md)
[`LOGIN`](Packets/LOGIN.md)
[`MESSAGE_ACTION`](Packets/MESSAGE_ACTION.md)
[`MESSAGE_GAME`](Packets/MESSAGE_GAME.md)
[`MESSAGE_PRIVATE`](Packets/MESSAGE_PRIVATE.md)
[`MESSAGE_PUBLIC`](Packets/MESSAGE_PUBLIC.md)
[`PING`](Packets/PING.md)
[`PONG`](Packets/PONG.md)
[`POPUP`](Packets/POPUP.md)
[`PROFILE_OPEN`](Packets/PROFILE_OPEN.md)
[`ROOMS`](Packets/ROOMS.md)
[`ROOMS_CATEGORIES`](Packets/ROOMS_CATEGORIES.md)
[`ROOM_INFO`](Packets/ROOM_INFO.md)
[`ROOM_UPDATE`](Packets/ROOM_UPDATE.md)
[`ROOM_USER_ADD`](Packets/ROOM_USER_ADD.md)
[`ROOM_USER_REMOVE`](Packets/ROOM_USER_REMOVE.md)
[`USER_MESSAGE`](Packets/USER_MESSAGE.md)
[`WINDOW_CLOSE`](Packets/WINDOW_CLOSE.md)
[`WINDOW_INIT`](Packets/WINDOW_INIT.md)
[`WINDOW_ROOM`](Packets/WINDOW_ROOM.md)
[`WINDOW_ROOM_UPDATE`](Packets/WINDOW_ROOM_UPDATE.md)
