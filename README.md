# LMU-Overlay

Strategie-Overlay für **Le Mans Ultimate**: Tank, Energie, Boxenstopps, Gegner in der Klasse und Wetter,
direkt über dem Spiel. Das Overlay **liest nur** aus LMU (lokale Schnittstelle des Spiels) und steuert
nichts im Spiel.

## Download

**[➜ Neueste Version herunterladen](https://github.com/wurstkuchl-dev/lmu-overlay/releases/latest)**:
dort unter „Assets“ die Datei `lmu-overlay.exe` laden. Keine Installation nötig.

Voraussetzungen: Windows 10/11 mit der Microsoft-Edge-WebView2-Laufzeit (ist meist schon da).
LMU muss im **randlosen Fenster (Borderless)** laufen, im exklusiven Vollbild bleibt das Overlay
unsichtbar.

> Die `.exe` ist nicht signiert. Windows SmartScreen warnt deshalb evtl. („Der PC wurde geschützt“):
> „Weitere Informationen“, dann „Trotzdem ausführen“.

## Bedienung

Das Overlay zeigt dir Strategie-Werte (Tank, Energie, Stopps, Wetter) über dem Spiel.
Es liest nur aus LMU. Es steuert nichts im Spiel.

### 1. Start

1. **Vor dem Spiel starten:** `lmu-overlay.exe` doppelklicken. Beim Start holt sich das
   Overlay einmal kurz den Fokus. Läuft LMU schon, verliert das Spiel dabei einmal die Tastatur.
2. **SmartScreen:** Die Datei ist nicht signiert. Windows warnt evtl. („Der PC wurde geschützt“).
   Dann „Weitere Informationen“, dann „Trotzdem ausführen“.
3. **LMU im randlosen Fenster (Borderless)** laufen lassen. Im exklusiven Vollbild liegt kein
   Fenster darüber, das Overlay bleibt unsichtbar.
4. **Das Symbol** (kleine dunkle Kachel mit grünem Balken und Zielflagge) sitzt unten rechts im
   Infobereich der Taskleiste. Oft liegt es unter dem Pfeil „^“ (Überlauf). Zieh es aus dem
   Überlauf in die Leiste, dann bleibt es immer sichtbar.
5. **Erster Start:** Das Overlay startet im Bearbeiten-Modus mit einer Einführungskarte.
   Klick auf **„Verstanden“**, dann ist sie weg und kommt nicht wieder. Ohne „Verstanden“
   (Sperren per Kürzel oder Menü) kommt sie beim nächsten Start erneut.

Beenden: Symbol, Rechtsklick, **Beenden**.

### 2. Im Rennen

**Gesperrt (Normalfall, jeder Start):** Das Overlay ist klickdurchlässig. Alle Mausklicks gehen
ans Spiel. Kein Rahmen, kein Griff. Dem Spiel wird nichts weggenommen.

**Bearbeiten:** Ein Kürzel (Strg+Umschalt+F10), ein Linksklick aufs Symbol oder das Menü schaltet um.
Du siehst einen gestrichelten Rahmen, eine Hinweisleiste und unten rechts einen Griff.
- **Verschieben:** an der Kopfzeile ziehen (auch an der Hauptaussage).
- **Größe ändern:** am Griff unten rechts ziehen. Die Breite gilt, wie du sie ziehst; die Höhe zieht
  nur eine **Obergrenze**: das Fenster ist immer so hoch wie der Inhalt des gerade gezeigten Reiters
  (kleiner Reiter = kleines Fenster, nichts Leeres darunter). Ist der Inhalt höher als die Obergrenze,
  scrollt die Karte innen. Ohne eigene Obergrenze sind es 80 % der Bildschirmhöhe.
- **Fertig:** dasselbe Kürzel noch einmal oder Linksklick aufs Symbol.
- **Auto-Sperre:** Nach 30 Sekunden ohne Mausbewegung über dem Overlay sperrt es sich selbst.
  Lage und Größe werden dabei gespeichert. Die Einführungskarte hält die Sperre an.

**Reiter statt Auf- und Zuklappen:** Unter der Hauptaussage sitzt eine Leiste mit einem Reiter je
Abschnitt (Symbol und Kurzname, Ampelsymbol und -farbe). Das sind Boxenstopp, Stopp jetzt, Standzeit, Nach dem
Stopp, Gegner, Wetter, **Strategie**, **Stopp sparen?**, Rennen und Letzter Stopp (höchstens 12 Reiter). Ein Klick zeigt genau diesen einen Abschnitt, ein
Klick auf den aktiven Reiter blendet ihn wieder aus (in der Zuschauer-Ansicht bleibt dann die Leiste als kompakte Übersicht stehen, auch bei gesperrtem Fenster, dort ohne Klick). Der
aktive Reiter ist hervorgehoben und wird für den nächsten Start gemerkt. Die Leiste erscheint, wenn das
Fenster anklickbar ist (Bearbeiten oder „Immer verschiebbar“); gesperrt gehen Klicks ans Spiel, der
gewählte Abschnitt bleibt aber sichtbar. Per Kürzel (siehe Abschnitt 3) wechselst du den Reiter auch
gesperrt. Die Gelbphase erscheint von selbst oben, unabhängig vom Reiter. In der Fahrer-Ansicht gilt
weiter die schlanke Auswahl; es gibt dort nur Reiter für Abschnitte, die gerade etwas zeigen (das Kürzel
überspringt die übrigen), und wählst du einen Reiter, siehst du nur diesen Abschnitt. Zeigt die Ansicht den
gewählten Reiter nicht, sieht es aus wie „kein Reiter“; die Wahl bleibt gemerkt. Auch die
Hinweise lassen sich einklappen. Im Browser (`?browser`) bleiben die Abschnitte wie bisher aufklappbar.

**Strategie wählen (Reiter „Strategie“):** Der Reiter zeigt bis zu drei Möglichkeiten, wie viele
Boxenstopps du fahren könntest (einen weniger, so viele wie jetzt, einen mehr), je mit Ziel-Verbrauch, ungefähr
gewonnener oder verlorener Zeit und einer **Empfehlung**. Die Wahl triffst du

- **per Klick** auf eine Zeile (nur wenn das Fenster anklickbar ist: Bearbeiten oder „Immer verschiebbar“),
- **per Kürzel** Strg+Umschalt+F6 (nächste) und Strg+Umschalt+F5 (vorherige; Reihe: keine Wahl, dann aufsteigend),
- oder im **Menü am Symbol, „Strategie ▸“**.

Die gewählte Strategie wirkt auf „Boxenstopp“ (nächste Stopp-Runde) und „Letzter Stopp“ (Füllung je Stopp) und
wird für dieses Rennen gemerkt; ein anderes Rennen startet ohne Wahl. Wird sie unerreichbar, bekommst du einen
Hinweis mit einem Vorschlag, das Overlay wechselt **nicht** von selbst. In der Fahrer-Ansicht steht eine Zeile
mit deiner Wahl.

**„Kann ich einen Stopp sparen?“** (Reiter „Stopp sparen?“, ersetzt die früheren Reiter „Sparen“ und
„Verbrauchsziel“): oben steht die Antwort in einem Satz („Nein – bleib bei 5 Stopps …“). Darunter je ein Balken für
Energie und Tank („jetzt 3,01 % ▸ nötig 2,63 %“). Die Ampel leuchtet nur, wenn du etwas tun musst (grün: nicht
nötig, gelb: Sparen lohnt, rot: ein Stopp mehr droht). Die Rechendetails stehen unter ⓘ.

**Ist-Werte in Klammern:** Den aktuellen Wert findest du hinter der Schätzung, nicht in einer eigenen Kachel,
zum Beispiel „Energie reicht noch für 21,1 Runden (jetzt 63,9 %)“ oder „Verbrauch je Runde 2,97 % (letzte Runde 2,75 %)“.

**Flaggen-Banner:** Oben über der Hauptaussage erscheint bei Bedarf eine Zeile, auch in der Fahrer-Ansicht und
bei gesperrtem Fenster:
- **„Gelb auf der Strecke“**, wenn das Spiel Gelb meldet, aber alle drei Sektoren gleich sind; **„Gelb in Sektor X“**,
  wenn die Sektoren verschieden sind. Das Banner bleibt nach dem letzten Gelb noch ca. 6 Sekunden stehen (Nachlauf),
  damit es nicht flackert.
- **Blaue Flagge** (nur für dein eigenes Auto): „schnelleres Auto hinter dir“.
- Eine Full-Course-Yellow-/Safety-Car-Phase hat Vorrang und erscheint zusätzlich als Abschnitt „Gelbphase“ ganz oben.

**Ansicht** (Kürzel Strg+Umschalt+F11 oder Menü; im Bearbeiten-Modus auch der Knopf **⇄**):
- **Automatisch:** Fährst du selbst, zeigt es die Fahrer-Ansicht, sonst die Zuschauer-Ansicht.
- **Fahrer:** schlank, nur das Wichtigste.
- **Zuschauer:** alles, mit Hinweisen und Erklärungsknopf.

**Erklärungen:** Der Knopf **ⓘ** (oder Menü „Erklärungen anzeigen“) blendet zu jedem Wert eine
kurze Erklärung ein oder aus. In der Fahrer-Ansicht gibt es ihn nicht.

### 3. Tastenkürzel

Sie gelten überall, auch im Spiel. Strg+Alt meiden wir, auf deutschen Tastaturen ist das AltGr.

| Kürzel | Wirkung |
|---|---|
| Strg+Umschalt+F9 | Overlay aus- und einblenden |
| Strg+Umschalt+F10 | Bearbeiten an/aus |
| Strg+Umschalt+F11 | Ansicht wechseln (Automatisch, Fahrer, Zuschauer) |
| Strg+Umschalt+F12 | Fenster auf den Bildschirm zurückholen |
| Strg+Umschalt+F8 | Nächster Reiter (inkl. „kein Reiter“) |
| Strg+Umschalt+F7 | Vorheriger Reiter |
| Strg+Umschalt+F6 | Strategie: nächste wählen (inkl. „keine Wahl“) |
| Strg+Umschalt+F5 | Strategie: vorherige wählen |

**Ändern (ohne Datei):** Menü am Symbol, **Tastenkürzel ändern…**. Das Overlay schaltet dafür auf
Bearbeiten (die Auto-Sperre ruht) und zeigt eine Karte. Je Aktion siehst du die aktuelle Belegung und
drei Knöpfe: **Ändern** (danach die neue Kombination drücken; **Esc** bricht ab), **Aus** (Kürzel
abschalten) und **Vorgabe**. Die Kürzel werden sofort neu angemeldet und gespeichert. Ist eine
Kombination schon vergeben oder von einem anderen Programm belegt, steht das gleich an der Zeile.
**Fertig** schließt die Karte. Solange sie auf eine Taste wartet, bekommt das Overlay kurz die Tastatur
(das Spiel verliert den Fokus, danach einmal ins Spiel klicken).

**Ändern (per Datei):** Overlay beenden. Datei `%APPDATA%\lmu-overlay\einstellungen.json` im Editor öffnen
(Pfad in die Explorer-Adresszeile einfügen). Dort steht der Block `tasten`:

```json
"tasten": {
  "ausblenden": "Strg+Umschalt+F9",
  "bearbeiten": "Strg+Umschalt+F10",
  "ansicht": "Strg+Umschalt+F11",
  "zurueckholen": "",
  "reiter_weiter": "Strg+Umschalt+F8",
  "reiter_zurueck": "Strg+Umschalt+F7",
  "strategie_weiter": "Strg+Umschalt+F6",
  "strategie_zurueck": "Strg+Umschalt+F5"
}
```

- Schreibweise: `Strg`, `Umschalt`, `Alt`, `Win` plus **eine** Taste (F1 bis F24, A bis Z, 0 bis 9),
  verbunden mit `+`. Buchstaben und Ziffern gehen nur mit Strg, Alt oder Win.
- **Leer (`""`) = Kürzel aus.**
- Nur ändern, solange das Overlay **beendet** ist. Beim Speichern schreibt es die ganze Datei neu
  und überschreibt sonst deine Änderung.
- **Kürzel schon belegt** (von einem anderen Programm, oder zweimal vergeben, oder unlesbar):
  Das Overlay läuft trotzdem. Dieses eine Kürzel fehlt. Im Symbol-Menü steht ausgegraut
  „Tastenkürzel nicht verfügbar – …“ mit dem Grund. Beim ersten Start weist auch die
  Einführungskarte darauf hin. Wähle dann eine andere Taste.

### 4. Menü am Symbol

- **Linksklick:** Bearbeiten an/aus.
- **Rechtsklick:** Menü. Hinter den Einträgen steht das Kürzel, falls eines gilt.

Einträge von oben nach unten:
- **Bearbeiten: verschieben, Größe ändern** (Haken): wie der Linksklick.
- **Immer verschiebbar** (Haken, wird gespeichert, Einstellung `immer_verschiebbar`): das Fenster ist
  dauerhaft nicht klickdurchlässig und lässt sich jederzeit an Kopfzeile/Hauptaussage mit der Maus
  ziehen (Größe über den Griff unten rechts), ohne Rahmen und ohne Hinweisleiste, keine Auto-Sperre.
  Klicks auf das Overlay gehen dann nicht mehr ans Spiel; die Tastatur bleibt beim Spiel. Das
  Bearbeiten-Kürzel zeigt weiter Rahmen/Hinweis und fällt danach auf „immer verschiebbar“ zurück.
- **Overlay ausblenden / einblenden:** Anzeige weg oder wieder da.
- **Fenster zurückholen:** holt ein verlorenes Fenster oben rechts auf den Bildschirm.
- **Ansicht ▸ Automatisch / Fahrer / Zuschauer:** eine Auswahl, wie in Abschnitt 2.
- **Strategie ▸ Keine Wahl / die Kandidaten:** wählt die Strategie wie der Klick im Reiter (Abschnitt 2). Die
  Einträge nennen die Stopps und die Empfehlung („4 Stopps – empfohlen“).
- **Schrift und Größe ▸**
  - **Schrift größer / kleiner:** in 10-%-Schritten.
  - **Schrift zurücksetzen (100 %).**
  - **Maximale Höhe zurücksetzen:** vergisst die per Griff gezogene Obergrenze (wieder 80 % der Bildschirmhöhe;
    die Höhe folgt sonst immer dem Inhalt).
  - **Größe und Position zurücksetzen:** Vorgabegröße, oben rechts, Obergrenze wieder Vorgabe.
- **Transparenz ▸** (Einstellung `deckkraft`, wird gespeichert): Deckkraft des Hintergrunds im Overlay,
  100 %, 90 %, 86 % (Vorgabe), 65 %, 50 %, 35 %. Nur der Hintergrund wird durchsichtig, die Schrift
  bleibt voll lesbar. Wirkt sofort, im Browser nicht.
- **Tastenkürzel ändern…:** öffnet die Karte aus Abschnitt 3.
- **Erklärungen anzeigen** (Haken): wie der Knopf ⓘ.
- **Erweitert ▸**
  - **Immer im Vordergrund** (Haken): Overlay liegt über anderen Fenstern.
  - **Im Browser öffnen:** zeigt dieselbe Anzeige im Browser (Adresse `http://localhost:8765`).
  - **Einführung erneut zeigen:** die Karte vom ersten Start, schaltet dafür Bearbeiten ein.
- **Tastenkürzel nicht verfügbar – …** (grau, nur wenn ein Kürzel nicht ging).
- **Beenden.**

Wer mit der Maus über das Symbol fährt, sieht den Zustand: „gesperrt“, „Bearbeiten“ oder
„ausgeblendet“.

### 5. Wenn etwas nicht klappt

- **Overlay unsichtbar:** (1) LMU im exklusiven Vollbild? Auf Borderless umstellen.
  (2) Ausgeblendet? Strg+Umschalt+F9 oder Menü „Overlay einblenden“.
  (3) Außerhalb des Bildschirms? Siehe nächster Punkt.
- **Fenster weg (z. B. Monitor gewechselt):** Strg+Umschalt+F12 oder Menü **Fenster zurückholen**.
  Oder Menü, **Größe und Position zurücksetzen**.
- **Ein Klick ins Overlay nimmt dem Spiel die Tastatur:** Vorgabe ist, dass das Overlay dem
  Spiel den Fokus nicht nimmt (`"kein_fokus": true`). Klick danach einmal ins Spiel. Sperre das
  Overlay möglichst, bevor du fährst. Gesperrt gehen alle Klicks ans Spiel.
- **Overlay bleibt nach dem Einblenden leer (F9 aus und ein):** In der `einstellungen.json`
  (Overlay beendet) `"kein_fokus": false` eintragen. Das ist das frühere Verhalten, dabei kann
  ein Klick ins Overlay dem Spiel aber den Fokus nehmen.
- **Meldung „Port 8765 ist schon belegt“:** Meist läuft das Overlay schon (Symbol im Infobereich,
  oder im Task-Manager; die `.exe` erscheint dort als zwei Prozesse). Das alte beenden. Sonst
  anderen Port wählen: `"port": 8766` in der `einstellungen.json` (bei beendetem Overlay) oder
  Start mit `lmu-overlay.exe --port 8766`.
- **Meldung zu WebView2:** Die Microsoft-Edge-WebView2-Laufzeit fehlt. Bei Microsoft
  „WebView2 Runtime“ installieren. Die Anzeige im Browser geht trotzdem.
- **Einstellungen zurücksetzen:** Overlay beenden, Datei `%APPDATA%\lmu-overlay\einstellungen.json`
  löschen, neu starten. Danach gilt wieder alles wie beim ersten Start (inkl. Einführungskarte).
- **Anzeige im Browser oder auf einem Zweitgerät:** Menü **Erweitert, Im Browser öffnen** zeigt sie
  am PC. Fürs Handy oder Tablet im Heimnetz mit `lmu-overlay.exe --im-netz` starten (z. B. über
  eine Verknüpfung, Ziel mit angehängtem `--im-netz`). Die Adresse
  `http://<IP-des-PCs>:8765/` steht dann in der Ausgabe, aber die `.exe` hat keine Konsole.
  Die IP findest du in Windows unter Netzwerkeinstellungen. Die Windows-Firewall fragt beim
  ersten Mal nach einer Freigabe.
