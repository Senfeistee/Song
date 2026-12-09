# Zeitsprung – Familien-Edition

Alles läuft auf GitHub Pages:

| Seite | Adresse | Zweck |
|---|---|---|
| Scanner | `https://senfeistee.github.io/Song/` | Karten scannen, Song läuft auf Spotify |
| Karten-Studio | `https://senfeistee.github.io/Song/karten/` | Druckvorlagen erstellen, Datenbank wird automatisch erweitert |
| Datenbank | `https://senfeistee.github.io/Song/songs.json` | Welche Karten-ID zu welchem Song gehört |

## Einmalig einrichten

1. **Ordner hochladen:** Den Inhalt dieses Ordners (`index.html`, `karten/`, `.nojekyll`, diese Anleitung)
   in das Repo `senfeistee/Song` hochladen (GitHub → *Add file → Upload files*, Dateien hineinziehen → *Commit*).
   Eine bereits vorhandene `songs.json` im Repo **nicht löschen**.
2. **GitHub-Token erstellen**, damit das Karten-Studio die `songs.json` speichern darf:
   - GitHub → *Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token*
   - *Repository access*: **Only select repositories** → `Song`
   - *Permissions → Repository permissions → Contents*: **Read and write**
   - Ablaufdatum nach Wunsch (z. B. 1 Jahr), Token kopieren.
3. **Karten-Studio öffnen** (`…/Song/karten/`), Reiter **3. CSV Tabelle** → Box *Song-Datenbank*:
   Token einfügen → **Verbindung testen**. Der Token bleibt nur in diesem Browser gespeichert.
4. **Spotify:** Im [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) unter
   *User Management* alle Spotify-Konten eintragen, die abspielen sollen (max. 5). Der App-Besitzer braucht Premium.

## Spielen ohne Login

Auf der Scanner-Seite **„Ohne Login spielen“** wählen. Das geht auf jedem Handy mit Spotify-App,
auch mit dem kostenlosen Konto, und braucht keinen Eintrag im Developer Dashboard.
Nach dem Scan auf **„▶ In Spotify abspielen“** tippen – der Song öffnet sich in der Spotify-App.
Dort sind Titel und Cover sichtbar, also Handy umdrehen. Danach zurück in den Browser und
**„Auflösen“** bzw. **„Nächstes Lied scannen“**. Der Modus bleibt gespeichert; wechseln über
*Abmelden / Modus wechseln*.

Im verbundenen Modus erscheint bei Spotify-Fehlern (z. B. Konto nicht freigeschaltet) automatisch
der Knopf *Stattdessen in Spotify-App öffnen*.

## Neue Karten erstellen

1. CSV mit den Spalten `Artist`, `Year`, `Title`, `Spotify_ID` im Karten-Studio laden.
2. ID-Präfix wählen (z. B. `AD` für After Dark, `XM` für ein Weihnachts-Set).
3. PDF exportieren. Dabei passiert automatisch:
   - Jeder Song bekommt eine feste ID (`AD001`, `AD002`, …). Songs, die schon in der Datenbank sind, behalten ihre ID.
   - Der QR-Code enthält `…/Song/?id=AD001` statt eines Spotify-Links.
   - Neue Einträge werden in die `songs.json` auf GitHub geschrieben. Nach ca. 1 Minute funktionieren die Karten.
4. Ohne Token wird die erweiterte `songs.json` heruntergeladen – dann diese Datei selbst ins Repo hochladen.

## Wenn Spotify eine Song-ID ändert

Auf GitHub die `songs.json` öffnen → Stift-Symbol → bei der betroffenen Karte die `spotify_id` ersetzen → *Commit*.

```json
"AD007": { "spotify_id": "NEUE_ID_HIER", "artist": "…", "title": "…", "year": "1984" }
```

**Alte Karten** (QR-Code enthält direkt einen Spotify-Link) funktionieren weiterhin. Ändert sich bei einer
alten Karte die ID, einen Eintrag mit der **alten** ID als Schlüssel ergänzen:

```json
"ALTE_SPOTIFY_ID_22_ZEICHEN": { "spotify_id": "NEUE_SPOTIFY_ID" }
```

(Das wirkt nur beim Scannen über die Scanner-Seite, nicht mit der normalen Kamera-App.)

## Spätere Updates

Wenn sich `index.html` oder `karten/` ändern, einfach diesen Ordner wieder hochladen.
Die `songs.json` ist absichtlich **nicht** in diesem Ordner, damit sie beim Hochladen nie überschrieben wird.
