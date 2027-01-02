[English](CandyTool.en.md)　/　[Start](README.md) · [CandyHub](CandyHub.md) · **CandyTool** · [CandyTweak](CandyTweak.md)

# CandyTool 2.1.1

**Windows x64 · Kostenlos über CandyHub · Bilder mit Beispieldaten**

## Dein erster Blick auf die Messwerte

CandyTool startet in der **Übersicht**. Links siehst du den Systemcheck und deine Schnellzugriffe, in der Mitte den Verlauf der Messwerte und rechts die aktiven Profile. Scrolle in der unteren Leiste zur Seite, um alle Bereiche zu erreichen. **Fehler melden** und **Feedback geben** findest du auf jeder Seite unten rechts.

![Übersicht mit Verlauf und unterer Leiste](images/CandyTool/home.png)

Die Demo läuft ohne Administratorrechte. Deshalb meldet der Systemcheck im Bild einen Punkt.

## Was passiert zwischen zwei Bildern?

Die Bildrate ist hoch und trotzdem stockt es? Auch bei einem guten Durchschnitt können einzelne Bilder zu lange brauchen. Blende **Frametime, FPS und 1 % Low** ein und schau beim nächsten Ruckler auf die Kurve. Dazu siehst du, wie heiß die GPU wird und wie viel Speicher belegt ist.

![FPS-Limit für ein einzelnes Spiel mit Messkurve](images/CandyTool/limiter_game.png)

**Probier es aus.** Fahre dieselbe Strecke zweimal, einmal mit und einmal ohne FPS-Limit. Starte die Benchmark-Aufzeichnung per Tastenkürzel. Vergleiche die Durchläufe und prüfe, ob die Bildzeiten gleichmäßiger werden. Sitzungsberichte und Verlauf helfen dir, ältere Ergebnisse wiederzufinden. Kopiere eine Ergebniskarte als Bild, speichere sie als PNG oder teile sie per E-Mail oder über Discord.

## Monitoring

![Sensorstatus mit aktuellem Wert, Minimum, Maximum und Durchschnitt](images/CandyTool/monitor.png)

Behalte Temperaturen, Taktraten und FPS in einem eigenen Fenster im Blick. Unter Windows zeigt dir der Sensorstatus zu Beginn alle Gruppen in einer Tabelle, im Spiel erscheint die Ansicht „Spiegel“. Wähle eine andere Vorlage oder ordne Kacheln, Beschriftungen und Kurven selbst an. Speichere je eine Ansicht für Windows und zum Spielen. CandyTool kann automatisch zwischen beiden wechseln. Solange das Fenster offen ist, holst du es über sein Symbol im Infobereich neben der Uhr nach vorn.

## Dein Overlay, vom schmalen Balken bis zur Kachelansicht

Öffne **Overlay** und grenze die Liste links über die Suche oder die Komponentenfilter ein. Die Vorschau bleibt sichtbar, auch wenn das Overlay im Spiel ausgeschaltet ist. So sieht das neue Design **Messstand** aus.

![Messstand mit CPU, GPU, RAM und FPS](images/CandyTool/workbench.png)

Wähle Sensoren für CPU, GPU, Arbeitsspeicher, Bildrate und DLSS aus. Sortiere sie, passe Namen, Warnschwellen und Darstellung an und speichere verschiedene Sensor-Sets. So kann beim Spielen eine Zeile reichen, während du beim Testen auch Hotspot, Leistungsaufnahme und VRAM siehst.

![Sensorauswahl mit Vorschau und Reihenfolge im Overlay](images/CandyTool/sensors.png)

Wähle ein Design, ändere Farben, Größe, Transparenz und Position und speichere deine Variante. Mit Tastenkürzeln kannst du die Anzeige im Spiel ein- und ausblenden.

![Designs, eigene Farben und Positionierung](images/CandyTool/design.png)

## Ein Profil pro Spiel

Für das Rennspiel möchtest du ein festes Limit, für dein nächstes Abenteuer HDR? Wähle das Spiel in der Bibliothek aus und lege fest, welche Einstellungen es vom Standard übernimmt. Beim Spielstart kann CandyTool das Profil automatisch wechseln.

![Spielprofil mit Sensor-Set, Lüftern, HDR und Bildrate](images/CandyTool/games_profile.png)

