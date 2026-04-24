Beim installieren einer Adapter-Instanz werden drei Datenpunkte angelegt.

![Data](https://github.com/inventwo/ioBroker.vis-inventwo/assets/35769746/31a5767b-52e0-4c28-bc7d-e9fcc6e0e641)


Diese Datenpunkte können im VIS Editor für die Farbangaben genutzt werden. Im Fall von der Instanz '0', kann der gewünschte Datenpunkt inkl. der geschweiften Klammer eingeben werden.
_(Solltest Du eine andere Instanznummer gewählt haben, muss die 0 natürlich gegen Deine Nummer ausgetauscht werden.)_

Beispiel für die Farben:
<br>**{vis-inventwo.0.CSS.Button}**
<br>**{vis-inventwo.0.CSS.Active}**
<br>**{vis-inventwo.0.CSS.Text}**

Für die gestreifeten Flächen, kann folgender Code in das Farbfeld eingetragen werden:
<br>**repeating-linear-gradient(-45deg, #333333 0px, #333333 15px, #393939 15px, #393939 30px, #333333 30px)**

![Button_CSS](https://github.com/inventwo/ioBroker.vis-inventwo/assets/35769746/d42b1cf0-c9b6-41da-be7f-1509b4b6b71c)


So lassen sich die Farben in der VIS auch per Blockly/JavaScript ändern. Zum Beispiel ein zeitabhängiger Farbwechsel

Beispiel für ein Blockly:

![Blockly](https://github.com/inventwo/ioBroker.vis-inventwo/assets/35769746/36dcbb02-b279-47c7-a58a-d330d99526a2)


Im Abschnitt 'CSS Font & Text' haben wir die Punkte 'color' und 'font-size' gesperrt _(da diese Einstellungen über 'CSS inventwo Button' vorgenommen werden)_. Alle anderen Einstellungen wie die Ausrichtung oder der Stil können aber weiter hier gemacht werden.

![CSS-text](https://github.com/inventwo/ioBroker.vis-inventwo/assets/35769746/8a5054ac-a753-4ab3-9151-ced9672840d1)


<br><br>Für die Icons haben wir einen separaten Adapter erstellt: [ioBroker.vis-icontwo](https://github.com/inventwo/ioBroker.vis-icontwo)

<br>**/vis-icontwo/**
<br>_(Die Icons lassen sich im VIS Editor ganz einfach per Checkbox von Schwarz auf Weiss umstellen)_

![Pfad_001](https://github.com/inventwo/ioBroker.vis-inventwo/assets/35769746/e3848747-6730-400d-9e9b-12d3fcc30371)


Unsere Backgrounds findet ihr unter dem folgendem Pfad:
<br>**/vis-icontwo/Backgrounds/**

Eingegeben wird der Hintergrund in folgendem Stil:

**url("/vis-icontwo/Backgrounds/Seamless/41.jpg")**
oder
**url("/vis-icontwo/Backgrounds/100.jpg")**

<img width="1264" height="694" alt="BackgroundUrl" src="https://github.com/user-attachments/assets/5e2bc127-2c85-4395-9dc2-0daf3363c46b" />

(ACHTUNG: Falscher Pfad im Screenshot! Wir haben die Icons und Backgrounds aus dem Adapter entfernt)