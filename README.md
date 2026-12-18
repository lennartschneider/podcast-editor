# Podcast Editor

Ein schlanker Audio-Editor für Podcasts und Sprachaufnahmen, der komplett im Browser läuft – ohne Installation, ohne Konto, ohne Cloud. **Deine Aufnahmen verlassen nie deinen Rechner.**

## Was er kann

- Mehrere Spuren mit Stumm, Solo, Sperren, Lautstärke, Panorama und Lautheitsanzeige (LUFS)
- Schneiden, Passagen per Ziehen verschieben (auch zwischen Spuren), färben und benennen, Sync über alle Spuren, Magnete an Schnitten
- Hüllkurve zum Lauter-/Leisermachen einzelner Stellen
- Effekte: **Sprache optimieren** (ein Klick), Rauschreduzierung, Übersteuerung reparieren, Brummen entfernen, Popp- & Schmatzgeräusche, Zischlaute dämpfen, Klang an eine andere Spur angleichen, Pausen absenken (Noise Gate), Atmer & Übersprechen entfernen, Ähms entfernen (am Klang erkannt, zurückholbar), Normalisieren (auch abschnittsweise), Kompressor, EQ, Stille kürzen, Blenden
- Kapitel, Kommentare (mit Emoji-Schnellmarken) und Untertitel (SRT/VTT), die beim Schneiden der Spur ihres Sprechers folgen
- **Clips:** Passagen aus Kurve oder Transkript für später ablegen (Taste C) – mit Untertiteln, Kapiteln, Kommentaren und Hüllkurve, für ein Projekt oder alle, auf Wunsch als Kopie in einem Ordner
- Aufnahme direkt im Editor, Wahl von Ein- und Ausgabegerät
- Export als MP3 oder WAV (mit Kapiteln), Projekte speichern (`.podcast`), Audacity-Projekte (`.aup3`) öffnen
- Bearbeitungsprotokoll pro Spur und „Rezepte“, um dieselben Schritte auf andere Aufnahmen anzuwenden
- Automatisches Zwischenspeichern der letzten 10 Sitzungen, auf Wunsch Backups in einen Ordner

Alle Tastenkürzel zeigt die Taste **?** im Editor.

## Starten

**Am einfachsten:** **[lennartschneider.github.io/podcast-editor](https://lennartschneider.github.io/podcast-editor/)** im Browser öffnen – fertig.

**Lokal auf dem eigenen Rechner** (z. B. ohne Internet):

- **Windows:** `Start.bat` doppelklicken (braucht [Python](https://www.python.org/)). Der Podcast Editor öffnet sich in einem eigenen Fenster ohne Adressleiste (Chrome oder Edge im App-Modus; ohne beide im Standardbrowser).
- **Mac / Linux:** `start.command` doppelklicken (beim ersten Mal im Terminal einmal `chmod +x start.command` eingeben) oder im Terminal in diesem Ordner
  `python3 -m http.server 8766` eingeben und `http://localhost:8766` öffnen.

Ein kleiner lokaler Server ist nötig, weil Browser Mikrofon und Gerätewahl nur über `https://` oder `localhost` erlauben – ein Doppelklick auf `index.html` reicht dafür nicht.

### Als App installieren (eigenes Fenster und Symbol)

Die Online-Version lässt sich in Chrome oder Edge installieren: auf das Installieren-Symbol in der Adressleiste klicken (oder Menü → „Podcast Editor installieren“). Danach startet sie wie ein normales Programm aus dem Startmenü oder der Taskleiste, ohne Adressleiste und mit eigenem Symbol, und die Oberfläche öffnet sich auch ohne Internet. Ein Service Worker hält dafür nur die Programmdateien bereit, deine Aufnahmen berührt er nicht. Neue Versionen kommen beim nächsten Start mit Internet automatisch an.

Die installierte App meldet sich für `.podcast`-Dateien an: Ein Doppelklick öffnet das Projekt direkt im Editor. Beim ersten Mal fragt der Browser nach der Erlaubnis. Öffnet Windows ein anderes Programm: Rechtsklick auf die Datei → „Öffnen mit“ → „Andere App auswählen“ → Podcast Editor → „Immer“.

Für die lokale Version gibt es auf Wunsch eine Desktop-Verknüpfung mit dem Symbol `icon.ico`: Rechtsklick auf `Start.bat` → „Verknüpfung erstellen“, danach in den Eigenschaften unter „Anderes Symbol“ die Datei `icon.ico` wählen.

## Browser

| | Chrome / Edge | Safari / Firefox |
|---|---|---|
| Bearbeiten, Effekte, Aufnahme, Export | ✓ | ✓ |
| Wahl des Ausgabegeräts | ✓ | – |
| Backups in einen Ordner, „Speichern unter“-Dialog | ✓ | – (Dateien landen im Download-Ordner) |

Empfohlen: **Chrome oder Edge**. Auf dem Mac werden Tastenkürzel automatisch als ⌘ / ⌥ angezeigt.

## Wo deine Daten liegen

- Automatisch gespeicherte Sitzungen liegen im Speicher deines Browsers (nur auf deinem Gerät). Wer die Browserdaten löscht, löscht auch sie – wichtige Projekte daher als `.podcast` speichern oder die automatische Sicherung in einen Ordner einschalten.
- Es wird nichts hochgeladen und nichts getrackt.

## Verwendete Bibliotheken

Wird bei Bedarf von [cdnjs](https://cdnjs.com/) geladen (nur diese Funktion braucht dafür Internet):

- [lamejs](https://github.com/zhuker/lamejs) – MP3-Export (LGPL-3.0)

Audacity-Projekte (`.aup3`, auch größer als 2 GB) liest der Editor mit einem eigenen SQLite-Leser direkt aus der Datei – ohne Zusatzbibliothek.

## Lizenz

[MIT](LICENSE) – frei nutzbar, veränderbar und weitergebbar.

Ausgenommen ist der Ordner `demo/` (Beispielprojekt): Ton, Musik und Texte darin sind urheberrechtlich geschützt und dürfen nur im Editor zum Ausprobieren genutzt werden.