- **Bildrate und Monitor.** Setze ein globales oder individuelles Limit, orientiere dich an der Bildwiederholrate oder lasse die FPS frei. Für unterstützte Systeme gibt es NVIDIA-Treiberlimits, RTSS und Optionen für G-SYNC, V-Sync und Bildverdopplung (LFC).
- **Alle Spiele auf einen Blick.** Wähle FPS-Limit, HDR sowie Modell und DLSS-Version für jedes Spiel direkt in einer Tabelle.
- **Spiele ohne Launcher.** CandyTool findet sie von selbst, wenn sie in einem Ordner „Games“ oder „Spiele“ direkt auf einer Festplatte oder SSD liegen, zum Beispiel in `D:\Games`. Liegt ein Spiel woanders, trage seinen Ordner unter **DLSS & Upscaler** bei **Eigene Ordner** ein. Danach steht es auch im FPS-Limiter.
- **HDR.** Aktiviere HDR für ausgewählte Spiele oder schalte es manuell um. Wähle den Bildschirm und lege fest, was nach Spielende passieren soll.
- **DLSS, FSR und XeSS.** Prüfe Spielordner und Versionen, tausche unterstützte Upscaler-Dateien und stelle Originale wieder her. Für NVIDIA gibt es außerdem Treibervorgaben für Super Resolution, Ray Reconstruction und Frame Generation. Über **Profil einrichten** wählst du eigene NVIDIA-Vorgaben, ohne Spieldateien zu ändern. Der Dateitausch bei Anti-Cheat ist standardmäßig aus. Die Freigabe gilt für alle geschützten Spiele, jeden Tausch bestätigst du einzeln. Beachte die Spielregeln.

![Installierte Upscaler und NVIDIA-Vorgaben für ein Spiel](images/CandyTool/upscaler_game.png)

## Takt, Kühlung und Licht

**GPU-Tuning.** Prüfe Kartendaten und verfügbare Regler. Je nach Grafikkarte kannst du Takt, Speicher, Leistungslimit und GPU-Lüfter einstellen. Für unterstützte Karten gibt es eine Spannungs-Frequenz-Kurve, Undervolting und Auto-Tuning. Die Live-Werte zeigen den Verlauf der letzten Minute. Änderungen gelten erst nach **Anwenden**. Prüfe sie auf Stabilität. Die Werte im Bild sind keine Empfehlung.

![Spannungs-Frequenz-Kurve mit ausgewähltem Punkt](images/CandyTool/tuning_vf.png)

**Lüfter und Pumpe.** Kalibriere erkannte Ausgänge, wähle feste Drehzahlvorgaben oder temperaturabhängige Kurven und speichere Profile. Du kannst einzelne Ausgänge wieder an BIOS oder Treiber zurückgeben.

![Lüfterprofil mit Ausgängen, Regelung und Drehzahlen](images/CandyTool/fans.png)

**RGB.** Wähle erkannte Geräte und Anschlüsse einzeln aus oder gib ihnen einen gemeinsamen Effekt. Kombiniere Farben, Helligkeit und Animationen oder lass die Temperatur den Farbton bestimmen.

![Beleuchtungszonen und Effekte](images/CandyTool/rgb.png)

## Was braucht dein PC?

Der **Systemcheck** links in der Übersicht zeigt fehlende Komponenten und Berechtigungen. GPU-Werte, CPU-Auslastung, RAM und FPS funktionieren auch ohne PawnIO. Für CPU-Temperatur, CPU-Leistung, Mainboard-Werte und die Steuerung von Mainboard-Lüftern und Pumpe brauchst du den PawnIO-Treiber. Hardware, Treiber, Spiel und Bildschirm bestimmen, welche Optionen verfügbar sind.

In den Einstellungen findest du Treiberhilfe, Autostart, Tastenkürzel, Datenexport, Import und Zurücksetzen. Für Erkennungsprobleme gibt es eigene Diagnosen für Lüfter und RGB.

---

Öffne nach der Installation **Meine Apps** in CandyHub.

[**CandyHub für Windows herunterladen →**](https://github.com/CandyManHype/CandyHub-Rust/releases/latest/download/CandyHub-Setup.exe)　·　[Versionshinweise](https://github.com/CandyManHype/CandyHub-Rust/releases/latest)

[Start](README.md) · [CandyHub](CandyHub.md) · **CandyTool** · [CandyTweak](CandyTweak.md)
