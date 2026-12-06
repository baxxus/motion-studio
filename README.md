<div align="center">

# Motion Studio

**Aus Text, Artikel oder Video-Link wird ein fertiges Kurz- oder Erklärvideo.**
Läuft lokal auf deinem Rechner. Eigene API-Keys, eigene Daten, keine Abo-Gebühr.

[**⬇ Download**](https://github.com/baxxus/motion-studio/releases/latest)

</div>

---

## Was Motion Studio macht

Du gibst eine Quelle vor (Artikel, YouTube-Link oder eigener Text). Motion Studio entwickelt daraus Story und Storyboard, erzeugt Bilder, Stimme und Musik und rendert ein fertiges Video mit Untertiteln.

- **Kurzvideos** für Shorts, Reels und TikTok und **Erklärvideos** in 16:9
- **Sichtweise** neutral, kritisch oder positiv, bei sachlich bleibenden Fakten
- **Marken** mit eigenen Farben, Schriften und Abspann
- **Stimmen:** kostenlose Edge-Stimme, lokale Stimmen über Voicebox, ElevenLabs
- **Kostenanzeige** vor jeder bezahlten Aktion und pro Video
- **Automatische Qualitätsprüfung** von Lautheit, Untertiteln, Länge und Zahlen
- **Alles lokal:** Projekte liegen auf deinem Rechner, Keys im Schlüsselbund deines Systems

## Installation

| System | Datei | Stand |
|---|---|---|
| macOS (Apple Silicon, ab macOS 12) | `Motion-Studio_<Version>_aarch64.dmg` | verfügbar |
| Windows 11 | Setup-Datei | in Vorbereitung |

### macOS
1. DMG öffnen und **Motion Studio** in den Ordner **Programme** ziehen.
2. Die App ist nicht von Apple signiert. Beim ersten Start: **Systemeinstellungen → Datenschutz & Sicherheit → „Trotzdem öffnen“** und mit Passwort bestätigen. Das ist nur einmal nötig.

### Erster Start
Ein Assistent führt dich durch vier Schritte:

1. **Willkommen:** zeigt den Datenordner, in dem alle Projekte liegen.
2. **KI-Keys:** Du brauchst **mindestens einen Text-Anbieter** (z. B. Anthropic/Claude, OpenAI, Google Gemini oder DeepSeek). Ein *API-Key* ist der Zugangsschlüssel zu deinem Konto beim Anbieter. Über **„Key-Seite öffnen“** kommst du direkt dorthin, kopierst den Key und fügst ihn ein. Er wird geprüft und im Schlüsselbund gespeichert. Abgerechnet wird direkt beim Anbieter.
3. **Stimme:** Die Edge-Stimme funktioniert sofort. Optional kannst du Voicebox (lokal) oder ElevenLabs nutzen.
4. **Browser:** Videos werden mit Chrome erzeugt. Ist keines installiert, lädt Motion Studio einmalig einen eigenen Browser (rund 150 MB).

## Updates
Motion Studio sucht kurz nach dem Start nach einer neuen Version und fragt, ob du installieren willst. Manuell: **Hilfe → Nach Updates suchen …**. Die installierte Version steht dezent unten in der Seitenleiste.

## Wenn etwas nicht klappt
**Hilfe → Diagnose-Export …** erstellt eine ZIP-Datei mit Logs und Systeminfos. Keys, Projektinhalte und Projektnamen sind darin nicht enthalten.

## Deinstallieren
App löschen (macOS: aus Programme in den Papierkorb). Deine Daten bleiben im Datenordner erhalten, Keys entfernst du vorher in *Einstellungen → KI & Kosten* oder im Schlüsselbund (Eintrag `de.motionstudio.app`).

## Hinweise
- Die Kosten der KI-Dienste trägst du selbst. Motion Studio selbst ist kostenlos.
- Für Inhalte, Quellen und Rechte (Bilder, Musik, Stimmen) bist du selbst verantwortlich.
- Die App bündelt Drittkomponenten (u. a. ffmpeg, Node.js, Python, yt-dlp, HyperFrames) unter deren jeweiligen Lizenzen.
- Bereitgestellt **ohne Gewähr**, siehe [Lizenz](LICENSE).
