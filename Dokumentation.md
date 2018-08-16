# ContentScroll
Horizontal Inhalte scrollen in moziloCMS

## Funktionalität
Das ContentScroll Plugin erstellt für gegebenen Inhalte einen horizontal navigierbaren Slider.

## Vorraussetzungen
Folgende Vorraussetzungen sind für das ContentScroll Plugin notwendig:
- moziloCMS ab Version 2.0
- Aktiviertes Javascript im Browser

## Download
[ContentScroll-master.zip](https://github.com/devmount-mozilo/ContentScroll/archive/master.zip) [~86 KB]

## Installation

#### moziloCMS Installer
Das Plugin kann im moziloCMS Backend unter _Plugins_ installiert werden. Dazu die gepackte Plugindatei auswählen (.zip-Datei mit exakt dem gleichen Namen wie das Plugin selbst) und mit _Install_ bestätigen. Das jetzt aufgeführte ContentScroll Plugin kann nun aktiviert und konfiguriert werden.

#### Manuell
Zur manuellen Installation des Plugins, wird ein Serverzugang wie FTP oder SSH benötigt.
- Die .zip-Datei entpacken und den Ordner ContentScroll in das Pluginverzeichnis: `<moziloroot>/plugins/` von Mozilo hochladen.
- Ordner- und Dateirechte (chmod) auf 777 für Ordner und 666 für Dateien setzen.
- Im Backend unter Plugins das jetzt aufgeführte ContentScroll Plugin aktivieren und die gewünschte Konfiguration setzen.

## Pluginsyntax

    {ContentScroll|<height>|<content>} 

Zeigt gewünschte Inhalte des ContentScroll Plugins an.

1. Parameter `<height>`:
Höhe des Inhalts in Pixeln (z.B. 200)
1. Parameter `<content>`:
Inhalt, welcher horizontal gescrollt werden soll (z.B. Thumbnails einer Bildergalerie)

#### Hinweis
In manchen Layouts kann es zu Problemen mit der Sliderbreite kommen. Diese kann in der `plugin.css` entsprechend angepasst werden.

## Administratoreinstellungen
Folgende Administratoreinstellungen sind für dieses Plugin möglich (Defaultwerte sind im Backend grau in eckigen Klammern dargestellt):

#### Navigation
- _Naviagtionspfeile links und rechts anzeigen_:
Bei Aktivierung werden im linken und rechten Sliderbereich beim Maushover Navigationspfeile eingeblendet.
- _Vervielfachung der Geschwindigkeit_:
Geschwindigkeits-Boostfaktor, wieviel höher die Scrollgeschwindigkeit beim Klicken auf die Navigationspfeile ist.

#### Schleife
- _Unendliche Schleife_:
Bei Aktivierung scrollt der Slider unabhängig von anderen Konfigurationen unendlich lang in beide Richtungen, indem der Inhalt wiederholt wird.

#### Scrollen
- _Touch Scrollen_:
Bei Aktivierung ist der Slider optimiert für Touchbedienung bzw. Maus-Drags.
- _Scrollen mit dem Mausrad_:
Konfiguration des Mausscrollens. Mögliche Werte sind:
    - Vertikal
    - Horizontal
    - Alle Richtungen
- _Autoscroll Modus_:
Verschiedene Modi zum Autoscrollen. Mögliche Werte sind:
    - Deaktiviert
    - onStart
    - Auto
- _Autoscroll Richtung_:
Optionen für die Richtung des Autoscrollens. Mögliche Werte sind:
    - Rechts
    - Links
    - Vor und Zurück
    - Unendliche Schleife nach rechts
    - Unendliche Schleife nach links

## Beispiel
Anzeige der Thumbnails einer moziloCMS Galerie mit Hilfe des [fancyBox Plugins](https://github.com/devmount-mozilo/fancyBox) nebeneinander in einer Reihe:

    {ContentScroll|170|{fancyBox|image|@=contentscrolltest=@}}

Ausgabe:

![contentscroll](https://cloud.githubusercontent.com/assets/5441654/24405546/8f7dba30-13c5-11e7-9d02-c5df9b5c3747.gif)

## Lizenz
Das Plugin steht unter der GNU General Public License (GPL) v3, oder frei nach Wahl jede folgende Version. Jegliche Hinweise auf Autor und Urheber müssen erhalten bleiben.

## Sonstiges

#### Quellen
Das Smooth Div Scroll Plugin von Thomas Kahn  
http://www.smoothdivscroll.com

#### Sprachen
- Frontend: Deutsch, Englisch
- Backend: Deutsch, Englisch

---

Falls dir dieses Plugin gefällt — ich freue mich immer über eine kleine Unterstützung:

<p align="center">
  <a href="https://www.buymeacoffee.com/devmount" target="_blank">
  <img alt="Spendiere mir einen Kaffee" title="Spendiere mir einen Kaffee" src="https://user-images.githubusercontent.com/5441654/44213163-60a91100-a16d-11e8-9d5d-7d862cae7b7c.png">
  </a>
</p>