# Maßband

Webseite, die das smarte Maßband RF-BMF01 (meldet sich als `ES-Tape`) direkt per Bluetooth ausliest. Ohne Hersteller-App, ohne Konto, ohne Cloud.

**Öffnen:** https://oez58.github.io/massband/ (Chrome auf Android)

## Benutzen

1. Andere Apps schließen, die mit dem Band verbunden sind. Es kann nur eine Verbindung.
2. Band einschalten, auf Verbinden tippen, `ES-Tape` auswählen.
3. Band auf Umfang stellen (Taste M lange drücken).
4. Messen und am Band kurz auf Speichern drücken. Der Wert landet bei der markierten Körperstelle.

## Datenschutz

- Messwerte liegen nur im `localStorage` des Browsers, Schlüssel `massband.v1`.
- Die Content Security Policy der Seite verbietet Netzwerkanfragen (`connect-src 'none'`).
- GitHub liefert nur die Seite aus und sieht dabei wie jeder Webserver den Aufruf, aber keine Messwerte.
- Websitedaten löschen heißt Messwerte löschen. Deshalb regelmäßig ein Backup speichern.
- **Backups und CSV-Exporte nie in dieses öffentliche Repo legen.**

## Protokoll

Service `0783b03e-8535-b5a0-7140-a304d2495cb7`, Notify `0783b03e-8535-b5a0-7140-a304d2495cb8`. Kein Pairing, kein Handshake. Etwa 10 Frames pro Sekunde, je 20 Byte ASCII:

```
*LLLLL;00000;000CKU\n
```

| Feld | Bedeutung |
|---|---|
| `LLLLL` | Länge in 0,1 mm, immer metrisch |
| `C` | `0` Länge, `1` Umfang (22 mm für den Verschluss sind schon eingerechnet) |
| `K` | `P` live, `S` Speichern gedrückt (mehrere gleiche Frames pro Druck) |
| `U` | Displayeinheit: `M` cm, `I` Zoll |

Ein `S` bei Länge 0 heißt: Band wurde auf null gesetzt. Frames aus lauter Nullbytes sind Füllframes.

## Weiterentwickeln

Alles steckt in `index.html`: Aussehen, Texte und Logik. Kein Build, keine Bibliotheken.

1. `index.html` ändern. `massband.v1` und die Kürzel in `SPOTS` nicht umbenennen, sonst sind alte Messwerte nicht mehr lesbar.
2. Lokal testen: `python3 -m http.server 8000 --bind 127.0.0.1`, dann `http://localhost:8000` in Chrome am selben Gerät öffnen.
3. Versionsnummer unten in `index.html` erhöhen und die Änderung in `CHANGELOG.md` eintragen.
4. Auf `main` pushen. GitHub Pages veröffentlicht automatisch.

Zurück zu einem alten Stand: `git log --oneline`, dann `git revert <Commit>` und pushen.

Änderungen je Version: [CHANGELOG.md](CHANGELOG.md)

## Dank

Das Protokoll haben diese Projekte entschlüsselt (alle MIT-Lizenz):

- [lapelotanodobla/ha-renpho-smart-tape](https://github.com/lapelotanodobla/ha-renpho-smart-tape)
- [DUC750/renpho-tape-ble](https://github.com/DUC750/renpho-tape-ble)
- [akunopaka/smart-e-tape-measure-web-bluetooth](https://github.com/akunopaka/smart-e-tape-measure-web-bluetooth)

Privates Projekt. Steht in keiner Verbindung zu Renpho.
