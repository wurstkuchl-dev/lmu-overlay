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
- **Größe ändern:** am Griff unten rechts ziehen. Die Höhe passt sich dem Inhalt an. Ziehst du die
  Höhe von Hand, ist das „Höhe automatisch anpassen“ aus (im Menü wieder einschaltbar).
- **Fertig:** dasselbe Kürzel noch einmal oder Linksklick aufs Symbol.
- **Auto-Sperre:** Nach 30 Sekunden ohne Mausbewegung über dem Overlay sperrt es sich selbst.
  Lage und Größe werden dabei gespeichert. Die Einführungskarte hält die Sperre an.

**Auf- und zuklappen:** Klick auf einen Abschnittskopf klappt ihn auf oder zu. Das geht nur im
Bearbeiten-Modus, sonst gehen die Klicks ans Spiel. Auch die Hinweise lassen sich so einklappen.
Das Overlay merkt sich den Zustand für den nächsten Start. In der Fahrer-Ansicht sind
Abschnittsköpfe und Hinweise nicht klickbar bzw. ausgeblendet. Klapp dort vorher in der
Zuschauer-Ansicht.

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

**Ändern:** Overlay beenden. Datei `%APPDATA%\lmu-overlay\einstellungen.json` im Editor öffnen
(Pfad in die Explorer-Adresszeile einfügen). Dort steht der Block `tasten`:

```json
"tasten": {
  "ausblenden": "Strg+Umschalt+F9",
  "bearbeiten": "Strg+Umschalt+F10",
  "ansicht": "Strg+Umschalt+F11",
  "zurueckholen": ""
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
- **Schrift und Größe ▸**
  - **Schrift größer / kleiner:** in 10-%-Schritten.
  - **Schrift zurücksetzen (100 %).**
  - **Höhe automatisch anpassen** (Haken): Fensterhöhe folgt dem Inhalt.
  - **Größe und Position zurücksetzen:** Vorgabegröße, oben rechts, Höhe wieder automatisch.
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
