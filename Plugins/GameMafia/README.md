# GameMafia (Mafia)
Ein textbasiertes Spiel für den Chatraum: Bürger und Detektiv suchen die Mafiosi, bevor diese die Oberhand gewinnen.

- **Aktiv:** je Raum (Raum bearbeiten → Einstellungen)
- **Spieler:** mindestens 4
- **Einstellungen:** keine

# Rollen
| Rolle | Anzahl | Aufgabe |
|---|---|---|
| Bürger | alle übrigen | Bekommen in jeder Tipp-Phase einen privaten System-Tipp und geben ihn weiter |
| Detektiv | 1 | Prüft in der Dämmerung die Rolle eines Mitspielers |
| Mafioso | 1 je volle 4 Spieler | Erfindet Tipps und wählt nachts ein Opfer |

# Ablauf
| Phase | Dauer | Was passiert |
|---|---|---|
| Anmeldung | 60 s | Mitspieler treten bei. Bei zu wenigen Spielern wird abgebrochen. |
| Dämmerung | 30 s | Der Detektiv prüft einen Mitspieler |
| Tipp-Phase | 60 s | Jeder gibt einen Verdacht ab |
| Vote-Phase | 60 s | Alle stimmen ab. Gehängt wird, wer mehr als die Hälfte der Stimmen aller Lebenden hat. |
| Nacht | 30 s | Die Mafiosi wählen ein Opfer |

Danach beginnt die nächste Dämmerung. Phasen enden früher, wenn alle gehandelt haben.

**Spielende:** Die Bürger gewinnen, wenn kein Mafioso mehr lebt. Die Mafia gewinnt, sobald sie mindestens so viele Lebende stellt wie alle anderen zusammen.

Während einer Runde sind öffentliche Nachrichten im Raum gesperrt, ausgeschiedene Spieler können auch keine privaten senden. Wer den Raum verlässt, hat 10 Sekunden für die Rückkehr und scheidet sonst aus.

# Befehle
| Befehl | Beschreibung | Wer und wann |
|---|---|---|
| `/mafia` | Eröffnet eine Runde bzw. zeigt die Übersicht der laufenden | alle |
| `/mafia start` | Eröffnet eine Runde | alle |
| `/mafia join` | Tritt der Runde bei | alle, Anmeldung |
| `/mafia check:[Name]` | Prüft einen Mitspieler | Detektiv, Dämmerung |
| `/mafia tip:[Name]:[Kürzel]` | Gibt einen Tipp ab | Mitspieler, Tipp-Phase |
| `/mafia vote:[Name]` | Stimmt für einen Mitspieler | Mitspieler, Vote-Phase |
| `/mafia kill:[Name]` | Wählt ein Opfer | Mafiosi, Nacht |
| `/mafia threat:[Name]:[Text]` | Schickt eine anonyme Drohung | Mafiosi, laufende Runde |
| `/mafia help` | Allgemeine Hilfe | alle |
| `/mafia help:tip` | Hilfe zu den Kürzeln | alle |
| `/mafia help:role` | Hilfe zu den Rollen | alle |
| `/mafia bots` | Füllt die Runde mit Bots auf und startet sie | nur im Demo-System, Anmeldung |

## Kürzel für Tipps
| Unverdächtig | | Verdächtig | |
|---|---|---|---|
| `su` | sehr | `sv` | sehr |
| `zu` | ziemlich | `zv` | ziemlich |
| `ru` | recht | `rv` | recht |
| `lu` | leicht | `lv` | leicht |
| `eu` | etwas | `ev` | etwas |

Beispiel: `/mafia tip:Alice:lv` meldet Alice als leicht verdächtig.

# Fenster
Die Hilfe öffnet die Fenster `mafia_help`, `mafia_help_tip` und `mafia_help_role`. Eigene Fenster mit demselben Namen ersetzen sie.

# API
Das Plugin hat keine eigenen Endpunkte. In einem Raum wird es mit dem Namen `GameMafia` eingeschaltet, siehe [Plugin in einem Raum einschalten](../README.md#plugin-in-einem-raum-einschalten).
