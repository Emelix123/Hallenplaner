# Hallenplaner

Ein Planer für Hallenaufbau und Bestuhlung, der aus **einer einzigen HTML-Datei** besteht.
Er braucht keinen Webserver, keine Installation und keine Internetverbindung. Alle Pläne
werden als **JSON-Datei** gespeichert, können wieder geöffnet, bearbeitet und als neue Datei gespeichert werden.

## Starten

1. `hallenplaner.html` per Doppelklick in einem aktuellen Browser öffnen (Chrome, Edge, Firefox oder Safari).
2. Im Startfenster **Neue Halle anlegen**, **Plan öffnen** oder **Beispiel laden** wählen.

Die Datei kann auf einen USB-Stick, ein Netzlaufwerk oder in eine Cloud-Ablage kopiert und überall genutzt werden.

## Speichern und Öffnen

| Aktion | So geht's |
|---|---|
| Speichern | `Strg+S` oder Disketten-Symbol. Beim ersten Mal wird nach Dateiname und Ort gefragt. |
| Als neue Datei speichern | `Strg+Shift+S` oder *Datei → Als neue Datei speichern…* (z. B. Variante „Plan B“) |
| Öffnen | `Strg+O`, *Datei → Öffnen…* oder JSON-Datei einfach ins Fenster ziehen |
| Pläne zusammenführen | *Datei → Anderen Plan hinzufügen (zusammenführen)…* übernimmt Hallen und Objekte aus einer zweiten Datei |

* In Chrome und Edge wird beim Speichern direkt in die geöffnete Datei geschrieben. In anderen Browsern
  wird die JSON-Datei heruntergeladen (Ordner *Downloads*).
* Zusätzlich sichert der Planer den aktuellen Stand automatisch im Browser. Nach einem versehentlichen
  Schließen wird er beim nächsten Öffnen wiederhergestellt. Das ersetzt aber nicht das Speichern als Datei.
* Ein Hintergrundbild (z. B. ein eingescannter Hallengrundriss) wird mit in der JSON-Datei gespeichert.

Ein fertiger Beispielplan liegt unter [`beispiele/halle-kork-nikolausfeier.json`](beispiele/halle-kork-nikolausfeier.json).
Er wurde nach einer Skizze erstellt; die Original-Skizze liegt als Hintergrundbild bei (Reiter **Ebenen** → „Hintergrundbild“ einblenden).

## Funktionen

### Hallen
* **Rechteck**, **L-Form** oder **Wandzug** für beliebig verwinkelte Grundrisse
  (Wand für Wand mit Richtung bzw. freiem Winkel und Länge eingeben, mit Live-Vorschau).
* Hallen frei **zeichnen** (Werkzeug *Halle zeichnen*, `W`): Eckpunkte anklicken, `Enter` oder Klick auf den Startpunkt schließt.
* **Mehrere Hallen bzw. Hallenteile** in einem Plan, jeweils mit eigenem Namen, eigener Größe, Wandstärke und Farbe.
* Eckpunkte in der Tabelle in Metern eingeben oder im Plan ziehen. Blaue Punkte auf der Wand fügen Ecken ein, `Alt+Klick` löscht eine Ecke.
* Wandlängen, Fläche und Umfang werden automatisch angezeigt.

### Objekte
* Eine Bibliothek mit klar erkennbaren Symbolen:
  * **Tische & Sitzplätze**: Rechteck- und Rundtische mit Stühlen, Bierzeltgarnitur, Stühle, Bänke, Sofa
  * **Bühne & Technik**: Bühne, Podeste, Treppe, Rednerpult, Lautsprecher, Mischpult, Leinwand, Traverse, Scheinwerfer
  * **Gastronomie & Verkauf**: Theke, Buffet, Verkaufs- und Getränkestand, Kühlschrank
  * **Raum & Bau**: Türen, Notausgänge, Fenster, Säulen, Trennwände
  * **Sicherheit**: Feuerlöscher, Erste Hilfe
  * **Boden & Flächen**: Aktionsflächen, Läufer/Teppich, Tanzfläche
* Bei jedem Objekt lassen sich **Breite, Länge (Tiefe), Position, Drehung, Farbe, Beschriftung und Notiz** eingeben.
  Maße akzeptieren `1,55 m`, `155 cm` oder einfach `155` (cm).
* Tische: Anzahl der Stühle pro Seite (oben/unten/links/rechts), Stühle oder Bänke, Stuhlfarbe.
  Rundtische: Anzahl der Stühle.
* Türen und Notausgänge rasten automatisch an der nächsten Wand ein.
* Eigene Objekte als **Vorlage** speichern (Rechtsklick → *Als Vorlage speichern*).

