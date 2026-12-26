# CandyHub

**Windows x64 · Version 1.0.2** · [English](README.en.md)

Installiere, öffne und aktualisiere deine Apps direkt in CandyHub. Der Hub ist kostenlos und startet ohne Lizenzcode.

[**CandyHub für Windows herunterladen**](https://github.com/CandyManHype/CandyHub-Rust/releases/latest/download/CandyHub-Setup.exe)

Du brauchst nur **CandyHub-Setup.exe**. Die JSON-Datei im Release verwendet der Hub für die automatische Prüfung von Updates.

![CandyHub unter „Meine Apps“ mit Beispieldaten](images/CandyHub/01-my-apps.png)

## Eine App freischalten

1. Wähle unter **Meine Apps** die gewünschte App und klicke auf **Freigabe anfragen**.
2. Gib deinen Namen oder ein Kürzel ein. CandyHub ergänzt die PC-Kennung.
3. Sende die Anfrage. Der Hub zeigt den Status an und holt die Freigabe automatisch ab.
4. Sobald **Freigegeben** erscheint, kannst du die App direkt im Hub installieren.

Jede Freigabe gilt für eine App auf einem PC. Die Anfrage wird über Cloudflare verarbeitet. Der Betreiber erhält einen privaten Discord-Hinweis. Du selbst brauchst kein Discord-Konto. Teile deine PC-Kennung und Freigabedaten nur über die Anfrage im Hub.

## Updates und Offline-Nutzung

CandyHub prüft die signierten Paketdaten vor dem Start des Setups. Für Downloads brauchst du eine Internetverbindung. Freigegebene Apps prüfen den gespeicherten Nachweis beim Start auf deinem PC. Die Online-Prüfung erfolgt einmal täglich je Freigabe, auch wenn du die App öfter startest. Läuft die App durchgehend, beginnt die Erneuerung bis zu 15 Sekunden vor Ablauf. Offline gilt die Freigabe höchstens 24 Stunden ab der letzten erfolgreichen Prüfung. Ein früheres Ablaufdatum gilt auch offline. Bei einer bestätigten Sperre endet der Zugriff.

![Sprache und Geräteinformationen in den CandyHub-Einstellungen mit Beispieldaten](images/CandyHub/02-settings.png)
