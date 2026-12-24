# Eigene Apps – Downloads

Fertige Pakete einiger meiner Programme für macOS, Linux und Windows. Der Quelltext liegt nicht hier.

| App | Was | Neueste Version |
|---|---|---|
| **Michi** 道 | Strecken für Laufen und Rad planen, Garmin-Export, Trainingsplan | [Releases](../../releases?q=michi) |
| **Sora** 空 | Flugsimulator über die ganze Welt im Low-Poly-Stil, für Windows | [Releases](../../releases?q=sora) |

## Installieren

**macOS (11 oder neuer, Apple Silicon und Intel):** `.dmg` öffnen und die App in „Programme“ ziehen.
Die Apps sind nicht von Apple beglaubigt. Beim ersten Start deshalb: Rechtsklick auf die App → Öffnen. Auf neuerem
macOS einmal öffnen, dann Systemeinstellungen → Datenschutz & Sicherheit → „Trotzdem öffnen“.

**Linux (x86_64):** `.AppImage` ausführbar machen (`chmod +x`) und starten, oder das `.deb` installieren
(`sudo apt install ./michi_*.deb`, ab Ubuntu 22.04 bzw. Debian 12).

**Windows 11 (x86_64):** `Sora_…_x64-setup.exe` starten. Es braucht keine Administratorrechte und lässt sich unter
„Installierte Apps“ wieder entfernen. Das Programm ist nicht signiert. Windows zeigt deshalb „Der Computer wurde durch
Windows geschützt“: Lade es nur von hier, vergleiche die Prüfsumme (unten), dann „Weitere Informationen“ → „Trotzdem
ausführen“.

## Updates

Michi fragt beim ersten Start, ob es nach neuen Versionen suchen soll. Wenn ja, lädt es höchstens einmal
am Tag `michi/latest.json` aus diesem Repo, ohne Kennung. Installiert wird erst nach einem Klick und nur, wenn die
Unterschrift zum Schlüssel passt, der in der App eingebaut ist (Tauri-Updater, minisign). Die Unterschrift ist an die
Versionsnummer gebunden; eine ältere Version lässt sich nicht als neue ausgeben.

Sora macht es ab Version 0.10.0 genauso, mit `sora/latest.json` und einem eigenen Schlüssel. Wer noch Beta 1 hat, installiert die neue
Version einmal von Hand darüber.

## Prüfen

Jedes Release enthält `SHA256SUMS`:

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing
```

Unter Windows in der PowerShell, das Ergebnis mit der Zeile in `SHA256SUMS` vergleichen:

```powershell
Get-FileHash .\Sora_*_x64-setup.exe -Algorithm SHA256
```

Die `.sig`-Dateien sind die Unterschriften für den Updater.

## Daten

Die Apps speichern alles nur auf dem eigenen Rechner. Es gibt kein Konto und keine Telemetrie.
Für Karten, Höhen, Wetter, Suche und Ortsnamen fragen sie freie Dienste im Internet; die sehen dabei deine Internetadresse und
den Kartenausschnitt.

## Lizenz

Sora ist kostenlos für den privaten Gebrauch. Die Bedingungen stehen in `LIZENZ.txt`, die Lizenzen der fremden Teile in
`DRITTE-LIZENZEN.txt`; beide liegen bei jedem Release von Sora und im Programmordner.