### Linien, Beschriftungen und Maße
* **Bodenlinien** (`L`) in beliebiger Farbe und Stärke, durchgezogen, gestrichelt oder gepunktet, optional mit Länge.
* **Pfeile** (`P`), **Texte** (`T`) mit Größe, fett und Hintergrund.
* **Maßlinien** (`D`) mit automatischem Maß oder eigenem Text.
* **Messen** (`M`): Abstand zwischen zwei Punkten anzeigen, ohne etwas anzulegen.

### Hilfen beim Planen
* **Raster** mit wählbarer Größe (1 cm bis 1 m). Intern wird in Zentimetern gerechnet.
* **Einrasten** am Raster, an Kanten und Mitten anderer Objekte und an Hallenecken (Hilfslinien erscheinen beim Ziehen).
* **Abstandsanzeige**: Beim Verschieben werden die Abstände zur Wand und zu den Nachbarobjekten angezeigt.
* **Bestuhlungs-Generator** (*Bestuhlung*):
  * Tischblöcke in Reihen und Spalten mit Abstand Kante-zu-Kante oder Achsmaß, auch schräg gestellt
  * Theater-Stuhlreihen mit Mittelgang und Reihenbuchstaben
  * Vervielfältigen der aktuellen Auswahl
* **Ausrichten, Verteilen und „Abstand setzen“** für mehrere ausgewählte Objekte, z. B. alle Tischreihen auf genau 1,55 m.
* **Nummerieren** von Tischen (z. B. „Tisch 1…24“, zeilenweise).
* **Gruppieren**, **Sperren**, **Ebenen** ein-/ausblenden und sperren (z. B. Bodenlinien sperren, damit sie beim Stellen der Tische nicht verrutschen).
* **Hintergrundbild** laden (Foto oder Scan eines Grundrisses) und über zwei Punkte mit bekanntem Abstand **kalibrieren**.
* **Rückgängig/Wiederholen** (bis zu 200 Schritte).

### Übersicht, Drucken und Export
* **Sitzplätze** und Stückzahlen live in der Statusleiste und im Reiter **Liste**.
* **Materialliste** zum Abhaken, kopierbar oder als CSV (z. B. für Excel).
* **Drucken / PDF** (`Strg+P`): Papierformat, Hoch- oder Querformat, automatischer Maßstab (z. B. 1:200),
  Kopfzeile, Legende, Maßstabsleiste und auf Wunsch eine Materialliste als zweite Seite.
* Export als **PNG**-Bild (hohe Auflösung) oder als **SVG** im Maßstab 1:100 (für Grafik- und CAD-Programme).

## Bedienung in Kürze

| Taste / Maus | Funktion |
|---|---|
| Klick / Rahmen ziehen | Auswählen / Mehrfachauswahl (`Shift` = hinzufügen) |
| Mausrad | Zoomen |
| Leertaste, mittlere oder rechte Maustaste ziehen | Ansicht verschieben |
| `F` oder `0` | Alles einpassen |
| Pfeiltasten | Verschieben (`Shift` = 10-fach, `Alt` = 1 cm) |
| `R` / `E` | 90° / 15° drehen |
| `Strg+D` | Duplizieren |
| `Strg+C` / `Strg+V` | Kopieren / Einfügen |
| `Strg+G` | Gruppieren |
| `Strg+Z` / `Strg+Y` | Rückgängig / Wiederholen |
| `Shift` beim Ziehen | nur waagerecht / senkrecht |
| `Strg` beim Ziehen | ohne Einrasten |
| Doppelklick | Beschriftung bearbeiten |
| Rechtsklick | Kontextmenü |
| `?` | Alle Tastenkürzel anzeigen |

## Dateiformat

Die JSON-Datei ist lesbar aufgebaut und kann bei Bedarf auch von Hand oder mit anderen Programmen bearbeitet werden.
Alle Längen sind in **Zentimetern** angegeben, `x`/`y` bezeichnen bei Objekten den Mittelpunkt.

```json
{
  "app": "Hallenplaner",
  "version": 1,
  "meta":    { "title": "…", "event": "…", "date": "2026-12-06", "author": "", "notes": "" },
  "halls":   [ { "name": "Halle 1", "pts": [[0,0],[3000,0],[3000,2000],[0,2000]], "wall": 25 } ],
  "objects": [ { "kind": "table", "x": 550, "y": 400, "w": 220, "h": 80, "rot": 0,
                 "seats": { "t": 3, "b": 3, "l": 0, "r": 0 }, "label": "Tisch 1" } ],
  "layers":  { "floor": { "visible": true, "locked": false }, "…": {} },
  "library": [],
  "background": null,
  "images":  {}
}
```

Beim Öffnen werden die Daten geprüft. Unbekannte oder fehlerhafte Einträge werden mit Standardwerten ergänzt oder ignoriert.
