Beim installieren einer Adapter-Instanz werden drei Datenpunkte angelegt.

![Config](https://github.com/inventwo/ioBroker.vis-inventwo/blob/master/admin/Config.png)

![Datempunkte](https://github.com/inventwo/ioBroker.vis-inventwo/blob/master/admin/Data.png)

Diese Datenpunkte können im VIS Editor für die Farbangaben genutzt werden. Im Fall von der Instanz '0', kann der gewünschte Datenpunkt inkl. der geschweiften Klammer eingeben werden.
_(Solltest Du eine andere Instanznummer gewählt haben, muss die 0 natürlich gegen Deine Nummer ausgetauscht werden.)_

Beispiel für die Farben:
<br>**{vis-inventwo.0.CSS.Button}**
<br>**{vis-inventwo.0.CSS.Active}**
<br>**{vis-inventwo.0.CSS.Text}**

Für die gestreifeten Flächen, kann folgender Code in das Farbfeld eingetragen werden:
<br>**repeating-linear-gradient(-45deg, #333333 0px, #333333 15px, #393939 15px, #393939 30px, #333333 30px)**

![Button_CSS](https://github.com/inventwo/ioBroker.vis-inventwo/blob/master/admin/Button_CSS.png)

So lassen sich die Farben in der VIS auch per Blockly/JavaScript ändern. Zum Beispiel ein zeitabhängiger Farbwechsel

Beispiel für ein Blockly:

![Blockly](https://github.com/inventwo/ioBroker.vis-inventwo/blob/master/admin/Blockly.png)

Im Abschnitt 'CSS Font & Text' haben wir die Punkte 'color' und 'font-size' gesperrt _(da diese Einstellungen über 'CSS inventwo Button' vorgenommen werden)_. Alle anderen Einstellungen wie die Ausrichtung oder der Stil können aber weiter hier gemacht werden.

![CSS_Allgemein](https://github.com/inventwo/ioBroker.vis-inventwo/blob/master/admin/CSS-text.png)

<br><br>Für die Icons haben wir einen separaten Adapter erstellt: [ioBroker.vis-icontwo](https://github.com/inventwo/ioBroker.vis-icontwo)

<br>**/vis-icontwo/**
<br>_(Die Icons lassen sich im VIS Editor ganz einfach per Checkbox von Schwarz auf Weiss umstellen)_

![Icons](https://github.com/inventwo/ioBroker.vis-icontwo/blob/master/admin/Pfad_001.png)

Unsere Backgrounds findet ihr unter dem folgendem Pfad:
<br>**/vis-icontwo/Backgrounds/**

Eingegeben wird der Hintergrund in folgendem Stil:

**url("/vis-icontwo/Backgrounds/Seamless/41.jpg")**
oder
**url("/vis-icontwo/Backgrounds/100.jpg")**

![Icons](https://github.com/inventwo/ioBroker.vis-inventwo/blob/master/admin/BackgroundUrl.png)
(ACHTUNG: Falscher Pfad im Screenshot! Wir haben die Icons und Backgrounds aus dem Adapter entfernt)

Viel Spaß mit unserem Design Adpater wünscht das Team von [inventwo](https://inventwo.com) (jkvarel & skvarel)