# 🎶 Music Box

**Tür 24** im App-Adventskalender [24times26](https://github.com/24times26/mng-overview) · Donnerstag, 24. Dezember 2026 · Art

> Setz Punkte auf die Walze, die Spieluhr spielt deine Melodie.

## MVP / PoC

- [x] Walze als Raster (16 Schritte × 12 Töne)
- [x] Punkte setzen und löschen
- [x] Abspielen: Walze dreht, Spieluhr-Klang (WebAudio)
- [x] Tempo-Regler, Melodie als Link teilen
- [x] Vorlage «Stille Nacht» (gemeinfrei)

**Fertig, wenn** Melodie bauen, abspielen und als Link verschicken.

## Optionale Ziel-Funktionen

- [ ] Längere Walzen
- [ ] Kurbel: Abspielen durch Drehen mit dem Finger
- [ ] Spieluhr-Gehäuse mit Animation
- [ ] Export als Audiodatei

## Rahmen

- Eine einzelne `index.html`, kein Build-Schritt, läuft im Handy-Browser
- Daten nur lokal (localStorage oder URL), kein Login, kein eigener Server
- Max. 2h aktives Prompting · geschätzt 1h
- Technik: web
- Ähnlichster bekannter Titel: 50% Chrome Music Lab «Song Maker»

## Bauen

Den Inhalt von [`PROMPT.md`](PROMPT.md) in Claude, ChatGPT oder ein anderes Modell geben und das Ergebnis als `index.html` speichern.

## Log

- Modell(e): Vibe Code (mistral-large-4-0), umgesetzt auf Basis von PROMPT.md
- Aktive Prompting-Zeit: 1 Session
- Von Hand korrigiert: nein
- Bester Prompt: PROMPT.md unverändert
- Link: https://24times26.github.io/24-music-box/

## V2 – Mechanische Spieluhr

- Walzen mit 16/32/64/128 Schritten, bis drei Oktaven, sichtbare Tonleitern, direktes Anhören, Wischmalen, Rückgängig und mitlaufende Seiten beim Abspielen.
- Animierte Messingwalze; Kurbelmodus spielt beim Drehen manuell. Drei Bühnen (Mechanik, Tanzsaal, Weihnachten), Figurenanzahl und Farbe sind anpassbar. Bühnen und Figuren bewegen sich im Takt.
- Lokale Melodiebibliothek, drei Vorlagen, URLs mit versioniertem Format. Alte `#m=`-Links und Tempoangaben bleiben lesbar.
- MIDI-Export und vereinfachter MIDI-Import (Format 0/1, Raster Achtelnoten, C4–H6, maximal 128 Schritte) sowie WAV-Export mit OfflineAudioContext. Mehrere MIDI-Spuren werden zusammengeführt; Artikulation und Dynamik werden auf Spieluhrstifte reduziert.
- Audioengine, Datenmodell, Rendering, Bibliothek und Datei-Formate haben getrennte Abschnitte in der einzelnen HTML-Datei. Keine Server-Abhängigkeit.

Getestet in Chromium mit Mobilprofil: vergrösserter Raster, Bühnenfarben und geteilte Melodie nach Reload, Bibliothek, Abspielen, Kurbel, MIDI-Rundlauf und WAV-Download. Physische iPhone-/Android-Audioabnahme steht aus.

## V3 – Persönliche Spieluhr

- Zwei Ansichten: Spieluhr & Design sowie Arrangement. Playback, Kurbel und Tempo bleiben in beiden sichtbar.
- Sechs Designvorlagen, fünf Bühnen, vier Gehäuse, fünf Figurentypen (oder leer), bis drei Figuren, individuelle Farben, Drehrichtung/-geschwindigkeit und Gravur.
- Zwölf Melodievorlagen (gemeinfreie Melodien und eigene kurze Arrangements), beim ersten Öffnen eine spielbereite Melodie.
- Design wird mit Melodie in der bestehenden Bibliothek und im abwärtskompatiblen URL-Format gespeichert.

Chromium-Mobiltest: Tabs, Abspielen, Vorlagenwechsel, Figur/Gravur nach Reload und lokale Bibliothek OK. Physische Audio- und Touch-Abnahme auf Safari und Android bleibt offen.
